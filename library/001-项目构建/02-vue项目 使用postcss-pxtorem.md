# vue项目 使用postcss-pxtorem

> 参考 `ant-mobile` 的高清方案，把高清方案应用在 `vue-cli` 中；</br>
由于 `vue-cli` 中`webpack`的相关配置已经整合，故不使用传统的添加方式在`module`中添加，而是修改 `vue-cli`中的配置；<br/>
此方案可以兼容 `.vue`文件中的样式，也可以兼容 `@import` 的 css 样式

【安装依赖】
```javascript
yarn add --save-dev postcss-pxtorem postcss-loader
```

【修改`vue-cli`配置文件】
1. `vue-loader.conf.js` 添加代码
```javascript
,
postcss: [
    require('postcss-pxtorem')({
      rootValue: 100,
      propWhiteList: []
    })
  ]
```

2. 此版本 `vue-cli` 基于的是 `webpack 2.0`，在 `utils.js`中添加参数 `?importLoaders=1`，如下
```javascript
var cssLoader = {
  loader: 'css-loader?importLoaders=1',
  options: {
     minimize: process.env.NODE_ENV === 'production',
     sourceMap: options.sourceMap,
  }
}
```

【引入高清脚本】
```javascript
<script>
 !function(e){function t(a){if(i[a])return i[a].exports;var n=i[a]={exports:{},id:a,loaded:!1};return e[a].call(n.exports,n,n.exports,t),n.loaded=!0,n.exports}var i={};return t.m=e,t.c=i,t.p="",t(0)}([function(e,t){"use strict";Object.defineProperty(t,"__esModule",{value:!0});var i=window;t["default"]=i.flex=function(e,t){var a=e||100,n=t||1,r=i.document,o=navigator.userAgent,d=o.match(/Android[\S\s]+AppleWebkit\/(\d{3})/i),l=o.match(/U3\/((\d+|\.){5,})/i),c=l&&parseInt(l[1].split(".").join(""),10)>=80,p=navigator.appVersion.match(/(iphone|ipad|ipod)/gi),s=i.devicePixelRatio||1;p||d&&d[1]>534||c||(s=1);var u=1/s,m=r.querySelector('meta[name="viewport"]');m||(m=r.createElement("meta"),m.setAttribute("name","viewport"),r.head.appendChild(m)),m.setAttribute("content","width=device-width,user-scalable=no,initial-scale="+u+",maximum-scale="+u+",minimum-scale="+u),r.documentElement.style.fontSize=a/2*s*n+"px"},e.exports=t["default"]}]);
flex(100, 1);
</script>
```
