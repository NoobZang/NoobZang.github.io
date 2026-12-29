---
title: '6.828笔记 Lab 3: User Environments'
date: 2021-10-09 15:23:16
categories: 6.828
---
Lab3主要分为两个部分，第一部分是创建`environment`，也即是`process`进程。创建后会加载一个程序到第一个进程中，然后运行。第二部分是处理系统调用/中断/异常。
<!--more-->
到分支Lab3以后，运行`make qemu`会出现`kernel panic at kern/pmap.c:148: PADDR called with invalid kva 00000000`，网上搜了一下，说是linker script的问题，修改`kern/kernel.ld`，把`.bass`修改为
```
.bss : {
    PROVIDE(edata = .);
    *(.bss)
    *(COMMON)
    PROVIDE(end = .);
    BYTE(0)
}
```
就可以了。具体原因见[这里](https://qiita.com/kagurazakakotori/items/334ab87a6eeb76711936)。

# User Environments and Exception Handling
## 进程
在此操作系统里，用`Env`表示用户进程。像`pages`一样，在`kern/pmap.c`中创建`NENV`个结构体`Env`，然后再把虚拟地址中`UENVS`映射到`envs`数组的物理地址。  
* 映射做了以后，在`kern/env.c`中完善一系列函数，主要是和分配`env`进程相关的。分配时，先分配一个`page`，让新分配进程的`env_pgdir`指向这页。再把`UTOP`以上除了`UVPT(User Virtual Page Table)`的其他地址的映射都设置为和内核页表`kern_pgdir`一样，所以就会和内核页表映射到相同的物理地址。`UVPT`映射到新进程自己的页表的物理地址。然后生成`env_id`，做一些初始化。新进程内保存的寄存器状态`DS/ES/SS`都设置为`User Data`，`CS`设置为`User Text`。`esp`指向`USTACKTOP(0xeebfe000)`。此时用户栈还未做映射。  
* 加载一个程序到给定进程中时，要先换成进程的页表，然后类似之前在`boot/main.c`中加载内核代码一样，加载给定的程序到用户进程的虚拟页表里。加载完后，设置进程的`eip`为程序的入口地址`e_entry`，映射虚拟地址中的用户栈`0xeebfd000~0xeebfe000`共4KB的空间到物理地址。  
* 释放一个进程时，如果该进程是当前运行的进程，把使用的`cr3`页表切换为内核页表。双重递归进程的页表，如果`pte`中哪一项存在，就把那一项映射到的`page`引用减1，`pte`置0。一个`pde`项查完后，把该`pde`项对应的`page`引用减1，页表对应位置置0。最后减引用进程页表对应的`page`，进程页表置0。进程放回`env_free_list`。   

最后，在`kern/init.c`中，做了一些初始化后，创建了一个进程，加载`user_hello`程序到此进程，然后运行。
`user_hello`的代码如下：
```C
// hello, world
#include <inc/lib.h>

void
umain(int argc, char **argv)
{
    cprintf("hello, world\n");
    cprintf("i am environment %08x\n", thisenv->env_id);
}

```
运行前，做了一些初始化，把`cr3`中的页表设置为用户进程的页表，然后`env_pop_tf(&e->env_tf);`。此函数内容为：
```C
void
env_pop_tf(struct Trapframe *tf)
{
    asm volatile(
        "\tmovl %0,%%esp\n"
        "\tpopal\n"
        "\tpopl %%es\n"
        "\tpopl %%ds\n"
        "\taddl $0x8,%%esp\n" /* skip tf_trapno and tf_errcode */
        "\tiret\n"
        : : "g" (tf) : "memory");
    panic("iret failed");  /* mostly to placate the compiler */
}
```
先把`esp`指针指向`tf`，也就是第一个`envs[0]`的`env_tf`，其实就是`envs[0]`的地址，因为`env_tf`是在结构体`Env`最前面的。然后`popal`是依次弹出栈中的内容（这里的栈其实就是`envs[0].env_tf`的空间结构），把弹出的值给到`edi, esi, ebp, old esp, ebx, edx, ecx, eax`。弹出的意思是把栈中的值赋给对应的寄存器，然后把`esp`加4。这和结构体`Env`的结构是相对应的。`Env`的第一个内容为：
```C
struct Trapframe env_tf;    // Saved registers
```
<span id="Trapframe">而`Trapframe`的内容为：</span>
```C
struct PushRegs {
    /* registers as pushed by pusha */
    uint32_t reg_edi;
    uint32_t reg_esi;
    uint32_t reg_ebp;
    uint32_t reg_oesp;      /* Useless */
    uint32_t reg_ebx;
    uint32_t reg_edx;
    uint32_t reg_ecx;
    uint32_t reg_eax;
} __attribute__((packed));

struct Trapframe {
    struct PushRegs tf_regs;
    uint16_t tf_es;
    uint16_t tf_padding1;
    uint16_t tf_ds;
    uint16_t tf_padding2;
    uint32_t tf_trapno;
    /* below here defined by x86 hardware */
    uint32_t tf_err;
    uintptr_t tf_eip;
    uint16_t tf_cs;
    uint16_t tf_padding3;
    uint32_t tf_eflags;
    /* below here only when crossing rings, such as from user to kernel */
    uintptr_t tf_esp;
    uint16_t tf_ss;
    uint16_t tf_padding4;
} __attribute__((packed));
```
然后的指令类似，把`env_tf`中的`es, ds`弹出到对应的寄存器，然后加8，跳过`tf_trapno`和`tf_err`。最后一条是`iret(interupt return)`。<span id="iret">`iret`</span>在权限变时（从内核态到用户态），弹出栈中的`eip, cs, eflags, esp, ss`到对应的寄存器；权限没变时，只弹`eip, cs, eflags`。`iret`执行完以后，对应的寄存器都是进程中保存的值了，最重要的是`cs:eip`和`ss:esp`，都指向了之前设置的用户程序的对应地址。再执行就开始执行用户程序了。  
<span id="stack">![进入用户态.jpg](https://i.loli.net/2021/10/09/UpaoPnWGMLXhC9O.png)</span>


## 中断/异常
在`kern/init.c`中，运行的是`user_hello`程序。程序会一直运行直到800b44位置的第一个`int    $0x30`指令。现在已经处于用户态，无法回到内核态。  
中断和异常都是**受保护的控制权转移**，即让处理器不受用户态代码影响地从用户态切换到内核态。中断（interrupt）通常由处理器外部的异步事件（如外部设备I/O活动通知）引起。相反，异常（exception）是由当前运行的代码同步引起的，例如，由于被零除或无效的内存访问。为了保证这种控制权的转移是**受保护的**，所以在x86中，有以下两种机制共同达成这一目的：
* 中断描述符表（The Interrupt Descriptor Table）：x86最多允许有256个不同的中断或者异常入口点进入内核，每个入口点具有不同的中断向量。中断向量是介于0和255之间的数字。不同的来源会生成不同的中断向量，如不同的设备、错误条件等。中断描述符表是在内核中的，格式如下：
![IDT.jpg](https://i.loli.net/2021/10/09/fW2g7HD9o3GBwyi.jpg)
其中最重要的是`Offset`和`Segment selector`，分别对应`eip`和`cs`寄存器，通过这两个就可以得到处理中断/异常的代码。
* 任务状态段（The Task State Segment）：在进行中断响应前，要保存之前进程的状态，即各个寄存器的值。而为了避免受到用户代码的影响，所以把之前进程的寄存器的值保存在内核栈中。任务状态段的作用就是存储内核栈的信息包括`esp`和`ss`。其实`TSS`包括的内容很多，可以存储其他更多内容，但是在此操作系统里，只用了`esp0`和`ss0`两个内容，值分别为`KSTACKTOP`和`GD_KD`。`esp0`和`ss0`中的0代表最高特权级。  

x86处理器内部生成的所有同步异常都使用0到31之间的中断向量。大于31都是软件中断或者是异步硬件中断。

## 中断/异常处理流程
在用户代码的执行过程中，如果发生了中断/异常，**处理器**会执行以下操作：
1. 把`TSS`（能在`GDT`中找到）里面的`esp0`和`ss0`加载到对应的`esp`和`ss`寄存器中，值分别为`KSTACKTOP`和`GD_KD`。
2. 通过中断向量和`IDT`的基地址，找到对应的中断描述符（`IDT`的基地址+中断向量\*8，\*8是因为一个中断描述符长度为8字节）。把其中的`Segment Selector(GD_KT)`和`Offset(eip)`（函数名也能代表地址）加载到`cs`和`eip`中，此时`eip`已经指向内核代码中的中断处理程序。
3. 因为`esp`已经指向`KSTACKTOP`，`push old ss, push old esp, push old eflags, push old cs, push old eip`。即保存当前用户进程的状态到内核栈。当然，这没有处理完，还有些寄存器的值没有保存，这部分是下一步在操作系统中实现的。
4. 此时`cs:eip`和`ss:esp`都指向内核，执行操作系统中中断/异常处理程序。
**注意：**  
**1. 上述过程是经过简化的，实际上还要检查权限位等操作。**  
**2. 有些中断除了`push`那5个寄存器的值，还需要`push error code`。**
**3. 从用户态到内核态时，需要保存原来的栈的信息（`ss`和`esp`）。但是如果发生中断/异常时，已经处于内核态了，就不需要保存了，因为本来就在内核栈中，只需要`push old eflags, push old cs, push old eip`。这和[之前的](#iret)`iret`在不同权限转换情况下的处理是相对应的。**
**4. 以上`push`的值和接下来操作系统`push`的值都是`push`到内核栈（以KSTACKTOP=0xf0000000为顶部，因为设置的`esp`就是这个地方）。**
下面这张图说明了这几种情况：
![中断异常的栈.jpg](https://i.loli.net/2021/10/09/Gmt3P51JLnuQVwe.jpg)

以上是**处理器**的操作，此时`cs:eip`和`ss:esp`都指向内核空间，下一步是执行**操作系统**中中断/异常处理程序。其中，`ss`和`esp`是在`TSS`中定义的，而`TSS`是在`kern/trap.c/trap_init_percpu()`中定义的，`cs`和`eip`是在`kern/trapentry.S`和`kern/trap.c/trap_init()`中共同定义的。每种处理程序先`push 0`作为`error code`（如果处理器已经`push`了则不需要），然后`push`中断向量（0~255的数字，也就是[上图](#stack)中的`trapno`），然后跳转到`_alltraps`函数：
```
_alltraps:
    pushl %ds
    pushl %es
    pushal

    movw $GD_KD, %ax
    movw %ax, %ds
    movw %ax, %es

    pushl %esp
    call trap
```
其实就是用前三行又构造了一个和[上图](#stack)中一样的[`Trapframe`](#Trapframe)，然后把此`Trapframe`的地址（`esp`）放入栈中，作为参数传给`kern/trap.c/trap()`。此时已经能够处理一些异常了。  

## 验证1
执行`user_hello`程序，800b44是`int    $0x30`，在此处打断点，此时各个寄存器的值为：
```
eax            0x0  0                        
ecx            0xd  13                       
edx            0xeebfde88 -289415544         
ebx            0x0  0                        
esp            0xeebfde54 0xeebfde54         
ebp            0xeebfde60 0xeebfde60         
esi            0x0  0                        
edi            0x0  0                        
eip            0x800b44 0x800b44             
eflags         0x92 [ AF SF ]                
cs             0x1b 27                       
ss             0x23 35                       
ds             0x23 35                       
es             0x23 35                       
fs             0x23 35                       
gs             0x23 35                       
```
然后：
```
(gdb) si
=> 0xf0104494 <t_syscall+2>:  push   $0x30
0xf0104494 in t_syscall () at kern/trapentry.S:67
67  TRAPHANDLER_NOEC(t_syscall, T_SYSCALL)
(gdb) i r
eax            0x0  0
ecx            0xd  13
edx            0xeebfde88 -289415544
ebx            0x0  0
esp            0xefffffe8 0xefffffe8
ebp            0xeebfde60 0xeebfde60
esi            0x0  0
edi            0x0  0
eip            0xf0104494 0xf0104494 <t_syscall+2>
eflags         0x92 [ AF SF ]
cs             0x8  8
ss             0x10 16
ds             0x23 35
es             0x23 35
fs             0x23 35
gs             0x23 35
```
中断是`int    $0x30`，`$0x30`是48，定义为系统调用，处理器不放`error code`，需要处理程序自己加上去。  
`esp`指向`KSTACKTOP`。刚开始进入内核前，在`kern/entry.S`里面，把`esp`设置为f011b000，物理地址为11b000，也就是`bootstacktop`。`bootstack`是f0113000，栈的长度是0x8000字节，即32KB。然后在`kern/pmap.c`中通过
```C
boot_map_region(kern_pgdir, KSTACKTOP-KSTKSIZE, KSTKSIZE, PADDR(bootstack), PTE_W);
```
把虚拟地址中的`KSTACKTOP-KSTKSIZE`到`KSTACKTOP`的32KB的地址映射到物理地址中的`bootstack`到`bootstacktop`。也就是说，刚开始在`kern/init.c`和`kern/pmap.c`中，做上述映射之前，使用的的确是物理地址里内核部分里面的32KB的栈，但这时候还没有做映射。然后通过上面那句话做了映射，后面的代码中使用到虚拟地址为0xf0000000的`KSTACKTOP`的时候就映射到物理地址的11b000。  
在执行`int`指令之前，`esp`是0xeebfde54，进程中定义的用户栈。`int`指令会把`tss`里的`ts_esp0`拿出来赋给`esp`，而`ts_esp0`就是`KSTACKTOP`，0xf0000000。然后在此栈中`push`5个值（但是不知道为啥在这里还会多执行后面的一句话，再`push`一个0进去作为`error code`，但是影响不大）。
执行`int`前进入`ctrl+a c`进入qemu的调试，查看物理地址
```
(qemu) xp/x 0x11b000
000000000011b000: 0x00000003
(qemu) xp/x 0x11affc
000000000011affc: 0xf010003e
```
0x11b000是实际内核栈映射到的位置的上面的了，0x11affc是0x11b000下面的第一个字，也就是现在栈中最早入栈的数据。执行`int`指令后，`esp`变为0xefffffe8，和0xf0000000相差6个字，和上面的分析一致。此时查看物理地址：
```
(qemu) xp/7x 0x11afe8
000000000011afe8: 0x00000000 0x00800b46 0x0000001b 0x00000092
000000000011aff8: 0xeebfde54 0x00000023 0x00000003
```
0x11afe8是0x11b000下面6个字的位置。前面6个分别为`error code, old eip, old cs, old eflags, old esp, old ss`。0x11b000位置的0x00000003还在那，其他的被覆盖了。   
另外，`ebp`在中断前后的值是不变的。

## 验证2
也可以看看`IDT`。
```
p *idt@50
//最后两个：
{gd_off_15_0 = 17578, gd_sel = 8, 
gd_args = 0, gd_rsv1 = 0, gd_type = 14, gd_s = 0, gd_dpl = 3, gd_p = 1, 
gd_off_31_16 = 61456}, {gd_off_15_0 = 0, gd_sel = 0, gd_args = 0, 
gd_rsv1 = 0, gd_type = 0, gd_s = 0, gd_dpl = 0, gd_p = 0, 
gd_off_31_16 = 0}
```
`p *idt@50`是查看`idt`这个数组的前面50个（从0开始计数），系统调用是48，即倒数第二个。
`gd_off_15_0`是17578，十六进制是44aa，`gd_off_31_16`是61456，十六进制是f010，合在一起是f01044aa。在`obj/kern/kernel.asm`中：
```
f01044aa <t_syscall>:
TRAPHANDLER_NOEC(t_syscall, T_SYSCALL)
f01044aa:   6a 00                   push   $0x0
f01044ac:   6a 30                   push   $0x30
f01044ae:   eb 00                   jmp    f01044b0 <_alltraps>
```
正是处理程序的首地址。

# Page Faults, Breakpoints Exceptions, and System Calls
在这一部分，先要处理Page Faults和Breakpoint Exception。需要添加的<span id="trap_dispatch">代码</span>比较简单。
```C
static void
trap_dispatch(struct Trapframe *tf)
{
    // Handle processor exceptions.
    // LAB 3: Your code here.
    switch (tf->tf_trapno) {
    case T_PGFLT:
        page_fault_handler(tf);
        return;
    case T_BRKPT:
        monitor(tf);
        return;
    case T_SYSCALL: 
        tf->tf_regs.reg_eax = syscall(tf->tf_regs.reg_eax, tf->tf_regs.reg_edx, tf->tf_regs.reg_ecx, tf->tf_regs.reg_ebx, tf->tf_regs.reg_edi, tf->tf_regs.reg_esi);
        return;
    default:
        break;
    }

    // Unexpected trap: The user process or the kernel has a bug.
    print_trapframe(tf);
    if (tf->tf_cs == GD_KT)
        panic("unhandled trap in kernel");
    else {
        env_destroy(curenv);
        return;
    }
}
```
Lab中的Question 3也说了，断点测试有可能会生成break point exception或者是general protection fault，到底生成哪个取决于怎么初始化`IDT`的。初始化`IDT`中break的代码为
```C
SETGATE(idt[T_BRKPT], 0, GD_KT, t_brkpt, 3)
```
其中，0代表是中断，`GD_KT`代表内核代码段（起始地址为0，范围为4GB），`t_brkpt`代表声明的函数，也即函数的地址（偏移量），3代表dpl（Descriptor Privilege Level）。关于这个参数，代码中的注释为
```
the privilege level required for software to invoke this 
interrupt/trap gate explicitly using an int instruction.
```
软件使用`int`指令显式调用此中断/陷阱门所需的特权级别。也就是说，在断点测试的代码
```C
asm volatile("int $3");
```
中的显式调用`int`的指令，需要`cpl<=3`。现在先接着之前讲到的中断/异常处理流程，讲一下处理前特权位的检查。这部分处理是在之前的处理流程的前面完成的。
## 中断/异常特权位的检查
本节参考[这里](https://www.felixcloutier.com/x86/intn:into:int3:int1)和[这里](https://zhuanlan.zhihu.com/p/137859808)。
1. 检查`eflags`上的`PE`等位，使CPU知道这是在保护模式下。如果是软件中断，并且对应`IDT`中的描述符的`dpl<cpl`，则发出general protection exception。也就是说，必须满足`cpl<=dpl`，当前的特权级必须与该中断/异常要求的特权级相等或者比其高，才能触发该中断/异常。否则，在用户代码里就可以随便用汇编语言触发中断/异常，这也就没有保护、隔离可言了。
2. 读取对应描述符中`code segment selector`对应的`descriptor`，也就是`GDT`中的段描述符，在这里是`kernel text`对应的描述符。检查此描述符的`dpl`，如果大于`cpl`，则发出general protection exception。意思就是必须满足`cpl>=dpl`，也就是说要么权限不变（在内核处理中断时，又产生了中断，此时权限不变），要么提高权限（从用户态到内核态），不能降低权限（从内核态到用户态，是使用`iret`实现的，而不是中断）。  

刚开始我没注意到步骤二中的`dpl`到底是哪个，以为还是步骤一当中的`dpl`，我还说为什么步骤一中`cpl<=dpl`，步骤二中又要`cpl>=dpl`，这不是矛盾了吗。后来才看到，**步骤二中比较的`dpl`不是`IDT`描述符的`dpl`，而是要切换到的`code segment selector`在`GDT`中的`dpl`，此`dpl`代表要切换到的模式的特权级。**步骤二的比较规定了不能从内核态切换到用户态，只能从用户态到内核态或者保持内核态不变。  
现在书接上文，使用
```C
SETGATE(idt[T_BRKPT], 0, GD_KT, t_brkpt, 3)
```
定义的中断处理，就会触发断点中断，最后打印出的信息里显示的是Breakpoint。而如果改成
```C
SETGATE(idt[T_BRKPT], 0, GD_KT, t_brkpt, 0)
```
最后打印的是General Protection，说明没有通过上文特权位检查的步骤一。同理，把`softint`的定义改为
```C
SETGATE(idt[T_PGFLT], 0, GD_KT, t_pgflt, 3)
```
会打印出Page Fault。但是测试程序需要运行此程序打印General Protection，所以还是改为0。

## 系统调用
使用`int $0x30`作为系统调用。现在就比较明确，在`idt`中声明系统调用时`dpl`为3，否则用户进程无法生成中断。  
现在有两个文件夹，分别叫`lib`和`kern`，里面分别有`syscall.c`和`syscall.h`，前者是用户态下的相关文件，后者是内核态下相关的文件。调用流程如下：
1. 用户代码里与调用普通函数类似，调用系统调用。如在后面在`lib/libmain.c`中添加的
```C
envid_t envid = sys_getenvid();
```
2. 接下来会调用`lib/syscall.c`中对应的函数，而此函数又调用同一文件中的`syscall()`函数
```C
return syscall(SYS_getenvid, 0, 0, 0, 0, 0, 0);
```
3. `syscall()`代码为
```C
static inline int32_t
syscall(int num, int check, uint32_t a1, uint32_t a2, uint32_t a3, uint32_t a4, uint32_t a5)
{
    int32_t ret;

    // Generic system call: pass system call number in AX,
    // up to five parameters in DX, CX, BX, DI, SI.
    // Interrupt kernel with T_SYSCALL.
    //
    // The "volatile" tells the assembler not to optimize
    // this instruction away just because we don't use the
    // return value.
    //
    // The last clause tells the assembler that this can
    // potentially change the condition codes and arbitrary
    // memory locations.

    asm volatile("int %1\n"
             : "=a" (ret)
             : "i" (T_SYSCALL),
               "a" (num),
               "d" (a1),
               "c" (a2),
               "b" (a3),
               "D" (a4),
               "S" (a5)
             : "cc", "memory");

    if(check && ret > 0)
        panic("syscall %d returned %d (> 0)", num, ret);

    return ret;
}
```
汇编代码的格式为**指令 ： 输出 ： 输入 ： 该指令可能改变的内容**。`T_SYSCALL`为48，写成十六进制就是`int $0x30`，num是具体的系统调用号，放到a中，也就是`eax`。a1到a5是5个参数，可以不用完，放到d、c、b、D、S中，分别对应`edx, ecx, ebx, edi, esi`。把值放进对应寄存器后，再运行`int`指令。最后返回值放到ret中。
4. 把值放进对应寄存器后，运行`int`指令，也就是按照上面写的检查特权位和执行流程进行，此时CPU才会把这些寄存器的值压入内核栈，间接地给内核的系统调用程序传递了参数。上面的[代码](#trap_dispatch)也写了内核处理系统调用的程序，把`tf`中对应的寄存器作为参数，传递给`kern/syscall.c/syscall()`，返回值放进`tf`的`eax`。
5. 在`kern/syscall.c/syscall()`中，根据`syscallno`（也就是步骤三中放到`eax`中的num）分别调用对应的函数
```C
int32_t
syscall(uint32_t syscallno, uint32_t a1, uint32_t a2, uint32_t a3, uint32_t a4, uint32_t a5)
{
    switch (syscallno) {
    case SYS_cputs:
        sys_cputs((const char *)a1, a2);
        return 0;
    case SYS_cgetc:
        return sys_cgetc();
    case SYS_getenvid:
        return sys_getenvid();
    case SYS_env_destroy:
        return sys_env_destroy(a1);
    default:
        return -E_INVAL;
    }
}
```
6. 执行完毕后，在`kern/trap.c/trap()`中通过`env_run(curenv);`从内核态回到用户态。从内核态到用户态的最后一句是`iret`。回去后用户代码从`eax`里获取返回值。  

上面的六条，前三条用的是`lib`下的`syscall`，后三条用的是`kern`下的`syscall`。所以，`lib`中的代码更像是给用户代码提供了一个接口，经过一些处理后，进入内核态，用`kern`中对应的代码实现。  
此时，一些中断和系统调用已经实现，下面以`user/hello.c`为例子。进入用户态前，先运行`lib/entry.S`，做一些设置，然后调用`lib/libmain.c/libmain()`，其代码为：
```C
void
libmain(int argc, char **argv)
{
    // set thisenv to point at our Env structure in envs[].
    // LAB 3: Your code here.
    thisenv = 0;
    envid_t envid = sys_getenvid();
    thisenv = &envs[ENVX(envid)];
    // save the name of the program so that panic() can use it
    if (argc > 0)
        binaryname = argv[0];

    // call user main routine
    umain(argc, argv);

    // exit gracefully
    exit();
}
```
先使用系统调用`sys_getenvid()`获取`envid`，然后调用`umain()`，也就是主程序。代码为 
```C
void
umain(int argc, char **argv)
{
    cprintf("hello, world\n");
    cprintf("i am environment %08x\n", thisenv->env_id);
}

```
两次`cprintf`，也就是两次系统调用，执行完后执行`lib/libmain.c/libmain()`中的`exit()`，代码为
```C
void
exit(void)
{
    sys_env_destroy(0);
}
```
也是系统调用。所以在整个程序的运行过程中，一共四次系统调用。事实上也的确是这样。每次在`kern/trap.c/trap()`中都会打印出一句`cprintf("Incoming TRAP frame at %p\n", tf);`，而运行`user/hello.c`也一共打印了4次。
```
[00000000] new env 00001000
Incoming TRAP frame at 0xefffffbc
Incoming TRAP frame at 0xefffffbc
hello, world
Incoming TRAP frame at 0xefffffbc
i am environment 00001000
Incoming TRAP frame at 0xefffffbc
[00001000] exiting gracefully
[00001000] free env 00001000
Destroyed the only environment - nothing more to do!
Welcome to the JOS kernel monitor!
Type 'help' for a list of commands.
K> 
```
在做这次Lab的时候，有一点疑惑，就是为什么有些`IDT`的`dpl`设置为0了，用户代码还是能够执行这些异常。后来，经过一些断点调试，发现大部分异常是通过CPU在执行指令的过程中发出的。比如`user/divzero`，里面有`cprintf`产生中断，但是在此之前，就已经在`80005c: idiv`，做除法的过程中产生了异常，进入了内核。或者是`user/faultread`，在`cprintf`中断前执行其他指令的时候就已经产生异常了。这些异常发生后，没有检查`idt`中的特权位`dpl`，直接按照之前写的中断/异常的处理流程进行处理，最终进入内核。而几个在用户代码里直接用汇编发出中断/异常的，如果`dpl`为3，则是可以的，为0的话就会产生general protection exception，这个在之前已经说过了。  
具体的官方描述如下（[Intel 64 and IA-32 Intel Architecture Software Developer's Manuals Volume 3A: System Programming Guide, Part 1](https://pdos.csail.mit.edu/6.828/2018/readings/ia32/IA32-3A.pdf) 5.12.1.1）：
```
The processor does not permit transfer of execution to an exception- or 
interrupt-handler procedure in a less privileged code segment (numerically greater 
privilege level) than the CPL.
...
The processor checks the DPL of the interrupt or trap gate *only if* an exception or 
interrupt is generated with an INT n, INT 3, or INTO instruction. Here, the CPL 
must be less than or equal to the DPL of the gate. This restriction prevents 
application programs or procedures running at privilege level 3 from using a 
software interrupt to access critical exception handlers, such as the page-fault 
handler, providing that those handlers are placed in more privileged code 
segments (numerically lower privilege level). For *hardware-generated interrupts 
and processor-detected exceptions*, the processor ignores the DPL of interrupt 
and trap gates. 
```
这段话解释把上面一些问题解释得很清楚了。  
按照Lab中的说法，0到31的中断向量是x86处理器生成的（处理器在执行某条指令的过程中生成的），大于31的中断向量由软件中断生成（使用`int`指令）或者是由异步硬件中断生成（外部硬件设备）。本次Lab中实现了0到31的处理器生成异常的处理以及48号软件中断（被用于系统调用）。下一个Lab会处理一些外部生成的硬件中断，比如时钟中断。  