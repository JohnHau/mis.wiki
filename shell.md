### bash
```
tr -s " " < logfile #compress space
```


send udp data
echo "hello world" > /dev/udp/127.0.0.1/8900

tar
c – Creates a new .tar archive file.
v – Verbosely show the .tar file progress.
f – File name type of the archive file.
Create tar Archive File
tar -cvf tecmint-14-09-12.tar /home/tecmint/

Create tar.gz Archive File
tar cvzf MyImages-14-09-12.tar.gz /home/MyImages
OR
tar cvzf MyImages-14-09-12.tgz /home/MyImages

Create tar.bz2 Archive File
tar cvfj Phpfiles-org.tar.bz2 /home/php
OR
tar cvfj Phpfiles-org.tar.tbz /home/php
OR 
tar cvfj Phpfiles-org.tar.tb2 /home/php

Untar tar Archive File
Untar files in Current Directory
tar -xvf public_html-14-09-12.tar

Untar files in specified Directory ##
tar -xvf public_html-14-09-12.tar -C /home/public_html/videos/

Uncompress tar.gz Archive File
tar -xvf thumbnails-14-09-12.tar.gz

Uncompress tar.bz2 Archive File
tar -xvf videos-14-09-12.tar.bz2


List Content of tar Archive File
tar -tvf uploadprogress.tar

List Content tar.gz Archive File
tar -tvf staging.tecmint.com.tar.gz



List Content tar.bz2 Archive File
tar -tvf Phpfiles-org.tar.bz2


Untar Single file from tar File
tar -xvf cleanfiles.sh.tar cleanfiles.sh
OR
tar --extract --file=cleanfiles.sh.tar cleanfiles.sh

Untar Single file from tar.bz2 File
tar -jxvf Phpfiles-org.tar.bz2 home/php/index.php
OR
tar --extract --file=Phpfiles-org.tar.bz2 /home/php/index.php


Untar Multiple files from tar, tar.gz and tar.bz2 File
tar -xvf tecmint-14-09-12.tar "file 1" "file 2" 
tar -zxvf MyImages-14-09-12.tar.gz "file 1" "file 2" 
tar -jxvf Phpfiles-org.tar.bz2 "file 1" "file 2"

Extract Group of Files using Wildcard
tar -xvf Phpfiles-org.tar --wildcards '*.php'
tar -zxvf Phpfiles-org.tar.gz --wildcards '*.php'
tar -jxvf Phpfiles-org.tar.bz2 --wildcards '*.php'


Add Files or Directories to tar Archive File
tar -rvf tecmint-14-09-12.tar xyz.txt
tar -rvf tecmint-14-09-12.tar php


Add Files or Directories to tar.gz and tar.bz2 files
tar -rvf MyImages-14-09-12.tar.gz xyz.txt
tar -rvf Phpfiles-org.tar.bz2 xyz.txt

How To Verify tar, tar.gz and tar.bz2 Archive File
tar tvfW tecmint-14-09-12.tar


Check the Size of the tar, tar.gz and tar.bz2 Archive File
tar -czf - tecmint-14-09-12.tar | wc -c
12820480

tar -czf - MyImages-14-09-12.tar.gz | wc -c
112640

tar -czf - Phpfiles-org.tar.bz2 | wc -c
20480

### sed
```
sed 's/^$/d' logfile #delete blank lines
```
### git
git pull命令的作用是，取回远程主机某个分支的更新，再与本地的指定分支合并。它的完整格式稍稍有点复杂。

$ git pull <远程主机名> <远程分支名>:<本地分支名>
比如，取回origin主机的next分支，与本地的master分支合并，需要写成下面这样。

$ git pull origin next:master
如果远程分支是与当前分支合并，则冒号后面的部分可以省略。

$ git pull origin next

git merge --no-ff branchname

git push origin BEATS_i.MXRTsupport_SMB --force

git diff BEATS_i.MXRTsupport_SMB_t01  test_bapi_smb_bak_t01  > ../mylog

git diff --name-only BEATS_i.MXRTsupport_SMB_t01  test_bapi_smb_bak_t01  > ../mylog

