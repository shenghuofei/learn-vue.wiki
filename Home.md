# 学习vue
### [vue-loader使用文档](https://vue-loader-v14.vuejs.org/zh-cn/start/setup.html)
### [vue文档](https://vuefe.cn/v2/guide/components.html) 
### [vue-router文档](https://router.vuejs.org/zh-cn/)   
### [vuex文档](https://vuex.vuejs.org/zh-cn/)  
### [vue项目开发步骤](https://blog.csdn.net/qianxing111/article/details/78526000) 
### [axios http请求使用文档](https://www.kancloud.cn/yunye/axios/234845)
### [pug 模板引擎文档](https://pugjs.org/zh-cn/api/getting-started.html)
### [开始项目实例(使用element-ui)](https://aotu.io/notes/2016/10/13/vue2/index.html)
### [element-ui文档](http://element-cn.eleme.io/#/zh-CN/component/installation)
### [lodash文档](http://www.css88.com/doc/lodash/#_atobject-paths)
### [es6入门](http://es6.ruanyifeng.com/#docs/object)
### 开始项目		
```
# 安装brew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
# 安装nodejs
brew install nodejs
安装vue-cli，webpack
npm install vue-cli webpack || npm install -g @vue/cli  webpack 
vue init webpack hello-vue || vue create hello-vue
cd hello-vue
npm run serve # ready to go!
# 安装依赖(bulma vue-bulma-datepicker vue-strap可选)
npm install sass-loader node-sass less-loader style-loader css-loader file-loader element-ui axios pug
#使用element-ui最终main.js如下：
import Vue from 'vue'
import App from './App'
import router from './router'
import ElementUI from 'element-ui'
import 'element-ui/lib/theme-chalk/index.css'
Vue.config.productionTip = false
Vue.use(ElementUI)
/* eslint-disable no-new */
new Vue({
  el: '#app',
  router,
  components: { App },
  template: '<App/>'
})
```