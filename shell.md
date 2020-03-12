### vim
support chinese
in .vimrc  setup below lines
set fileencodings=utf-8,ucs-bom,gb18030,gbk,gb2312,cp936
set termencoding=utf-8
set encoding=utf-8

**全选（高亮显示**）：按esc后，然后ggvG或者ggVG

**全部复制：**按esc后，然后ggyG

**全部删除：**按esc后，然后dG



解析：

**gg：**是让光标移到首行，在**vim**才有效，vi中无效 

**v ：** 是进入Visual(可视）模式 

**G ：**光标移到最后一行 

**选**中内容以后就可以其他的操作了，比如： 
**d**  删除**选**中内容 
**y**  复制**选**中内容到0号寄存器 
**"+y**  复制**选**中内容到＋寄存器，也就是系统的剪贴板，供其他程序用 

ci'、ci"、ci(、ci[、ci{、ci< - 分别更改这些配对标点符号中的文本内容
di'、di"、di(或dib、di[、di{或diB、di< - 分别删除这些配对标点符号中的文本内容
yi'、yi"、yi(、yi[、yi{、yi< - 分别复制这些配对标点符号中的文本内容
vi'、vi"、vi(、vi[、vi{、vi< - 分别选中这些配对标点符号中的文本内容

比如要操作的文本如下：

111"222"333

将光标移到"222"的任何一个字符处输入命令 di" ,文本会变成： 111""333

若输入命令 da" ,文本会变成： 111333

**比如我要复制从第9行到第15行的数据，复制到第16行1、这个最好用，强烈推荐**
：行号9 ，行号15 copy 行号16                                        将行号9到行号15的内容复制到行号16所在行的后面。
：行号9 ，行号15 move 行号16                                       将行号9到行号15的文本内容移动到行号16所在行的后面。

把光标移到第9行
shift + v
再把光标移到第15行
ctrl + c
再再把光标移到第16行
p
备注：
查询行号，在不可编辑模式下输入：set number







```
va{ 选中{}中间内容，包括{}
vi< 选中<>中间内容
vi[ 选中[]中间内容
vit 选中中间的内容
vi” 选中”"中间内容
vi’ 选中”中间的内容、
vis 选中一个句子
vib 选中一个block
viw 选中一个单词
vip 选中一个段落
```

用 v 命令进入的字符可视化模式（Characterwise visual mode)。文本选择是以字符为单位的。

用 V 命令进入的行可视化模式（Linewise visual mode)。文本选择是以行为单位的。

用 ctrl-V 进入的块可视化模式（Blockwise visual mode）。可以选择一个矩形内的文本。

### cmake

project(Demo1) #表示项目名称是Demo1

add_executable(Demo main.c) # 将名为 main.c 的源文件编译成一个名称为 Demo 的可执行文件

add_executable(Demo main.c MathFunctions.c) # 将名为 main.c MathFunctions.c 的源文件编译成一个名称为 Demo 的可执行文件

如果源文件很多，把所有源文件的名字都加进去将是一件烦人的工作。

更省事的方法是使用 aux_source_directory 命令，该命令会查找指定目录下的所有源文件，然后将结果存进指定变量名。其语法如下：

aux_source_directory(\<dir\> \<variable\>)

使用命令 add_subdirectory 指明本项目包含一个子目录 math，这样 math 目录下的 CMakeLists.txt 文件和源代码也会被处理 

使用命令 target_link_libraries 指明可执行文件 main 需要连接一个名为 MathFunctions 的链接库 

\# 查找当前目录下的所有源文件

\# 并将名称保存到 DIR_LIB_SRCS 变量

aux_source_directory(. DIR_LIB_SRCS)

\# 生成链接库

add_library (MathFunctions ${DIR_LIB_SRCS})

在该文件中使用命令 add_library 将 src 目录中的源文件编译为静态链接库


 CMake 允许为项目增加编译选项，从而可以根据用户的环境和需求选择最合适的编译方案。

