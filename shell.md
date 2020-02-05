### bash
```
tr -s " " < logfile #compress space
```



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

