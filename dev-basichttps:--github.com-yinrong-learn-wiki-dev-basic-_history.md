# 开发环境
## 安装Ubuntu 16.04 Desktop

## 使用终端（命令行）
1. 打开Ubuntu中的Terminal (Ctrl + Alt + T)
1. 尝试以下命令
    ```sh
    cd
    pwd
    mkdir test-dir
    cd <Tab><Tab>te<Tab><Enter>
    pwd
    ```
1. 学习常用的Shell命令：http://www.jianshu.com/p/c001e145a7d6
1. （初次学习可以跳过这一步）其他shell参考文档：
    * awk http://coolshell.cn/articles/9070.html

## git
1. 在浏览器中打开 http://github.com
1. 搜索yinrong/node-sqlx
1. 点击Fork
1. 复制项目的clone url
1. 代码clone到本地
    ```sh
    git clone http://xxx.com/xxx/xxx
    ```
    如果提示git没有安装，请按照提示安装操作。

1. （初次学习可以跳过这一步），进行实际工作前，你还需要阅读：[GIT Workflow](https://github.com/yinrong/learn/wiki/git-workflow)

## vim
学习Vim基本用法: http://www.jianshu.com/p/5fdcff011e64

你可以用vim打以下文件，进行练习。

```sh
vim ~/node-sqlx/lib/Connection.js
```
如果可以正常的写代码即可继续下一步的学习了。

# NodeJS
## 介绍
https://www.quora.com/Which-is-the-best-choice-Node-js-Java-NIO-or-Go-Golang-Why

## 语言基础
https://www.w3cschool.cn/nodejs/node-js-data-type.html
学习页面中的以下目录项：
数据类型
Buildin对象
函数
语言
对象
模块
包

## nodejs其他
* 理解async/await/promise: http://thecodebarbarian.com/80-20-guide-to-async-await-in-node.js.html
* lodash: https://colintoh.com/blog/lodash-10-javascript-utility-functions-stop-rewriting
* async中的each, eachSeries, waterfall, parallel: https://caolan.github.io/async/docs.html#waterfall
* request基本用法：https://github.com/request/request

# 测试
## 背景
https://www.toptal.com/freelance/your-boss-won-t-appreciate-tdd-try-bdd

![](http://images0.cnblogs.com/blog2015/556811/201506/091634275515002.png)

## 惯例
使用mocha，进行BDD测试，对自己写过的代码的外部接口进行测试。


# 数据库
1. 掌握mysql数据库的以下操作create table,select,select+join,insert,update,delete
1. 掌握mongodb的以下操作find, insert, update, delete
