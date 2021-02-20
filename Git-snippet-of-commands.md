Show the existing remotes
To see the existing definitions of the remote repositories, use the following command.
# show the details of the remote repo called origin
git remote show origin
To see the details of the remotes, e.g., the URL use the following command.
# show the existing defined remotes
git remote
# show details about the remotes
git remote -v

# configure the user which will be used by Git
# this should be not an acronym but your full name git config --global user.name "Firstname Lastname" 
# configure the email address git config --global user.email "your.email@example.org"


Use the git diff command
git diff 
git diff --cached 
git diff COMMMIT_REF1 COMMMIT_REF2 
git diff -- [file_reference] 
shows the changes introduced in the working tree compared with the staging area
shows the differences between the staging area and the last commit
shows the differences introduced between two commits references
shows the differences introduced in the working tree compared with the staging area for [file_reference]


To see the changes introduced by a commit use the following command.
git show <commit_id>


Always rebase during pull
By default, Git runs the git fetch followed by the git merge command if you use the git pull command. You can configure git to use git rebase instead of git merge for the pull command via the following setting.
# use rebase during pull instead of merge
git config --global pull.rebase true


Allow rebasing with uncommited changes
If you want Git to automatically save your uncommited changes before a rebase you can activate autoStash. After the rebase is done your changes will get reapplied. For an explanation of git stash please see Stashing changes in Git.
git config --global rebase.autoStash true


 Color Highlighting
The following commands enables color highlighting for Git in the console.
git config --global color.ui auto


Setting the default editor
By default Git uses the system default editor which is taken from the VISUAL or EDITOR environment variables if set. You can configure a different one via the following setting.
# setup vim as default editor for Git (Linux)
git config --global core.editor vim


To see the differences introduced between two commits you use the git diff command specifying the commits. For example, the following command shows the differences introduced in the last commit.
# directly between two commits
git diff HEAD~1 HEAD
# using commit ranges
git diff  HEAD~1..HEAD


See the files changed by a commit
To see the files which have been changed in a commit use the git diff-tree command. The name-only tells the command to show only the names of the files.
git diff-tree --name-only -r <commit_id>


Setting the default merge tool
File conflicts might occur in Git during an operation which combines different versions of the same files. In this case the user can directly edit the file to resolve the conflict.
Git allows also to configure a merge tool for solving these conflicts. You have to use third party visual merge tools like tortoisemerge, p4merge, kdiff3 etc. A Google search for these tools help you to install them on your platform. Keep in mind that such tools are not required, you can always edit the files directly in a text editor.
Once you have installed them you can set your selected tool as default merge tool with the following command.
# setup kdiff3 as default merge tool (Linux)
git config --global merge.tool kdiff3
# to install it under Ubuntu use
sudo apt-get install kdiff3


Query Git settings
To query your Git settings, execute the following command:
git config --list
If you want to query the global settings you can use the following command.
git config --global --list


Stop tracking files based on the .gitignore file
Files that are tracked by Git are not automatically removed if you add them to a .gitignore file. Git never ignores files which are already tracked, so changes in the .gitignore file only affect new files. If you want to ignore files which are already tracked you need to explicitly remove them.
The following command demonstrates how to remove the .metadata directory and the doNotTrackFile.txt file from being tracked. This is example code, as you did not commit the corresponding files in your example, the command will not work in your Git repository.

# remove directory .metadata from git repo
git rm -r --cached .metadata
# remove file test.txt from repo
git rm --cached doNotTrackFile.txt



Global (cross-repository) .gitignore settings
You can also setup a global .gitignore file valid for all Git repositories via the core.excludesfile setting. The setup of this setting is demonstrated in the following code snippet.

# Create a ~/.gitignore in your user directory
cd ~/
touch .gitignore
# Exclude bin and .metadata directories
echo "bin" >> .gitignore
echo ".metadata" >> .gitignore
echo "*~" >> .gitignore
echo "target/" >> .gitignore
# for Mac
echo ".DS_Store" >> .gitignore
echo "._*" >> .gitignore
# Configure Git to use this file
# as global .gitignore
git config --global core.excludesfile ~/.gitignore
The global .gitignore file is only locally available.



Deleting remote branches in Git
To delete a remote branch, we do not use the "git branch" command - but instead "git push" with the "--delete" flag:
$ git push origin --delete feature/login
