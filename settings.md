How to install Python modules in Cygwin?

While installing cygwin, make sure you install the python/python-setuptools from the list. This will install "easy_install" package. Once you have easy_install, you can use it to install pip. Type the following command:
$ easy_install-a.b pip
You must replace a.b with your python version which can be 2.7 or 3.4 or whatever else. Now you can use pip to install the module you want. For example, To install the latest version of "SomeProject":
$ pip install 'SomeProject'
To install a specific version:
$ pip install 'SomeProject==1.4'
To install greater than or equal to one version and less than another:
$ pip install 'SomeProject>=1,<2'




Shared memory support

Shared memory is needed by the MIT-SHM and XFree86-BigFont extensions, which may provide better performance for local applications which use large images or fonts and are written to use those extensions.

In Cygwin, XSI shared memory is provided by the cygserver Windows service. To install cygserver run the cygserver-config script to install the service, and then reboot or use cygrunsrv -S cygserver to start the service.
















InstallingMeld
After installing it http://sourceforge.net/projects/meld-installer/
I had to tell git where it was:
git config --global merge.tool meld
git config --global diff.tool meld
git config --global mergetool.meld.path “C:\Program Files (x86)\Meld\meld\meld.exe”
And that seems to work. Both merging and diffing with “git difftool” or “git mergetool”

From <https://gist.github.com/kjlubick/5a49a3ae5f39ae359997> 


修改git config配置文件

From <https://blog.csdn.net/themagickeyjianan/article/details/79683980> 

1.增
1.git config --global --add configName configValue

解释:给指定的级别的指定config增加一个值

示例:



2.删
git config  --global --unset configName   (只针对存在唯一值的情况)

为了测试先增加一个



删除这个唯一值,查看效果



 

3.改
git config --global configName configValue

 

4.查
git config --global configName

查询指定级别下: 实际生效的配置值

示例:



 

 

常用的总结如下:
例子：一个变量别人名字是liwenlong,我想改为自己的名字:

//查
git config --global --list
 
git config --global user.name
 
//增
git config  --global --add user.name jianan
 
//删
git config  --global --unset user.name
 
//改
git config --global user.name jianan
 




===============================================================================

Using Meld from Cygwin
18 December, 2018
To use Meld from Cygwin:

Download and install Meld for Windows. If you get “missing MSVCP100.dll”, install Microsoft Visual C++ 2010 redistributable package

Add to Cygwin ~/.bash_profile

alias meld="/cygdrive/c/Program\ Files\ \(x86\)/Meld/Meld.exe"
Open a new Cygwin terminal to use Meld from Cygwin.

Usage
Many use Meld for git mergetool. For Cygwin:

git config --global diff.tool meld
git config --global merge.tool meld

git config --global mergetool.meld.path "/cygdrive/c/Program Files (x86)/Meld/Meld.exe"




git bash .gitconfig
[diff]
	tool = Meld
[merge]
	tool = Meld
[difftool "meld"]
	cmd = Meld "$LOCAL" "$REMOTE"
[mergetool "Meld"]
	path = C:\\Program Files (x86)\\Meld\\Meld.exe









The XSI IPC functions semctl, semget, semop, shmat, shmctl, shmdt, shmget, msgctl, msgget, msgrcv and msgsnd are only available when cygserver is running.(run cygwin as admin)

so run the cygserver. It belongs to the Cygwin package

$ cygcheck -l cygwin | grep server
/etc/defaults/etc/cygserver.conf
/usr/bin/cygserver-config
/usr/sbin/cygserver.exe
/usr/share/doc/Cygwin/cygserver.README
Use cygserver-config to install the service.
After you can verify and start the service with:

$ cygrunsrv -Q cygserver
Service             : cygserver
Display name        : CYGWIN cygserver
Current State       : Stopped
Command             : /usr/sbin/cygserver

$ cygrunsrv -S cygserver

$ cygrunsrv -Q cygserver
Service             : cygserver
Display name        : CYGWIN cygserver
Current State       : Running
Controls Accepted   : Stop
Command             : /usr/sbin/cygserver



Shutdown a running daemon and exit. Other methods are sending a SIGHUP to the Cygserver PID or, if running as service, calling `net stop cygserver' or `cygrunsrv -E cygserver'.


