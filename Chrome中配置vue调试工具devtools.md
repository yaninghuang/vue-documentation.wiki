
**# 简介**

vue-devtools是一款基于chrome游览器的插件，用于调试vue应用，这可以极大地提高我们的调试效率。
下面就介绍一下vue-devtools的安装。

在网上翻了翻，总结了有两种方法安装；第一是直接从chrome商店直接下载安装，然后直接安装，只是这种下载需要翻墙，第二种就是手动安装，以下介绍手动安装的流程。

**1. 下载 vue-devtools 项目到本地**

   打开 vue.js的官网 => 生态系统(工具) =>点击 Devools，跳转到了 https://github.com/vuejs/vue-devtools ；

   网速可以的话直接在本地的目录下 打开cmd， 贴上   **git clone https://github.com/vuejs/vue-devtools** ，
   如果网速不好就下载压缩包，本地解压也是一样的
   不要关闭 cmd 窗口  
   这里我把创建的文件夹命名为  vue-devtools

**2. 使用命令 cd vue-devtools 进入项目，执行安装命令：npm install**

**3. 执行编译命令 npm run build**

**4. 将拓展程序添加至Chrome浏览器**
   * 首先在Chrome浏览器里输入  chrome://extensions/，进入拓展程序页面，点击“加载已解压的扩展程序...”按钮，选择 vue-devtools 目录下的 shell 里面的chrome
   这样就是添加完成，现在打开 network面板，检查一下，打开 更多工具 => 扩展程序 会看到vue的程序框，表示安装成功。在运行vue应用程序的时候就会出现程序应用了


**下面是安装过程中遇到的问题：**

在第二步不成功，并且给出错误提示：


npm ERR! code ELIFECYCLE

npm ERR! errno 1

npm ERR! chromedriver@2.40.0 install: `node install.js`

npm ERR! Exit status 1

npm ERR!

npm ERR! Failed at the chromedriver@2.40.0 install script.

npm ERR! This is probably not a problem with npm. There is likely additional logging output above.


npm ERR! A complete log of this run can be found in:

npm ERR!     C:\Users\yanin\AppData\Roaming\npm-cache\_logs\2018-07-05T13_08_40_127Z-debug.log

这个时候执行命令：

npm install chromedriver --chromedriver_cdnurl=http://cdn.npm.taobao.org/dist/chromedriver

成功后，再执行  npm install 就会成功
    