## vue项目 使用sass

> 以下配置基于 vue2.0, webpack 2.0

1. 安装依赖
```javascript
yarn add node-sass --save-dev
yarn add sass-loader --save-dev
```

2. 配置webpack.config.js文件，添加对应的sass配置
```javascript
yarn add --save-dev css-loader sass-loader style-loader
```
```javascript
 rules: [
   {
     test: '/\.scss$/',
     loaders: ["style", "css", "sass"]
   }
 ]
```

3. 如果需要在vue文件中style标签中使用scss，需要声明
```javascript
 <style lang="scss" scoped="" type="text/css"></style>
```
ps: vue1.0 的写法
```javascript
 <style lang="scss" rel="stylesheet/scss"></style>
```

4. 我使用的是 VSCode 编辑器，故如果要在 .vue 文件中style中编写scss的话，需要安装插件

   参考 [文档](https://segmentfault.com/a/1190000008749631) 使用的是 `vetur`
