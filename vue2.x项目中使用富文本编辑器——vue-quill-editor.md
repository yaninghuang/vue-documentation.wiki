   近期因为项目的需求要用到富文本编辑器，再往上找了几款，但是在vue项目中使用较多的就是quill，然后网上介绍的也比较多，所以就选中了这个在项目中使用。这一款算是比较轻量，比较灵巧，可以自己决定是用什么，也可以加入自己的想法。以下我就介绍一下关于quill的使用方法以及在使用中需要注意的几点
* 1：安装  npm install vue-quill-editor -S
* 2：在组件中导入相关的样式表等
   import Vue from 'vue'
   import VueQuillEditor from 'vue-quill-editor'
   Vue.use(VueQuillEditor);
   import 'quill/dist/quill.core.css'
   import 'quill/dist/quill.snow.css'
   import 'quill/dist/quill.bubble.css'
   import {quillEditor,Quill} from 'vue-quill-editor'