git diff remotes/origin/BEATS_i.MXRTsupport_SMB  BEATS_i.MXRTsupport_SMB_t01



git branch
git branch -r
git branch -a
git branch -av
git remote -v

git remote show origin

git diff --name-only HEAD^ HEAD
git diff HEAD^ HEAD

git diff --cached
git diff HEAD
git diff

git show  //???

git reflog 

git reset --hard 9e22c02

git push origin test:haha #将本地test分支推送到远程haha分支
git branch -a


git pull <远程主机名> <远程分支名>:<本地分支名


git branch //查看本地所有分支 
git branch -r //查看远程所有分支
git branch -a //查看本地和远程的所有分支
git branch <branchname> //新建分支
git branch -d <branchname> //删除本地分支
git branch -d -r <branchname> //删除远程分支，删除后还需推送到服务器
git push origin:<branchname>  //删除后推送至服务器
git branch -m <oldbranch> <newbranch> //重命名本地分支


git fetch 命令：

$ git fetch <远程主机名> //这个命令将某个远程主机的更新全部取回本地

如果只想取回特定分支的更新，可以指定分支名：
$ git fetch <远程主机名> <分支名> //注意之间有空格

最常见的命令如取回origin 主机的master 分支：
$ git fetch origin master

取回更新后，会返回一个FETCH_HEAD ，指的是某个branch在服务器上的最新状态，我们可以在本地通过它查看刚取回的更新信息：
$ git log -p FETCH_HEAD

前面提到，git pull 的过程可以理解为：

git fetch origin master //从远程主机的master分支拉取最新内容 
git merge FETCH_HEAD    //将拉取下来的最新内容合并到当前所在的分支中

即将远程主机的某个分支的更新取回，并与本地指定的分支合并，完整格式可表示为：

$ git pull <远程主机名> <远程分支名>:<本地分支名>

如果远程分支是与当前分支合并，则冒号后面的部分可以省略：

$ git pull origin next


一旦远程主机的版本库有了更新（Git术语叫做commit），需要将这些更新取回本地，这时就要用到git fetch命令;

常用命令
git fetch
$ git fetch <远程主机名>
上面命令将某个远程主机的更新，全部取回本地;
git fetch命令通常用来查看其他人的进程，因为它取回的代码对你本地的开发代码没有影响;
git fetch <远程主机名> <分支名>
$ git fetch <远程主机名> <分支名>
上面命令取回特定分支的更新；
例如：取回origin主机的master分支，如下：
$ git fetch origin master
取回的更新，在本地主机上要用"远程主机名/分支名"的形式读取。比如origin主机的master，就要用origin/master读取；
代码合并
详细操作步骤

在本地新建一个temp分支，并将远程origin仓库的master分支代码下载到本地temp分支；
$ git fetch origin master:temp

比较本地代码与刚刚从远程下载下来的代码的区别；
$ git diff temp

合并temp分支到本地的master分支;
$ git merge temp

如果不想保留temp分支，删除;
$ git branch -d temp
直接使用 git fetch 命令
git fetch
创建并更新本地远程分支。即创建并更新origin/xxx 分支，拉取代码到origin/xxx分支上;
在FETCH_HEAD中设定当前分支-origin/当前分支对应，如直接到时候git merge就可以将origin/abc合并到abc分支上;
git fetch origin
手动指定了要fetch的remote。在不指定分支时通常默认为master；
git fetch origin dev
指定远程remote和FETCH_HEAD，并且只拉取该分支的提交;
对比git pull
与git pull相比git fetch相当于是从远程获取最新版本到本地，但不会自动merge。如果需要有选择的合并git fetch是更好的选择。效果相同时git pull将更为快捷;


git reset --soft HEAD^
git reset HEAD file
git checkout -- file

git checkout <another-branch> <path-to-file> [<one-more-file> ...]
git status
git commit -m "'Merge' specific file from '<another-branch>'"

git-diff can show you the difference between two commits:
git diff mybranch master -- myfile.cs
Or, equivalently:
git diff mybranch..master -- myfile.cs

### VIM
set syntax=on
set nu
set autoindent
set smartindent
set cindent
set nofixeol


