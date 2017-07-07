# vue项目 使用postcss-pxtorem

> 参考 `ant-mobile` 的高清方案，把高清方案应用在 `vue-cli` 中；</br>
由于 `vue-cli` 中`webpack`的相关配置已经整合，故不使用传统的添加方式在`module`中添加，而是修改 `vue-cli`中的配置；<br/>
此方案可以兼容 `.vue`文件中的样式，也可以兼容 `@import` 的 css 样式

【安装依赖】
```javascript
yarn add --save-dev postcss-pxtorem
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
