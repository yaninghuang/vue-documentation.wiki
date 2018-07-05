**问题背景** 

vue2.x spa 在IE11下显示空白。只正常加载了页面的标题

**问题分析** 

vue spa 是用webpack构建工具搭建的项目，在浏览器加载的只有index.html这一个页面，页面有标题显示说明webpack正常编译已经完成，在其他浏览器（Chrome,fireFox）显示正常,说明webpack编译不仅是已经完成，而且是正确地完成，那么这就是兼容性的问题了。

**造成原因**

Babel 默认只转换新的 JavaScript 句法（syntax），而不转换新的 API ，比如 Iterator、Generator、Set、Maps、Proxy、Reflect、Symbol、Promise 等全局对象，以及一些定义在全局对象上的方法（比如 Object.assign）都不会转码。

**解决办法**

为了解决这个问题，我们使用一种叫做 Polyfill（代码填充，也可译作兼容性补丁） 的技术。简单地说，polyfill即是在当前运行环境中用来复制（意指模拟性的复制，而不是拷贝）尚不存在的原生 api 的代码。

**实施解决**

1. npm install --save-dev babel-polyfill
   
2. 在入口文件main.js引入  =>  import 'babel-polyfill'

   这一步完了之后，打开package.json, 在 devDependencies 部分里面多了一个   

   "babel-polyfill": "^6.26.0"  

   这说明安装成功了

3. 在 build/webpack.base.conf.js 配置文件中做各修改

module.exports = {

    entry: {

        app: ["babel-polyfill", "./src/main.js"]

    }

};

替换原来的：

module.exports = {

    entry: {

        app: './src/main.js'

    }

}

这样补丁就算打好了，刷新IE11浏览器发现并没有改变，然后关了浏览器重新打开，输入地址，成功了！ Year!!
