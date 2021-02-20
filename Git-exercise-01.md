Setting up Git via the command line

After the installation of the Git tooling for the command line you need to configure Git.
The minimum required information to use Git is the user name and the email which Git should use.
You also configure Git to use rebase during a pull operation which is also a common setting for Git.
Configure your user and email for Git via the following command.
# configure the user which will be used by Git
# this should be not an acronym but your full name
git config --global user.name "Firstname Lastname"
# configure the email address
git config --global user.email "your.email@example.org"
# configure new branches to use fetch and rebase during the pull operation
git config --global branch.autosetuprebase always
# always use fetch and rebase during pull
git config --global pull.rebase true






 Viewing the changes of a commit
Use the git show command to see the changes of a commit. If you specify a commit reference as third parameter, this is used to determine the changes, otherwise the HEAD reference is used




Revert changes in files in the working tree
Use the git checkout command to reset a tracked file (a file that was once staged or committed) to its latest staged or commit state. The command removes the changes of the file in the working tree. This command cannot be applied to files which are not yet staged or committed.


Adding remote repositories
If you clone a repository, Git implicitly creates a remote named origin by default. The origin remote links back to the cloned repository.
You can push changes to this repository via git push as Git uses origin as default. Of course, pushing to a remote repository requires write access to this repository.
You can add more remotes via the git remote add [name] [URL_to_Git_repo] command. For example, if you cloned the repository from above via the Git protocol, you could add a new remote with the name github_http for the http protocol via the following command.

# add the HTTPS protocol
git remote add github_http https://vogella@github.com/vogella/gitbook.git




Rename remote repositories
To rename an existing remote repository use the git remote rename command. This is demonstrated by the following listing.
# rename the existing remote repository from
# github_http to github_testing
git remote rename github_http github_testing
If you create a Git repository from scratch with the git init command, the origin remote is not created automatically



Using a proxy
Git also provides support for HTTP access via a proxy server. The following Git command could, for example, clone a repository via HTTP and a proxy. You can either set the proxy variable in general for all applications or set it only for Git.
The following listing configures the proxy via environment variables.
# Linux and Mac
export http_proxy=http://proxy:8080
export https_proxy=https://proxy:8443
# Windows
set http_proxy http://proxy:8080
set https_proxy http://proxy:8080
git clone http://git.eclipse.org/gitroot/platform/eclipse.platform.ui.git
The following listing configures the proxy via Git config settings.

# set proxy for git globally
git config --global http.proxy http://proxy:8080
# to check the proxy settings
git config --get http.proxy
# just in case you need to you can also revoke the proxy settings
git config --global --unset http.proxy


Git is able to store different proxy configurations for different domains, see core.gitProxy in Git config manpage.


Adding a remote repository
You add as many remotes to your repository as desired. For this you use the git remote add command.
You created a new Git repository from scratch earlier. Use the following command to add a remote to your new bare repository using the origin name.
# add ../remote-repository.git with the name origin
git remote add origin ../remote-repository.git


Synchronizing with remote repositories
You can synchronize your local Git repository with remote repositories. These commands are covered in detail in later sections but the following command demonstrates how you can send changes to your remote repository.
# do some changes
echo "I added a remote repo" > test02
# commit
git commit -a -m "This is a test for the new remote origin"
# to push use the command:
# git push [target]
# default for [target] is origin
git push origin


 Show the existing remotes
To see the existing definitions of the remote repositories, use the following command.
# show the details of the remote repo called origin
git remote show origin
To see the details of the remotes, e.g., the URL use the following command.
# show the existing defined remotes
git remote
# show details about the remotes
git remote -v


Push changes to another repository
The git push command allows you to send data to other repositories. By default it sends data from your current branch to the same branch of the remote repository.
By default you can only push to bare repositories (repositories without working tree). You can aslo only push a change to a remote repository which results in a fast-forward merge.


Pull changes from a remote repository
The git pull command allows you to get the latest changes from another repository for the current branch.
The git pull command is actually a shortcut for git fetch followed by the git merge or the git rebase command depending on your configuration. You configured your Git repository so that git pull is a fetch followed by a rebase.



From <https://www.vogella.com/tutorials/Git/article.html> 
