## Ocean（Hexo主题中文说明）

Ocean 是基于 Hexo 默认主题 landscape 的功能，设计的一款支持移动设备的主题。 由于我是一枚 Designer 而不是 Coder，所以 Ocean 的代码可能并不完美，希望得到大家的指正！
<!--more-->

[下载 Ocean](https://github.com/zhwangart/hexo-theme-ocean)


### 感谢

+ [youchen1992](https://github.com/youchen1992) 在 Ocean 制作过程中提供技术支持；
+ MeggeryWang、XantheXuan 提供的英文翻译。


![screenshot](https://github.com/zhwangart/hexo-theme-ocean/raw/master/screenshots/hexo-theme-ocean.jpg)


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
cd themes/ocean
git pull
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

# Ocean Video
# Because I put videos in multiple formats on the same path, I just labeled the path here.
ocean_video_poster: video poster path      # Optional,Used for display before video loading
ocean_video_src: video src path      # Video format mp4/ogg/webm
ocean_video_brand: /images/hexo-inverted.svg      # Optional

# Content
excerpt_link: Read More...
nav_prev_text: Newer posts
nav_next_text: Olde posts
share_text: Share

# fancybox
fancybox: true

# Local search
search_text: Search
```

**Ocean** 使用了 [feathericon](https://feathericon.com) 图标库，菜单中的图标定义在“CSS source / css / _partial / navbar.styl”中，可根据需要进行更改或添加。
如果你不需要开启**相册**与**关于**菜单，需要删除或者注销掉他们的图标，如下边的示例：

``` styl
.nav-item
  &:nth-child(1)         // home
    .nav-item-link
      &::before
        content '\f12f'
  &:nth-child(2)         // archives
    .nav-item-link
      &::before
        content '\f12a'
  //&:nth-child(3)         // gallery
  //  .nav-item-link
  //    &::before
  //      content '\f1a9'
  //&:nth-child(4)         // about
  //  .nav-item-link
  //    &::before
  //      content '\f174'
```

### 文章封面图

需要写在 markdown 的 head 部分

``` md
title: Post name
photos: [
        ["img_url"],
        ["img_url"]
        ] 
```

### 相册

需要在 markdown 的 head 部分，这种写法不是很完美，希望能有更好的方法。

``` md
title: Gallery
albums: [
        ["img_url","img_caption"],
        ["img_url","img_caption"]
        ]
---
```