例如，可以将 MathFunctions 库设为一个可选的库，如果该选项为 ON ，就使用该库定义的数学函数来进行运算。否则就调用标准库中的数学函数库。




























### bash

send udp data from command line

echo “hello world!” > /dev/udp/192.168.1.27/8080



显示不可见字符

在Linux中，cat -A file可以把文件中的所有可见的和不可见的字符都显示出来，在Vim中，如何将不可见字符也显示出来呢？

如果只是想在Vim中查看的话，可以这样:%!cat -A在Vim中调用cat转换显示。这样的做法不便于编辑，其实Vim本身是可以设置显示不可见字符的。

只需要:set invlist即可以将不可见的字符显示出来，例如，会以^I表示一个tab符，$表示一个回车符等。


















统计空行

$cat file.log | grep '^\s*$' | wc -l

$cat file.log | grep "^\s*$" | wc -l


***print ascii***

$printf %d \'a

$printf "%d"  \'a

$printf %x \'a

$printf %x "'a"


$printf %x  117
75
$printf "\x75\n"
u




```
tr -s " " < logfile #compress space
```
批量改文件名

for file in `ls *.jpg`;do mv $file `echo $file|sed 's/_finished//g'`;done;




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

diff options

-a 把所有文件看出文本心事，并对它们进行逐行比较，即使它们看起来不是文件文件

-b 忽略空格

-B 忽略空白行

-i 忽略大小写

--brief 只报告两个文件是否相同，不报告详细的不同信息

-c 使用上下文输出格式

-d 改变算法，使得diff命令可能找到一个更小的文件差异

-e 产生一个将文件1变成文件2的“ed script”

-r 比较目录时递归比较子目录

-b 支持Unix的兼容性

-n RCS格式

-N 在目录比较中，如果一个文件只出现在第一个目录中，那么认为它在另外一个目录中也出现，并且为空

-p 显示不同的信息位于哪个C函数中

-P 在目录比较中，如果一个文件只出现在第二个目录中，那么认定它在另外一个目录中也出现，并且为空

--paginate 通过pr输出，并且标记页数

-q 不报告差异，只说明两者内容是否有差异

-s 当比较的两个文件相同时报告信息

-t 输出时，[tab]键按照空格键来输出

-T 输出时，[tab]键输出，而非空格键

-u 使用统一的输出格式

-y 输出使用对比格式

选择参数

-D<宏名字> 引入if-then-else输出格式来预处理宏名称

-s<文件> 比较文件时，从指定的文件进行比较

--from-file<文件> 同所有的操作数比较指定的文件，可以是目录

--new-group-format=<模式> 用指定的模式，按照 if-then-else方式，输出第二个文件中的一组行内容

--help 显示帮助信息

--version 显示版本信息




















### git


git stash命令可用于临时保存和回复修改，可跨分支。

注：在未add之前才能执行stash！！！！

git stash [save message]
保存，save为可选项，message为本次保存的注释
git stash list
所有保存的记录列表
git stash pop stash@{num}
恢复，num是可选项，通过git stash list可查看具体值。只能恢复一次
git stash apply stash@{num}
恢复，num是可选项，通过git stash list可查看具体值。可回复多次
git stash drop stash@{num}
删除某个保存，num是可选项，通过git stash list可查看具体值
git stash clear
删除所有保存




.gitignore
*.o
project/Objects/
project/Listings/

git rm -r --cached .

常用匹配示例
bin/: 忽略当前路径下的bin文件夹，该文件夹下的所有内容都会被忽略，不忽略 bin 文件

/bin: 忽略根目录下的bin文件

/*.c: 忽略 cat.c，不忽略 build/cat.c

debug/*.obj: 忽略 debug/io.obj，不忽略 debug/common/io.obj 和 tools/debug/io.obj

**/foo: 忽略/foo, a/foo, a/b/foo等

a/**/b: 忽略a/b, a/x/b, a/x/y/b等

