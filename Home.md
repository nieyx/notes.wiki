### express 项目的创建
### 安装bower
+ 全局安装bower
```
npm install bower -g 
// 安装完成后，文件默认存在的路径是：C:\Program Files\nodejs\node_global
```
+ 安装完成后，要设置环境变量
    - NODE_PATH ： C:\Program Files\nodejs\node_global
    - 将NODE_PATH添加到path，用%%连接，%NODE_PATH%
+ 查看是否安装成功
    - bower -v // 显示版本号，就说明安装成功
### 安装express
+ 全局安装
```
npm install express -g 
```
### 安装express-generator
+ 全局安装
```
npm install express-generator -g 
```
### 安装supervisor
+ 全局安装
```
npm install supervisor -g 
```
### 新建项目
+  express -e renderManager 

### express 的项目目录
+ app.js 项目的入口，可以自己改成其他的名字
+ node_modules 存放依赖库
+ package.json 项目依赖的配置信息
+ public 存放静态文件，如img，css，js文件
+ <strong>routes</strong> 路由文件
+ views 页面文件
    - 打开views的文件夹，如果觉得index.ejs不方便，可以对app.js进行设置，
    - 设置步骤如下
    ```
    将
    app.set('view engine','ejs') 
    替换成为
    app.engine('.html',ejs._express);
    app.set('view engine','.html');// 其中ejs变量是需要引用require ejs的模块
    var ejs = require('ejs');
    ```