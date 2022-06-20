## 主题适配
### Volantis
作者：Fgaoxing

侧边栏:

```HTML
<ul class="list entry navigation" id="list entry navigation"></ul>
<link rel="stylesheet" href="https://unpkg.com/qexo-friends@1.0.0/friends.css"/>
<script src="https://unpkg.com/qexo-friends@1.0.0/volantis/side-friends.js"></script>
<script>loadQexoFriends("list entry navigation", "网址")</script>
```
由于侧边栏原因，Pjax需要自行配置重载函数 
且需设置
```yml
---
layout: friends # 必须
title: 我的朋友们 # 可选，这是友链页的标题
---
```
页面:

```HTML
<div class="friends-group"><div id="friend-content" class="friend-content"></div></div>
<link rel="stylesheet" href="https://unpkg.com/qexo-friends@1.0.0/friends.css"/>
<script src="https://unpkg.com/qexo-friends@1.0.0/volantis/friends.js"></script>
<script>loadQexoFriends("friend-content", "网址")</script>
```

### Icarus

作者：abudu

侧边栏: 需要修改主题，请参考 [abudu的博客](https://github.com/am-abudu/hexo_source_code/commit/e0b61ec0fda90fdda949817a394e57f90050ef1a)

友链申请页面:[友链页面HTML](https://unpkg.com/browse/qexo-friends@1.0.0/Icarus/friend-api.html)

页面：
```HTML
<div id="qexo-friends"></div>
<link rel="stylesheet" href="https://unpkg.com/qexo-friends@1.0.0/friends.css"/>
<script src="https://unpkg.com/qexo-friends@1.0.0/Icarus/friends.js"></script>
<script>loadQexoFriends("qexo-friends", "网址")</script>
```


### Tuhome
作者：Fgaoxing

页面:

```HTML
<div id="friends"></div>
<link rel="stylesheet" href="https://unpkg.com/qexo-friends@1.0.0/friends.css">
<script src="https://unpkg.com/qexo-friends@1.0.0/tuhome/friends.js"></script>
<script>loadQexoFriends("friends", "网址")</script>
```
### Yun
作者：Fgaoxing

页面：
```HTML
<div id="links"></div>
<link rel="stylesheet" href="https://unpkg.com/qexo-friends@1.0.0/friends.css">
<script src="https://unpkg.com/qexo-friends@1.0.0/yun/friends.js"></script>
<script>loadQexoFriends("links", "网址", "主题色（带#）")</script>

```
## 默认友链申请
作者：Fgaoxing
```HTML
<div id="friends-api"></div>
<script src="https://cdn.jsdelivr.net/gh/Fgaoxing/blog-cdn@main/source/js/friends-api.js"></script>
<script>qexo_friend_api("friends-api","网址");</script>
```