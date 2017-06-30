# GIT工作流程规范

本文中的代码都是示例，请根据实际需要，替换命令中的参数。如想了解每个命令的详细用法，请检索GIT相关文档。

## 个人开发流程
-------------------------
1. 下载代码仓库
    ```
    git clone https://github.com/yinrong/learn.wiki.git learn.wiki
    cd learn.wiki
    ```

1. 基于最新的`master`，创建自己的分支
    ```sh
    git fetch
    git checkout -b yin origin/master
    ```
    一般开发人员在自己的Branch上进行开发，不需要跟别人共享。Branch的名字一般使用自己的名字，或者任务关键字。这里假设分支名称为yin.

1. 代码修改后，提交代码
    ```sh
    git add -A
    git commit -a
    ```
    在Commit信息编辑器中（建议设置为Vim），填写规范、简明扼要的说明，并且关联任务管理工具。Commit信息举例：
    ```
    TG-123 [TYPE] 重构XXXX模块
    ```
    其中，TYPE可以是：
    * refactor 重构。注意，这种类型要求：不改变接口、不改变程序行为。
    * feature 新的产品需求，新的功能模块。
    * bugfix 修复BUG. 修正原有的错误行为。
    * interface 接口变更。这种类型标明，其他相关模块会受到影响。
    * other 其他
    
1. 上传Commit.
    ```sh
    git push origin yin
    ```

1. 继续修改代码
   
   如果`master`上产生了新的改动，你需要把它拉取到自己的分支上。
   ```sh
   git pull --rebase origin master
   ```
   
   修改代码后，继续提交。
    ```sh
    git add -A
    git commit -a
    ```
    
    上传Commit.
    ```sh
    git push origin yin
    ```
    
    重复这一过程，直到本次任务开发完毕。

1. 本次任务完成后，对比一下自己的代码和master
   ```shell
   git fetch
   git rebase origin/master
   git diff origin/master..yin
   ```
   通过对比，可以检查一下错误，看是否改变了不该改变的代码。如果用，用上一步的方法，修改代码，提交新的Commit并上传。

1. 在git.jd.com的Web界面上创建一个Merge Request（类似于github上的pull request）

    创建Merge Request的按钮，在首页会自动出现；如果没有，浏览到代码所在的项目，在Merge Request页面可以找到相应的按钮；点击后按照提示操作即可。

    Merge Request创建以后，assign给代码评审人（通常是你的导师或领导），也可以把merge request的url发送给代码评审人。

1. 根据代码评审意见继续修改代码

    按照上面“继续修改代码”的方法，根据评审意见，修改你的代码。

1. 代码评审完毕

    评审人回复“评审通过”以后，请把多个Commit合并成一个（如果只有一个Commit，可以跳过这一步），除非本次任务，从逻辑上分为多个Commit更清晰。
    ```sh
    git rebase -i HEAD~5
    # 进入了VIM编辑器，操作完成后，保存，回到终端
    git push -f origin yin # 这一步是危险操作！会覆盖之前上传的全部代码！
    ```
    
    “合并多个Commit”的步骤有些复杂，如果第一次使用，请提前用以下命令备份你的代码目录，以防万一。
    ```sh
    cp -r . ../yin-bak
    ```
    
    “合并多个Commit”的具体操作步骤，可以参考下面任一文章：
    * https://github.com/Jisuanke/tech-exp/issues/13
    * http://www.jianshu.com/p/964de879904a
    
    完成后，确保assign给评审人或者通知他合并代码。如果你有合并代码的权限，评审人会assign回给你，并回复“ok”，这之后，你就可以在合适的时机合并代码了。

1. 代码合并后，请删除自己的分支。如果中途放弃开发，也要删除自己的分支。

