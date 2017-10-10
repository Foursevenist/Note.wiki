# 步骤
> 主要参考自[github入门到上传本地项目](http://www.open-open.com/lib/view/open1454507333214.html)
## 新建
### 1.绑定用户
```
git config --global user.name "NeverError"
git config --global user.email "837391242@qq.com"
```
### 2.为Github账户设置SSH key
```
cd ~/.ssh
ls
ssh-keygen -t rsa -C "837391242@qq.com"
//回车-》回车-》回车
```
* 记事本打开id_rsa.pub
* 切换到github，展开个人头像的小三角，点击settings
* 然后打开SSH keys菜单， 点击Add SSH key新增密钥，填上标题，跟仓库保持一致吧，好区分。
* 接着将id_rsa.pub文件中key粘贴到此，最后Add key生成密钥吧。
### 3.上传本地项目到github
#### 3.1建立本地仓库
```
cd F:/workspace/PolygonCutting
git init
//Initialized empty Git repository in C:/Android/git-repositories/new_repository_1/.git/
git add .
//git add frmMapView.cs  单个文件
git commit -m "对文件的描述"
```
#### 3.2关联github仓库
复制仓库SSH地址
```
git remote add origin git@github.com:NeverError/PolygonCutting.git
```
#### 3.3上传本地代码
```
git push -u origin master
yes
```
## 更新
```
cd F:/workspace/PolygonCutting
git add .
//git add frmMapView.cs
git commit -m "文字"
git push -u origin master
```
### 参考
* [提交本地项目到github和提交更新](http://blog.csdn.net/wblyuyang/article/details/49666199)
* [使用git向github中添加项目并更新（备忘录）](http://www.cnblogs.com/tisikcci/p/5684841.html)
*　[GitHub的使用之新建与更新代码](http://www.cnblogs.com/len0031/p/5831571.html)
* [玩转gitHub之更新代码](http://blog.csdn.net/captian_900331/article/details/71275221)
* [本地更新代码同步至github仓库](http://www.cnblogs.com/ssh-007/p/6637055.html)
* [个人常用命令add,commit以及push](http://cache.baiducontent.com/c?m=9f65cb4a8c8507ed4fece7631046893b4c4380146d96864968d4e414c422461e163cb5eb743f4344959e2d3956b21f0baca36d2c761e23b799c28941d9bc866d72c8713b671c805612a24cf48d5125b071cd05b6f45ff0ba812593d8c5d2af0b&p=8436f91985cc43ee1abd9b7e0d14cd&newp=9f769a4789912df008e2947e0f59cb231610db2151d7db116b82c825d7331b001c3bbfb42324140ed7ce766603ad425eebf23273300421a3dda5c91d9fb4c57479d775582f&user=baidu&fm=sc&query=%24+git+commit+-m&qid=ac0c4d4e00004e21&p1=15)
* [七个你无法忽视的Git使用技巧](http://www.oschina.net/news/68437/seven-git-hacks-you-just-cannot-ignore)

## 修改信息
```
git commit --amend -m "信息"
```
* [第二种方法](http://lib.csdn.net/article/git/8585)
### 参考
* [git commit的--amend选项](http://www.cnblogs.com/chaoguo1234/p/5331586.html)
* [git 入门 重写项目历史 git commit --amend](http://www.jianshu.com/p/fc4b6b64fe0a?from=singlemessage)
* [Git 的 commit message 写错了，有办法进行修改么？](https://segmentfault.com/q/1010000000761908/a-1020000000764197)
* [在GIT中修改提交记录](http://www.cnblogs.com/TianFang/p/3540911.html)
* [如何修改Git commit的信息](http://www.cnblogs.com/shenh062326/p/git.html)
* [git commit简介](http://blog.csdn.net/hudashi/article/details/7664409)
* [Git 提交的正确姿势：Commit message 编写指南](http://www.oschina.net/news/69705/git-commit-message-and-changelog-guide)

# 帮助
[git bash使用指南](https://segmentfault.com/a/1190000006683607)

**usage: **

git [--version] [--help] [-C <path>] [-c name=value]
          [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
          [-p | --paginate | --no-pager] [--no-replace-objects] [--bare]
          [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
          <command> [<args>]

These are common Git commands used in various situations:

**start a working area (see also: git help tutorial)**

|字段|说明|
|----|-----|
|clone |    Clone a repository into a new directory|
|init    |  Create an empty Git repository or reinitialize an existing one|

**work on the current change (see also: [git help everyday]**

|字段|说明|
|----|-----|
  |add        |Add file contents to the index|
  |mv        |Move or rename a file, a directory, or a symlink|
  | reset      |Reset current HEAD to the specified state|
  |rm        |Remove files from the working tree and from the index|

**examine the history and state (see also: git help revisions)**
|字段|说明|
|----|-----|
  |bisect    |Use binary search to find the commit that introduced a bug|
  |grep      |Print lines matching a pattern|
  |log        |Show commit logs|
  | show      |Show various types of objects|
  | status    |Show the working tree status|

**grow, mark and tweak your common history**

|字段|说明|
|----|-----|
  |branch    | List, create, or delete branches|
  |checkout  |Switch branches or restore working tree files|
  | commit    |Record changes to the repository
  | diff      |Show changes between commits, commit and working tree, etc
  | merge    | Join two or more development histories together
  | rebase    |Reapply commits on top of another base tip
  | tag      | Create, list, delete or verify a tag object signed with GPG

**collaborate (see also: git help workflows)**

|字段|说明|
|----|-----|
  | fetch      |Download objects and refs from another repository
  |pull      | Fetch from and integrate with another repository or a local branch
|  push      | Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.






# 问题

## **fatal: remote origin already exists.**

[解决方案](http://cache.baiducontent.com/c?m=9f65cb4a8c8507ed4fece7631046893b4c4380146d96864968d4e414c4224617103ab6e37c714c478896203201ad4a5ff7a376346c527ee0869edf0c8ee0cc6932832730721a8746069644ef9d49719266c304feae69f0bb832593df92848009159d44050bddb0d00f5b48dd6f81476fa3f1ca1e5e4810cbba7a3ebe1f363e9e5357b630&p=882a964eddd81ebe0ea8c7710f4782&newp=8b2a971ec09759f208e29775064e94231610db2151d6d5126b82c825d7331b001c3bbfb42324140fd1c57c6300a44d5bebf13c7837092ba3dda5c91d9fb4c57479d331606841&user=baidu&fm=sc&query=fatal%3A+remote+origin+already+exists%2E&qid=9b9f2fc000024ab8&p1=1)

## **error: failed to push some refs to 'git@github.com:NeverError/CuttingPolygon.git'**

[解决方案](http://jingyan.baidu.com/article/f3e34a12a25bc8f5ea65354a.html)
```
$ git pull --rebase origin master
$ git push -u origin master
```
