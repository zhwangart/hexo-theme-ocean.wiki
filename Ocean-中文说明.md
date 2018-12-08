Ocean 是基于 Hexo 默认主题 landscape 的功能，设计的一款支持移动设备的主题，并且集成了 Gitalk 评论功能。 由于我是一枚 Designer 而不是 Coder，所以 Ocean 的代码可能并不完美，希望得到大家的指正！

如果你喜欢 Ocean 可以 [点这里下载](https://github.com/zhwangart/hexo-theme-ocean)，主题默认使用 Logo 是 Hexo 的 Logo，如果你也喜欢并且想使用我的这个 Shark（小鲨鱼）Logo 的话，那么希望你能给 Ocean 点一个 Star，如果你还把页面底部 theme 的作者改为你自己的名字的话，那么更应该给 Ocean 点一个 Star 了！

[预览 Ocean](https://zhwangart.github.io)

### 感谢

+ [youchen1992](https://github.com/youchen1992) 在 Ocean 制作过程中提供技术支持；
+ MeggeryWang、XantheXuan 提供的英文翻译。


![Screenshot](https://github.com/zhwangart/hexo-theme-ocean/raw/master/screenshots/hexo-theme-ocean.jpg)


### 安装

``` bash
$ git clone https://github.com/zhwangart/hexo-theme-ocean.git themes/ocean
```

### 启用

目录 `theme` 中 `_config.yml` 选择 `theme: ocean`

``` yml
theme: ocean
```

### 更新

``` bash
$ cd themes/ocean
$ git pull
```

### 配置

默认开启**相册**与**关于**菜单

``` yml
# Menu
menu:
  主页: /
  归档: /archives
  相册: /gallery
  关于: /about
rss: /atom.xml

# Miscellaneous
favicon: /favicon.ico
brand: /images/shark.svg

# Ocean 主页视频
# 鉴于各种浏览器支持的视频格式不同，所以需要多种格式的同名视频，这里离只需要配置好路径即可
ocean_video_poster: video poster path      # 可选，用于在视频加载之前显示
ocean_video_src: video src path      # 视频格式 mp4/ogg/webm
ocean_video_brand: /images/hexo-inverted.svg      # 可选

# 内容
excerpt_link: 阅读全文...
nav_prev_text: 前一篇
nav_next_text: 后一篇
share_text: 分享

# fancybox
fancybox: true

# Local search
search_text: 搜索
```

**Ocean** 使用了 [feathericon](https://feathericon.com) 图标库，菜单中的图标定义在“CSS source / css / _partial / navbar.styl”中，可根据需要进行更改或添加。
如果你不需要开启**相册**与**关于**菜单，需要删除或者注销掉他们的图标，如下边的示例：

``` styl
.nav-item
  &:nth-child(1)         // 主页
    .nav-item-link
      &::before
        content '\f12f'
  &:nth-child(2)         // 归档
    .nav-item-link
      &::before
        content '\f12a'
  //&:nth-child(3)         // 相册
  //  .nav-item-link
  //    &::before
  //      content '\f1a9'
  //&:nth-child(4)         // 关于
  //  .nav-item-link
  //    &::before
  //      content '\f174'
```

### 文章封面图

需要写在 markdown 的 head 部分

``` markdown
title: Post name
photos: [
        ["img_url"],
        ["img_url"]
        ] 
```

需要**注意**的是，这里说的封面图并不是文章配图，文章配图按照 markdown 的语法写就好了！

### 相册

首先需要创建一个 page ，关于页面也一样需要创建。

``` bash
$ hexo new page gallery
```

然后在编辑 markdown 的时候需要写在 head 部分，这种写法可能不是特别特别的好，希望能有更好的方法。

``` markdown
title: Gallery
albums: [
        ["img_url","img_caption"],
        ["img_url","img_caption"]
        ]
---
```