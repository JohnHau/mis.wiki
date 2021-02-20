How To Compare Two Git Branches


When working with Git, it is quite common to use different branches in order to have work clearly separated from the main codebase.
However, when working on those branches, you might want to merge branches in order to have the resulting work in your main branch.
Before merging, you already know that you have to compare the differences between the two branches.
Comparing two branches is very beneficial : it can be used as a quick way to see if you will have merging conflicts.
It can also be commonly used in order to see the work that has been done : by comparing a feature branch with an integration branch for example.



Compare two branches using git diff
In order to compare two branches easily, you have to use the “git diff” command and provide the branch names separated by dots.
$ git diff branch1..branch2
Using this command, Git will compare the tip of both branches (also called the HEAD) and display a “diff” recap that you can use to see modifications.





In short, it will show you all the commits that “branch2” has that are not in “branch1”.
Let’s say for example that you are looking to see the differences between a feature branch (being one commit ahead of master) and the master branch.
In order to see what has been modified between master and feature, you would run the following command.
$ git diff master..feature
diff --git a/file-feature b/file-feature
new file mode 100644
index 0000000..add9a1c
--- /dev/null
+++ b/file-feature
@@ -0,0 +1 @@
+this is a feature file
As you can see, one file has been added to the branch.
Git is using a color code in order to display differences done between two branches : lines in green are lines added to the files and lines in red are the ones that are deleted from the files.


Comparing two branches using triple dot syntax
In order to compare two branches, you can also use the “git diff” command and provide the branch names separated by three dots.
$ git diff branch1...branch2
So what’s the difference with the previous command?
Using “git diff” with three dots compares the top of the right branch (the HEAD) with the common ancestor of the two branches.
As always, a diagram speaks a hundred words, so here is the description of the diff command with three dots.


So which method should you use in order to compare two branches?
Most of the time, you want to stick with the first method, meaning using only two dots in order to compare two branches.
Why?
When you are developing a new feature, you are most of the time doing it on your own branch. However, developing on your own branch does not prevent the branch you checked out from to have other commits.
This is particularly true whenever you are checking out a new branch from the master branch : other commits might be integrated to master while you are working on your feature.
As a consequence, in order to compare two branches, you almost always want to stick with the first method we described.
$ git diff branch1..branch2



Compare commits between two branches
In some cases, you may be interested in knowing the commit differences between two branches.
In order to see the commit differences between two branches, use the “git log” command and specify the branches that you want to compare.
$ git log branch1..branch2
Note that this command won’t show you the actual file differences between the two branches but only the commits.
Back to the example we provided before, comparing the commit differences between the master and the feature branch would be written
$ git log master..feature
commit 802a2abed7f88d67e0ab9a0e780b858651c5813b (HEAD -> feature, origin/feature)
Author: SCHKN <test@gmail.com>
Date:   Wed Dec 4 13:10:01 2019 -0500
feature commit
If you are not interested in all the information provided by this command, there is a way to get shorter commit lines.
In order to compare two branches using commit abbreviations, use the “git log” command with the following options.
$ git log --oneline --graph --decorate --abbrev-commit branch1..branch2
Using the example we provided before, this command would give us the following output
$ git log --oneline --graph --decorate --abbrev-commit master..feature
* 802a2ab (HEAD -> feature, origin/feature) feature commit



Compare specific file between two branches
In some cases, you may want to see all changes done to a specific file on the current branch you are working on.
In order to see the differences done to a file between two branches, use the “git diff” command, specify the two branches and the filename.
$ git diff master..feature -- <file>
Let’s say for example that the file that you modified between those two branches is called “README”.
In order to see the differences done to this file, you would run the following command
$ git diff master..feature -- README
diff --git a/README b/README
new file mode 100644
index 0000000..add9a1c
--- /dev/null
+++ b/README
@@ -0,0 +1 @@
+this is the README file
Note that you can use the triple dot syntax we saw earlier in order to compare those files.
$ git diff master...feature -- <file>

From <https://devconnected.com/how-to-compare-two-git-branches/> 


