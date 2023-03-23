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
    * [BiliBili.Global.plugin](../blob/main/plugin/BiliBili.Global.plugin?raw=true "📺 BiliBili: Global")
  * Quantumult X:
    * [BiliBili.Global.snippet](../blob/main/snippet/BiliBili.Global.snippet?raw=true "📺 BiliBili: Global")
  * Surge:
    * [BiliBili.Global.sgmodule](../blob/main/sgmodule/BiliBili.Global.sgmodule?raw=true "📺 BiliBili: Global")
  * Stash:
    * [BiliBili.Global.stoverride](../blob/main/stoverride/BiliBili.Global.stoverride?raw=true "📺 BiliBili: Global")
### 🧪测试版
  * Surge:
    * [BiliBili.Global.beta.sgmodule](../blob/main/sgmodule/BiliBili.Global.beta.sgmodule?raw=true "📺 BiliBili: Global")