!/bin/run.sh: 不忽略 bin 目录下的 run.sh 文件

*.log: 忽略所有 .log 文件

config.php: 忽略当前路径的 config.php 文件

.gitignore规则不生效

.gitignore只能忽略那些原来没有被track的文件，如果某些文件已经被纳入了版本管理中，则修改.gitignore是无效的。

解决方法就是先把本地缓存删除（改变成未track状态），然后再提交:

git rm -r --cached .

git add .

git commit -m 'update .gitignore'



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
git branch //查看本地所有分支 

git branch -r //查看远程所有分支

git branch -a //查看本地和远程的所有分支

git branch <branchname> //新建分支

git branch -d <branchname> //删除本地分支

git branch -d -r <branchname> //删除远程分支，删除后还需推送到服务器
git push origin:<branchname>  //删除后推送至服务器

git branch -m <oldbranch> <newbranch> //重命名本地分支
/**
*重命名远程分支：
*1、删除远程待修改分支
*2、push本地新分支到远程服务器
*/

//git中一些选项解释:

-d
--delete：删除

-D
--delete --force的快捷键

-f
--force：强制

-m
--move：移动或重命名

-M
--move --force的快捷键

-r
--remote：远程

-a
--all：所有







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


***git fetch 命令：***

取回远程master分支的更新
$git fetch origin master

比较本地版本与上面拉取的更新
$git diff HEAD FETCH_HEAD
or
$git diff master origin/master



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


git fetch从远程分支拉取代码。

fetch常结合merge一起用，git fetch + git merge == git pull
一般要用git fetch+git merge，因为git pull会将代码直接合并，造成冲突等无法知道，fetch代码下来要git diff orgin/xx来看一下差异然后再合并。

1. FETCH_HEAD概念

指定某个branch在服务器上最新状态。

    我们切到 dev分支 上，git fetch一下，然后看看FETCH_HEAD内容。

    $cat .git/FETCH_HEAD
    01e8809a7861a55f7a403981f2f1bcd68603e33a branch 'dev' of https://github.com/Moonergfp/learngit
    ff47932aba92e0eaec6c75ce8112d2f24d890dab not-for-merge
    branch 'develop' of https://github.com/Moonergfp/learngit
    ff47932aba92e0eaec6c75ce8112d2f24d890dab not-for-merge
    branch 'master' of https://github.com/Moonergfp/learngit

第一列是版本号，第二列是当前FETCH_HEAD是否将要合并的，第三列是git版本库路径。
如上3行中，dev就是要默认指定merge的分支。直接git merge就可以merge把origin/dev到dev分支上。

    切到master分支fetch看

    ff47932aba92e0eaec6c75ce8112d2f24d890dab branch 'master' of https://github.com/Moonergfp/learngit
    fb515ac7195a9cf210839a4b4941e1e31c55067d not-for-merge
    branch 'dev' of https://github.com/Moonergfp/learngit
    01e8809a7861a55f7a403981f2f1bcd68603e33a not-for-merge
    branch 'dev2' of https://github.com/Moonergfp/learngit
    ff47932aba92e0eaec6c75ce8112d2f24d890dab not-for-merge
    branch 'develop' of https://github.com/Moonergfp/learngit

可以看到当前要合并的是master分支。

2. 用法

    git fetch
    具体细节分2步走：
    a. 创建并更新本 地远程分支。即创建并更新origin/xxx 分支，拉取代码到origin/xxx分支上。
    b. 在FETCH_HEAD中设定当前分支-origin/当前分支对应，如直接到时候git merge就可以将origin/abc合并到abc分支上。

