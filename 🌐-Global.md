## 简介
  * 聚合搜索，简简单单返回各区搜索结果    

  * 注：
    * 务必使用BoxJs配置各区对应策略    

## 功能列表
  * 强制媒体流CDN主机名类型    
    * IP: 返回远端DNS解析地址（强烈不推荐！严重影响域名分流规则与CDN重定向）
    * HTTP: 返回HTTP域名（推荐，免去重定向时MitM操作）
    * HTTPS: 返回HTTPS域名（重定向时需对指定域名启用MitM）
  * 自动识别和分类功能地区设置
    * 务必与代理软件策略相对应

## 使用方式
### 配合`BoxJs`及订阅使用
  * 安装`BoxJs`插件:    
    * Loon: [boxjs.rewrite.loon.plugin](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.loon.plugin "BoxJs")
    * Quantumult X: [boxjs.rewrite.quanx.conf](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.quanx.conf "BoxJs")
    * Surge: [boxjs.rewrite.surge.sgmodule](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.surge.sgmodule "BoxJs")
  * 导入本项目订阅: [BilBili.boxjs.json](../blob/main/box/BilBili.boxjs.json?raw=true "📺 BiliBili")
  * 在`应用`-`📺 BiliBili`-`📺 BiliBili: Global`中填写您的设置信息

## 安装链接
### 正式版
  * Loon:
    * 🆕点击一键安装: [DualSubs.plugin](https://api.boxjs.app/loon/import?plugin=https://raw.githubusercontent.com/DualSubs/DualSubs/main/plugin/DualSubs.plugin "🍿 DualSubs for 🎦 Streaming Media Platform") 
    * `插件`链接: [BiliBili.Global.plugin](../raw/main/plugin/BiliBili.Global.plugin "📺 BiliBili: Global")
  * Quantumult X:
    * 🆕点击一键安装: [DualSubs.qxrewrite](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2FDualSubs%2FDualSubs%2Fmain%2Fqxrewrite%2FDualSubs.qxrewrite%3Fraw%3Dtrue%2Ctag%3D%EF%BF%BD%EF%BF%BD%20DualSubs%20for%20%EF%BF%BD%EF%BF%BD%20Streaming%20Media%20Platform%22%5D%7D "🍿 DualSubs for 🎦 Streaming Media Platform")
    * `重写`链接: [BiliBili.Global.snippet](../raw/main/snippet/BiliBili.Global.snippet "📺 BiliBili: Global")
  * Surge(Shadowrocket):
    * 🆕点击一键安装(Shadowrocket): [DualSubs.sgmodule](https://api.boxjs.app/shadowrocket/install?module=https://raw.githubusercontent.com/DualSubs/DualSubs/main/sgmodule/DualSubs.sgmodule "🍿 DualSubs for 🎦 Streaming Media Platform")
    * `模块`链接: [BiliBili.Global.sgmodule](../raw/main/sgmodule/BiliBili.Global.sgmodule "📺 BiliBili: Global")
  * Stash:
    * `覆写`链接: [BiliBili.Global.stoverride](../raw/main/stoverride/BiliBili.Global.stoverride "📺 BiliBili: Global")
### 🧪测试版
  * Surge:
    * `模块`链接: [BiliBili.Global.beta.sgmodule](../raw/main/sgmodule/BiliBili.Global.beta.sgmodule "📺 BiliBili: Global")