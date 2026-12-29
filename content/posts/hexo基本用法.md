---
title: hexo基本用法
date: 2020-12-14 17:43:39
tags:
---
在这记一下hexo的基本用法，不然以后时间长了都忘了
<!--more-->
生成新的文章：`hexo new post name`，name就是文章的名字，然后就会在source\\_posts里面生成对应的markdown文件，编辑就行了。  

编辑好了以后，`hexo g`是来生成的。  

可以在本地预览，用`hexo s`，localhost:4000查看。  

最后发到github的时候，`hexo d`。  

这就是最基本的几个。  

如果发现本地预览的和github上的不一样，就
```
hexo clean
hexo d -g
```

标签和分类不一样，那我平时就使用分类吧，不同的归到不同的类别下面。生成新的文章上面有个categories，在那写就行了。

如果插入了图片，我一般是用坚果云作为图床，上传上去以后，预览，复制图片地址，插入到md里面去就行了。但是要注意，hexo里面需要在前面，也就是categories --- 后面加上`<meta name="referrer" content="no-referrer"/>`一句，才能在hexo中显示。