** CDN for WebUI **

目录：
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->
- [CDN简介](#cdn简介)
- [百度静态资源公共库](#百度静态资源公共库)
- [360网站卫士常用前端公共库CDN服务](#360网站卫士常用前端公共库cdn服务)
- [新浪云 SEA](#新浪云-sea)
- [开放静态文件CDN](#开放静态文件cdn)
- [又拍云常用Javascript库CDN服务](#又拍云常用javascript库cdn服务)
- [BootCDN](#bootcdn)
- [Microsoft Ajax CDN](#microsoft-ajax-cdn)
- [Google CDN](#google-cdn)
- [CDNJS CDN](#cdnjs-cdn)
- [jsDelivr CDN](#jsdelivr-cdn)
- [JQuery CDN](#jquery-cdn)
- [BootstrapCDN](#bootstrapcdn)

<!-- /TOC -->

## CDN简介
CDN(Content Delivery Network, 即内容分发网络)

包括`分布式存储`、`负载均衡`、`网络请求的重定向`、`内容管理` 4个要件

CDN的作用：
* 缓存代理
* 路由加速
* 安全防护
* 节省成本

CDN架构上要充分体现出抗攻击能力和灵活应变的原则。因此，将CDN节点分解成 反向代理+缓存加速+攻击防御 这三个不同层次的功能机构。
* 反向代理（作用：路由加速、隐藏主节点、负载均衡）
* 缓存加速（作用：静态推送、节省后端主节点带宽）
* 攻击防御（作用：快速解析、匹配过滤恶意攻击）

---

## 百度静态资源公共库
http://cdn.code.baidu.com

http://developer.baidu.com/wiki/index.php?title=docs/cplat/libs

主要提供Angular、jQuery、Zepto、Bootstrap等项目CDN服务


优点：速度较快、比较稳定

缺点：版本更新较慢

```html
<script src="http://apps.bdimg.com/libs/jquery/2.1.4/jquery.min.js"></script>
<script src="http://libs.baidu.com/jquery/2.0.3/jquery.min.js"></script>
```

## 360网站卫士常用前端公共库CDN服务
http://libs.useso.com

支持Google公共库，Google字体库替换服务

```html
<script src="http://libs.useso.com/js/jquery/2.1.1/jquery.min.js"></script>
```

## 新浪云 SEA
http://lib.sinaapp.com

缺点：版本更新较慢

```html
<script src="http://lib.sinaapp.com/js/jquery/2.0.3/jquery-2.0.3.min.js"></script>
```

## 开放静态文件CDN
http://www.staticfile.org

七牛云存储提供CDN加速，提供协议：HTTP/HTTPS

JQuery、Bootstrap、AngularJS、Underscore.js、Seajs、Zepto、Backbone

```html
<script src="http://cdn.staticfile.org/jquery/2.2.1/jquery.min.js"></script>
```

## 又拍云常用Javascript库CDN服务
http://jscdn.upai.com

upyun 和 segmentfault

```html
<script src="//upcdn.b0.upaiyun.com/libs/jquery/jquery-2.0.3.min.js"></script>
```

## BootCDN
http://www.bootcdn.cn

Bootstrap中文网技术支持、upyun又拍云赞助、主要同步于cdnjs仓库、提供协议：自适应/HTTP/HTTPS

主要提供Bootstrap、jQuery、Angular、ember等开源项目的CND服务

```html
<script src="http://cdn.bootcss.com/jquery/3.1.0/jquery.min.js"></script>
```


## Microsoft Ajax CDN
https://www.asp.net/ajax/cdn

ajax.microsoft.com renamed to ajax.aspnetcdn.com

```html
<script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.1.0.min.js"></script>
```

## Google CDN
Google Hosted Libraries
https://ajax.googleapis.com 或
https://developers.google.com/speed/libraries/

```html
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
```

## CDNJS CDN
http://cdnjs.com

速度很慢或者打不开，主要是因为墙，不推荐使用，但却是CDN主要源仓库，很多都是同步他的库

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
```

## jsDelivr CDN
https://www.jsdelivr.com/

访问速度很快,更新速度很快，基本与官方保持一致

```html
<script src="https://cdn.jsdelivr.net/jquery/3.1.0/jquery.min.js"></script>
```

## JQuery CDN
http://code.jquery.com

速度还可以，不过只有单一的Jquery库

```html
<script src="http://code.jquery.com/jquery-3.1.0.min.js"></script>
<script src="http://code.jquery.com/jquery-3.1.0.slim.min.js"></script>
<script src="http://code.jquery.com/jquery-2.2.4.min.js"></script>
<script src="http://code.jquery.com/jquery-1.12.4.min.js"></script>

```

## BootstrapCDN
https://www.bootstrapcdn.com

由https://www.maxcdn.com 提供,支持Bootstrap, Font Awesome ,Bootswatch，不支持JQuery

Bootstrap官方的CDN服务托管

```html
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
```