缺点：会拉取当前项目的所有分支的commit。这样没必要，如当前项目有很多人在参与，那么就会有很多分支，那么其他分支的提交也会拉取下来，你得等半天下下来。

    $ git fetch
    remote: Counting objects: 6, done.
    remote: Compressing objects: 100% (4/4), done.
    remote: Total 6 (delta 0), reused 0 (delta 0), pack-reused 0
    Unpacking objects: 100% (6/6), done.
    From https://github.com/Moonergfp/learngit
    7c5a386..b008b08 abc -> origin/abc
    ff47932..6f28960 master -> origin/master

    git fetch origin
    只是手动指定了要fetch的remote。

    git fetch origin branch1
    设定当前分支的 FETCH_HEAD' 为远程服务器的branch1分支`.

    注意: 在这种情况下, 不会在本地创建本地远程分支, 这是因为:

    这个操作是git pull origin branch1的第一步, 而对应的pull操作,并不会在本地创建新的branch.

    一个附加效果是:

    这个命令可以用来测试远程主机的远程分支branch1是否存在, 如果存在, 返回0, 如果不存在, 返回128, 抛出一个异常.

    git fetch origin branch1:branch2
    只要明白了上面的含义, 这个就很简单了,
    首先执行上面的fetch操作
    使用远程branch1分支在本地创建branch2(但不会切换到该分支),
    如果本地不存在branch2分支, 则会自动创建一个新的branch2分支,
    如果本地存在branch2分支, 并且是`fast forward', 则自动合并两个分支, 否则, 会阻止以上操作.

    git fetch origin :branch2
    等价于: git fetch origin master:branch2



***git 本地分支追踪远程分支***
在本地初始化仓库，提交代码时会出现，上游为空，当前分支为选择，等错误提示。其实就是本地仓库分支和远程仓库分支并未进行关联，即本地分支未追踪到远程分支。
1.本地和远程的状态
本地：本地所有的文件显示，是本地仓库的所有文件，当你在此文件夹进入git Bash Here首行末尾会显示当前所在分支（一般是默认的本地分支master）本地可以创建多个分支，但当前仓库会显示当前所在分支的文件，即当前文件夹文件的显示就是当前分支内的文件。

查看本地分支追踪远程分支 
远程：远程有多个分支，但会有一个默认分支，用于服务器部署。


2.查看本地分支及追踪的分支
git branch -vv
显示本地所有分支，*表示当前所在分支，[远程分支]表示当前本地分支追踪的远程分支，最后一个是最近一次提交的注释。上图显示的追踪是正常的。

4.查看远程分支
git branch -a

3.设置远程跟踪
git branch --set-upstream-to=origin/<branch> master
设置本地分支master跟踪origin/<branch>远程分支成功



在远程分支的基础上建立develop分支，并且让develop分支追踪origin/develop远程分支。
git checkout -b develop origin/develop

将branch-name分支追踪远程分支origin/branch-name
git branch --set-upstream branch-name origin/branch-name

设置当前分支跟踪远程分支origin/serverfix
git branch -u origin/serverfix



查看本地分支和远程分支的跟踪关系
git branch -vv

比如输入
$ git branch -vv
  develop   08775f9 [origin/develop] develop
  feature_1 b41865d [origin/feature_1] feature_1
* master    1399706 [my_github/master] init commit

develop分支跟踪origin/develop
feature_1分支跟踪origin/feature_1
master跟踪了my_github/master，且当前分支为master分支

那么假如我此时想要将master的改变推送到origin服务器的master分支上：
$ git checkout master//切换到master分支
...
$ git branch -u origin/master//将当前分支跟踪origin/master
Branch 'master' set up to track remote branch 'master' from 'origin'.


之后就可以执行git add和git commit了
现在再查看一下本地和远程的分支关系：

$ git branch -vv
  develop   08775f9 [origin/develop] develop
  feature_1 b41865d [origin/feature_1] feature_1
* master    1399706 [origin/master] init commit

master已经跟踪了origin/master了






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



--- a/main.c
+++ b/main.c
@@ -5,6 +5,5 @@
 int main(int argc,char*argv[])
 {
   printf("hello world github\n");
-  printf("from A\n");
   return 0;
 }

***Check HEAD pointer***

如果想看 HEAD 指向，可以通过 cat .git/HEAD 查看， 如果 HEAD 指向的是一个引用，还可以用 git symbolic-ref HEAD 查看它的指向。
如果想看 FETCH_HEAD 指向，可以通过 cat .git/FETCH_HEAD 查看





创建分支： $ git branch mybranch
切换分支： $ git checkout mybranch
创建并切换分支： $ git checkout -b mybranch

更新master主线上的东西到该分支上：$git rebase master

切换到master分支：$git checkout master

更新mybranch分支上的东西到master上：$git rebase mybranch

提交：git commit -a

对最近一次commit的进行修改：git commit -a –amend

commit之后，如果想撤销最近一次提交(即退回到上一次版本)并本地保留代码：git reset HEAD^
合并分支：(merge from) $ git checkout master
$ git merge mybranch (merge from mybranch)
删除分支： $ git branch -d mybranch
强制删除分支： $ git branch -D mybranch
列出所有分支： $ git branch
查看各个分支最后一次提交： $ git branch -v

查看哪些分支合并入当前分支： $ git branch –merged

查看哪些分支未合并入当前分支： $ git branch –no-merged

更新远程库到本地： $ git fetch origin
推送分支： $ git push origin mybranch
取远程分支合并到本地： $ git merge origin/mybranch
取远程分支并分化一个新分支： $ git checkout -b mybranch origin/mybranch
删除远程分支：　　　　　　　　　　　　　　　　　$ git push origin :mybranch

rebase: $ git checkout mybranch
$ git rebase master (rebase from master)

举例： $ git checkout server
$ git rebase –onto master server client
$ git checkout master
$ git merge client (fostforward)
$ git rebase master server (checkout sever)
$ git merge server
$ git branch -d client
$ git branch -d server


克隆该分支在本地，同样克隆后本地只有这一个分支
git clone -b <指定分支名> <远程仓库地址>

git checkout 的用法

用法一：切换分支

　　git checkout <branch>

　　eg: git checkout master （切换到master分支）

　　git checkout -b <branch>

　　eg: git checkout -b branch_1 (新建branch1分支 , 并切换到branch1分支)

用法二：撤销修改文件

　　对A文件修改了，但是没有提交, 撤回：

　　git checkout <A文件名>

　　对A文件修改了，并提交了，撤回：

　　首先，使用 git log 查看修改记录，并确定你想要恢复的版本号。

　　git checkout <版本号> <文件名>

用法三：拉取远程文件，覆盖你修改并提交的文件

　　git checkout origin <文件名>


Git - checkout远程分支
拉取远程分支，并创建本地分支

    正确checkout操作
git checkout -b dev（本地分支名） origin/dev（远程分支名）

fatal: Cannot update paths and switch to branch ‘mq_bug_20180524’ at the same time.
Did you intend to checkout ‘origin/mq_bug_20180524’ which can not be resolved as commit?
然后我们执行命令：
git branch -a
里边并不包含远程都’origin/mq_bug_20180524分支。
远程仓库明明有’origin/mq_bug_20180524分支，可是为什么告诉没有呢？
原来这条命令并没有每一次都从远程更新仓库信息，这样子做是为了效率，我们可以手动更新一下：
git fetch origin

然后我们在git branch -a
发现了我们的远程分支，然后我们在做新建一个分支：
git checkout -b mq_bug_20180524  origin/mq_bug_20180524



### VIM
set syntax=on
set nu
set autoindent
set smartindent
set cindent
set nofixeol




### Linux C

Over and over again: periodic tasks in Linux
Fri, 09/25/2009 - 17:03 — csimmonds
It is very common for real-time applications to have tasks that need to run periodically, for example to scan inputs or to generate regular outputs. A crude solution is to use a processing loop with a sleep at the end, but the periodicity will vary as the execution time varies. To create accurate periodic tasks you need to use timers. In this article I will show how timers work in Linux, especially with regard to multi-threaded applications.

Linux has several different timer interfaces, acquired over many years. Which to use depends on the versions of the kernel and C library you have. If you are using GNU libc 2.8 and kernel 2.6.25 or later, the timerfd interface is the best. If you are using GNU libc 2.3 and any version of the 2.6 kernel, the POSIX timers interface works well. If you are using uClibc you should use setitimer. I have examples of all three below.

In the examples I have separated out the timer code into two functions, make_periodic and wait_period:

struct periodic_info
{
	/* Opaque data */
};

int make_periodic (unsigned int period, struct periodic_info *info);
void wait_period (struct periodic_info *info);
You call make_periodic at the start of the thread giving the period in microseconds and then call wait_period when execution is complete. This is inspired by RTAI [1] which has functions rt_task_make_periodic and rt_task_wait_period to do the same thing. To show you what I mean, here is an example of a thread with a period of 10 ms:

void *thread_1 (void *arg)
{
	struct periodic_info info;

	make_periodic (10000, &info);
	while (1)
	{
		/* Do useful work */
		wait_period (&info);
	}
	return NULL;
}
Using timerfd
The timerfd interface is a Linux-specific set of functions that present POSIX timers as file descriptors (hence the fd) rather than signals thus avoiding all that tedious messing about with signal handlers. It was first implemented in GNU libc 2.8 and kernel 2.6.25: if you have them I highly recommend this approach.

You create a timer by calling timerfd_create() giving the POSIX clock id CLOCK_REALTIME or CLOCK_MONOTONIC. For periodic timers such as we are creating it does not matter which you choose. For absolute timers the expiry time is changed if the system clock is changed and the clock is CLOCK_REALTIME. In almost all cases, CLOCK_MONOTONIC is the one to use. timerfd_create returns a file descriptor for the timer.

To set the timer running, call timerfd_settime() giving flag = TFD_TIMER_ABSTIME for an absolute timer or 0 for relative, as we want here, and the period in seconds and nanoseconds. To wait for the timer to expire, read from its file descriptor. It always returns an unsigned long long (8 byte unsigned integer) representing the number of timer events since the last read, which should be one if all is going well. If it is more than one then some events have been missed. In my example below I keep a record in "wakeups_missed".

#include 

struct periodic_info
{
	int timer_fd;
	unsigned long long wakeups_missed;
};

static int make_periodic (unsigned int period, struct periodic_info *info)
{
	int ret;
	unsigned int ns;
	unsigned int sec;
	int fd;
	struct itimerspec itval;

	/* Create the timer */
	fd = timerfd_create (CLOCK_MONOTONIC, 0);
	info->wakeups_missed = 0;
	info->timer_fd = fd;
	if (fd == -1)
		return fd;
	
	/* Make the timer periodic */
	sec = period/1000000;
	ns = (period - (sec * 1000000)) * 1000;
	itval.it_interval.tv_sec = sec;
	itval.it_interval.tv_nsec = ns;
	itval.it_value.tv_sec = sec;
	itval.it_value.tv_nsec = ns;
	ret = timerfd_settime (fd, 0, &itval, NULL);
	return ret;
}

static void wait_period (struct periodic_info *info)
{
	unsigned long long missed;
	int ret;

	/* Wait for the next timer event. If we have missed any the
	   number is written to "missed" */
	ret = read (info->timer_fd, &missed, sizeof (missed));
	if (ret == -1)
	{
		perror ("read timer");
		return;
	}
	
	/* "missed" should always be >= 1, but just to be sure, check it is not 0 anyway */
	if (missed > 0)
		info->wakeups_missed += (missed - 1);
}
Using POSIX timers
If your glibc or kernel doesn't support timerfd, then you will have to use POSIX timers to generate signals and wait for the signal to arrive to indicate the start of the next period. This causes problems because signals are sent to the process not the thread. If you have several periodic threads, and therefore several timers, in a process each one must use a different signal to tell them apart. The obvious signals to use are the real time signals from SIGRTMIN (33) to SIGRTMAX (64), so you cannot have more than 32 timers per process. Note per process: it is perfectly acceptable to have 32 other timers in another process.

The way to wait for a signal to arrive is to block it and then call sigwait(). Here is another complication: although signals are sent to the parent process, each thread has its own signal mask. I will write another article on the reasons it is done this way, but in this case it has the implication that all the real time signals must be blocked before creating any threads so that they all inherit the same mask. Doing it any other way risks the race condition where the signal is delivered before all threads have blocked it, resulting in the process being killed.

You can detect missed timer events using the function timer_getoverrun (), which returns zero if none were missed. Here is the code:

struct periodic_info
{
	int sig;
	sigset_t alarm_sig;
	int wakeups_missed;
};

static int make_periodic (int unsigned period, struct periodic_info *info)
{
	static int next_sig;
	int ret;
	unsigned int ns;
	unsigned int sec;
	struct sigevent sigev;
	timer_t timer_id;
	struct itimerspec itval;

	/* Initialise next_sig first time through. We can't use static
	   initialisation because SIGRTMIN is a function call, not a constant */
	if (next_sig == 0)
		next_sig = SIGRTMIN;
	/* Check that we have not run out of signals */
	if (next_sig > SIGRTMAX)
		return -1;
	info->sig = next_sig;
	next_sig++;
	
	info->wakeups_missed = 0;
	
	/* Create the signal mask that will be used in wait_period */
	sigemptyset (&(info->alarm_sig));
	sigaddset (&(info->alarm_sig), info->sig);
	
	/* Create a timer that will generate the signal we have chosen */
	sigev.sigev_notify = SIGEV_SIGNAL;
	sigev.sigev_signo = info->sig;
	sigev.sigev_value.sival_ptr = (void *) &timer_id;
	ret = timer_create (CLOCK_MONOTONIC, &sigev, &timer_id);
	if (ret == -1)
		return ret;
	
	/* Make the timer periodic */
	sec = period/1000000;
	ns = (period - (sec * 1000000)) * 1000;
	itval.it_interval.tv_sec = sec;
	itval.it_interval.tv_nsec = ns;
	itval.it_value.tv_sec = sec;
	itval.it_value.tv_nsec = ns;
	ret = timer_settime (timer_id, 0, &itval, NULL);
	return ret;
}

static void wait_period (struct periodic_info *info)
{
	int sig;
	sigwait (&(info->alarm_sig), &sig);
        info->wakeups_missed += timer_getoverrun (info->timer_id);
}

int main(int argc, char *argv[])
{
	sigset_t alarm_sig;
	int i;

	/* Block all real time signals so they can be used for the timers.
	   Note: this has to be done in main() before any threads are created
	   so they all inherit the same mask. Doing it later is subject to
	   race conditions */
	sigemptyset (&alarm_sig);
	for (i = SIGRTMIN; i <= SIGRTMAX; i++)
		sigaddset (&alarm_sig, i);
	sigprocmask (SIG_BLOCK, &alarm_sig, NULL);
Using setitimer
This ONLY works if you are using uClibc. Actually the real determinant is that you are using the Linux Threads library rather than the Native POSIX Threads Library. With very few exceptions, uClibc uses Linux Threads, glibc uses NPTL.

Using setitimer is somewhat similar to POSIX clocks except that it is hard coded to deliver a SIGALRM at the end of each period. Using NPTL that means that you can only have one periodic task per process, but with Linux Threads each thread IS a process so that is fine: you can have as many periodic threads as you like.

Setitimer is part of the base POSIX specification and has been present in Linux since the year dot. The time out is passed in a struct itimerval which contains an initial time out, it_value, and a periodic time out in it_interval which is reloaded into it_value every time it expires. At each expiry it sends a SIGALRM. The times are given in microseconds which will be rounded up the the granularity of your timers if they are greater than 1 us. The best way to handle the signal is to block it and then wait for the next one with sigwait() as shown below. There is no easy way to detect missed timer events.

Here is the code:

struct periodic_info
{
	sigset_t alarm_sig;
};

static int make_periodic (unsigned int period, struct periodic_info *info)
{
	int ret;
	struct itimerval value;

	/* Block SIGALRM in this thread */
	sigemptyset (&(info->alarm_sig));
	sigaddset (&(info->alarm_sig), SIGALRM);
	pthread_sigmask (SIG_BLOCK, &(info->alarm_sig), NULL);
	
	/* Set the timer to go off after the first period and then
	   repetitively */
	value.it_value.tv_sec = period/1000000;
	value.it_value.tv_usec = period%1000000;
	value.it_interval.tv_sec = period/1000000;
	value.it_interval.tv_usec = period%1000000;
	ret = setitimer (ITIMER_REAL, &value, NULL);
	if (ret != 0)
		perror ("Failed to set timer");
	return ret;
}

static void wait_period (struct periodic_info *info)
{
	int sig;

	/* Wait for the next SIGALRM */
	sigwait (&(info->alarm_sig), &sig);
}
Conclusion
The accuracy of the timers will depend on the your kernel and scheduling policy and priority you use for the threads. By default all time-outs will be rounded up to the nearest 10 ms (actually 1/HZ, but in most cases HZ = 100). If your board support package supports High Resolution Timers (most do) enabling CONFIG_HIGH_RES_TIMERS will give you accuracy to a few microseconds. Periodic threads are almost by definition real-time, so you probably want to give them a real-time policy such as SCHED_FIFO (in a follow-up article I will look into the implications of real-time periodic threads). Finally, if you want to reduce jitter to sub millisecond, you should enable kernel pre-emption (CONFIG_PREEMPT) or for jitter in the 10's to 100's microsecond region you should apply the PREEMPT_RT patch [2].

The code samples are on GitHub, at https://github.com/csimmonds/periodic-threads.

These and other topics related to writing robust applications for embedded Linux are covered in my training class, System programming for embedded Linux,
and in my book Mastering Embedded Linux Programming

References
[1] RTAI: the Real Time Application Interface, https://www.rtai.org/

[2] The PREEMPT_RT real time patch series, http://www.kernel.org/pub/linux/kernel/projects/rt/

#include <stdio.h>
#include <stdlib.h>

#include <signal.h>
#include <sys/time.h>
#include <unistd.h>

struct periodic_info
{
	sigset_t alarm_sig;
};

static int make_periodic (unsigned int period, struct periodic_info *info)
{
	int ret;
	struct itimerval value;

	/* Block SIGALRM in this thread */
	sigemptyset (&(info->alarm_sig));
	sigaddset (&(info->alarm_sig), SIGALRM);
	pthread_sigmask (SIG_BLOCK, &(info->alarm_sig), NULL);
	
	/* Set the timer to go off after the first period and then
	   repetitively */
#if 0
	value.it_value.tv_sec = period/1000000;
	value.it_value.tv_usec = period%1000000;
	value.it_interval.tv_sec = period/1000000;
	value.it_interval.tv_usec = period%1000000;
#endif


	value.it_value.tv_sec = 1;
	value.it_value.tv_usec = 0;
	value.it_interval.tv_sec = 1;
	value.it_interval.tv_usec = 0;



	ret = setitimer (ITIMER_REAL, &value, NULL);
	if (ret != 0)
		perror ("Failed to set timer");
	return ret;
}

static void wait_period (struct periodic_info *info)
{
	int sig;

	/* Wait for the next SIGALRM */
	sigwait (&(info->alarm_sig), &sig);
}



int main(int argc,char*argv[])
{
	struct periodic_info info;

	make_periodic (10000, &info);
	while (1)
	{
		/* Do useful work */
		printf("hello world!\n");
		wait_period (&info);
	}


}
