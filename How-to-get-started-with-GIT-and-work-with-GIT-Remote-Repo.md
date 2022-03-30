https://www3.ntu.edu.sg/home/ehchua/programming/howto/Git_HowTo.html




![image](https://user-images.githubusercontent.com/43105907/160801506-6ce35d0b-b37f-42dd-8a03-4db272d4aec0.png)

![image](https://user-images.githubusercontent.com/43105907/160801569-d2c7ea95-9b12-4a36-850c-83f2b21b6612.png)

![image](https://user-images.githubusercontent.com/43105907/160801641-d52a128d-c26d-4c15-9354-1819300e47a1.png)

![image](https://user-images.githubusercontent.com/43105907/160801700-ba382c51-5203-4527-a642-8e0672745721.png)

![image](https://user-images.githubusercontent.com/43105907/160801792-99bad17c-f04f-401d-a646-262aba64e36f.png)

![image](https://user-images.githubusercontent.com/43105907/160801868-61756b04-06d9-49c2-a127-caa0c40bfab9.png)

![image](https://user-images.githubusercontent.com/43105907/160801985-17a10431-597b-4492-9475-6fa987f139ec.png)

![image](https://user-images.githubusercontent.com/43105907/160802063-24f60208-7e2a-4196-8755-ea2dfb7dfce0.png)

![image](https://user-images.githubusercontent.com/43105907/160802155-7213cab3-6e45-42f9-83c9-4a169292cf3d.png)

![image](https://user-images.githubusercontent.com/43105907/160802263-b5afcbe6-69fa-4233-b977-be2b5b95666d.png)

![image](https://user-images.githubusercontent.com/43105907/160802322-5ecab699-2cc4-4052-acaa-b445e8397764.png)

![image](https://user-images.githubusercontent.com/43105907/160802444-906b6a1b-8e9f-41a8-9de5-d647bb6fb258.png)

![image](https://user-images.githubusercontent.com/43105907/160802524-20c0a750-b775-4ce9-8727-dc854fda4c61.png)

![image](https://user-images.githubusercontent.com/43105907/160802624-1900b343-e855-467c-87ed-a0b38efa2674.png)

![image](https://user-images.githubusercontent.com/43105907/160802784-2ee485db-9e41-45c1-a3ed-76619b61b886.png)

![image](https://user-images.githubusercontent.com/43105907/160802866-3ae796a5-f883-4056-ae14-3920e6cb98a7.png)

![image](https://user-images.githubusercontent.com/43105907/160802923-d840a9ca-4121-4434-ac84-88e185c2d837.png)

![image](https://user-images.githubusercontent.com/43105907/160803046-ceaea32e-32dd-4865-8df7-3b95e5d209db.png)

![image](https://user-images.githubusercontent.com/43105907/160803178-c40d2634-67be-4785-879b-e38e1dfa6bd0.png)

The "git clone" automatically creates a remote name called "origin" mapped to the cloned remote-URL. You can check via "git remote -v":

// List all the remote names
$ git remote -v
origin  https://github.com/your-username/test.git (fetch)
origin  https://github.com/your-username/test.git (push)
3.4  Summary of Basic "Edit/Stage/Commit/Push" Cycle
// Edit (Create, Modified, Rename, Delete) files,
//  which produces "unstaged" file changes.
 
// Stage file changes, which produces "Staged" file changes
$ git add <file>                          // for new and modified files
$ git rm <file>                           // for deleted files
$ git mv <old-file-name> <new-file-name>  // for renamed file

// Commit (ALL staged file changes)
$ git commit -m "message"

// Push
$ git push <remote-name> <local-branch-name>
OR,

// Stage ALL files with changes
$ git add -A   // OR, 'git add --all'

$ git commit -m "message"
$ git push
OR,

// Add All and Commit in one command
$ git commit -a -m "message"

$ git push
3.5  More on Staged and Unstaged Changes
If you modify a file, stage the changes and modify the file again, there will be staged changes and unstaged changes for that file.

For example, let's continue the "hello-git" project. Add one more line to "README.md" and stage the changes:

// README.md
This is the README file for the Hello-world project.
Make some changes and staged.
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
        modified:   README.md
 
$ git add README.md
 
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
        modified:   README.md
Before the changes are committed, suppose we modify the file again:

// README.md
This is the README file for the Hello-world project.
Make some changes and staged.
Make more changes before the previous changes are committed.
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

Changes to be committed:
        modified:   README.md

Changes not staged for commit:
        modified:   README.md

// Now, "README.md" has both unstaged and staged changes.

// Show the staged changes
$ git diff --staged
diff --git a/README.md b/README.md
index 9565113..b2e9afb 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,3 @@
 // README.md
 This is the README file for the Hello-world project.
+Make some changes and staged.
 
// Show the unstaged changes
$ git diff
diff --git a/README.md b/README.md
index b2e9afb..ca6622a 100644
--- a/README.md
+++ b/README.md
@@ -1,3 +1,4 @@
 // README.md
 This is the README file for the Hello-world project.
 Make some changes and staged.
+Make more changes before the previous changes are committed.
 
// Stage the changes
$ git add README.md
 
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
 
Changes to be committed:
        modified:   README.md

// Show staged changes
$ git diff --staged
diff --git a/README.md b/README.md
index 9565113..ca6622a 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,4 @@
 // README.md
 This is the README file for the Hello-world project.
+Make some changes and staged.
+Make more changes before the previous changes are committed.
 
// Commit the staged changes
$ git commit -m "Unstaged vs. Staged Changes"
[master a44199b] Unstaged vs. Staged Changes
 1 file changed, 2 insertions(+), 0 deletion(-)
![image](https://user-images.githubusercontent.com/43105907/160803415-a60d7d07-ea93-493c-b6b1-fe3cd0d49f5c.png)

3.6  Git GUI Tools
Git-GUI (Windows)
For convenience, Git provides a GUI tool, called git-gui, which can be used to perform all tasks and view the commit log graphically.

Install "Git-Gui".

To run the git-gui, you can right-click on the project folder and choose "Git Gui"; or launch the Git-bash shell and run "git gui" command.

To view the log, choose "Repository" ⇒ "Visualize master's history", which launches the "gitk". You can view the details of each commit.

You can also view each of the file via "Repository" ⇒ "Browse master's Files" ⇒ Select a file.

Git-gui is bundled with Git. To launch git-gui, right click on the working directory and choose "git gui", or run "git gui" command on the Git-Bash shell.

[TODO]

EGit Plugin for Eclipse
[TODO]

4.  Tagging
Tag (or label) can be used to tag a specific commit as being important, for example, to mark a particular release. The release is often marked in this format: version-number.release-no.modificaton-no (e.g., v1.1.5) or or version-number.release-no.upgrade-no_modificaton-no (e.g., v1.7.0_26).

I recommend that you commit your code and push it to the remote repo as often as needed (e.g., daily), to BACKUP your code. When you code reaches a stable point (in turn of functionality), create a tag to mark the commit, which can then be used for CHECKOUT, if you need to show your code to others.

Listing Tags (git tag)
To list the existing tags, use "git tag" command.

Types of Tags - Lightweight Tags and Annotated Tags
There are two kinds of tags: lightweight tag and annotated tag. Lightweight tag is simply a pointer to a commit. Annotated tag contains annotations (meta-data) and can be digitally signed and verified.

Creating an Annotated Tag (git tag -a <tag-name> -m <message>)
To create an annotated tag at the latest commit, use "git tag -a <tag-name> -m <message>", where -a option specifies annotation tag having meta-data. For example,

$ git tag -a v1.0.0 -m "First production system"
 
// List all tags
$ git tag
v1.0.0
 
// Show tag details
$ git show v1.0.0
   // Show the commit point and working tree
To create a tag for an earlier commit, you need to find out the commit's name (first seven character hash code) (via "git log"), and issue "git tag -a <tag-name> -m <message> <commit-name>". For example,

$ git log
......
commit 7e7cb40a9340691e2b16a041f7185cee5f7ba92e
......
    Commit 3
 
$ git tag -a "v0.9.0" -m "Last pre-production release" 7e7cb40
 
// List all tags
$ git tag
v0.9.0
v1.0.0
 
// Show details of a tag
$ git show v0.9.0
......
[TODO] Diagram

Creating Lightweight Tags (git tag <tag-name>)
To create a lightweight tag (without meta-data), use "git tag <tag-name>" without the -a option. The lightweight tag stores only the commit hash code.

Signed Tags
You can signed your tags with your private key, with -s option instead of -a.

To verify a signed tag, use -v option and provide the signer's public key.

[TODO] Example

Pushing to Remote Repo
By default, Git does not push tags (and branches) to remote repo. You need to push them explicitly, via "git push origin <tag-name>" for a particular tag or "git push origin --tags" for all the tags.

5.  Branching/Merging
5.1  Git's Data Structures
Git has two primary data structures:

an immutable, append-only object database (or local repo) that stores all the commits and file contents;
a mutable staging area (or index, or cache) that caches the staged information.
The staging area serves as the connection between object database and working tree (as shown in the storage model diagram). It serves to avoid volatility, and allows you to stage ALL the file changes before issuing a commit, instead of committing individual file change. Changes to files that have been explicitly added to the index (staging area) via "git add <file>" are called staged changes. Changes that have not been added are called unstaged changes. Staged and unstaged changes can co-exist. Performing a commit copies the statged changes into object database (local repo) and clears the index. The unstaged changes remain in working tree.

![image](https://user-images.githubusercontent.com/43105907/160803555-c9ef9480-a461-48a9-911d-56d044d7129c.png)


The object database contains these objects:

Each version of a file is represented by a blob (binary large object - a file that can contain any data: binaries or characters). A blob holds the file data only, without any metadata - not even the filename.
A snapshot of the working tree is represented by a tree object, which links the blobs and sub-trees for sub-directories.
A commit object points to a tree object, i.e., the snapshot of the working tree at the point the commit was created. It holds metadata such as timestamp, log message, author's and committer's username and email. It also references its parent commit(s), except the root commit which has no parent. A normal commit has one parent; a merge commit could have multiple parents. A commit, where new branch is created, has more than one children. By referencing through the chain of parent commit(s), you can discover the history of the project.
Each object is identified (or named) by a 160-bit (or 40 hex-digit) SHA-1 hash value of its contents (i.e., a content-addressable name). Any tiny change to the contents produces a different hash value, resulted in a different object. Typically, we use the first 7 hex-digit prefix to refer to an object, as long as there is no ambiguity.

There are two ways to refer to a particular commit: via a branch or a tag.

A branch is a mobile reference of commit. It moves forward whenever commit is made on that branch.
A tag (like a label) marks a particular commit. Tag is often used for marking the releases.
5.2  Branching
Branching allows you and your team members to work on different aspects of the software concurrently (on so-called feature branches), and merge into the master branch as and when they completes. Branching is the most important feature in a concurrent version control system.

A branch in Git is a lightweight movable pointer to one of the commits. For the initial commit, Git assigns the default branch name called master and sets the master branch pointer at the initial commit. As you make further commits on the master branch, the master branch pointer move forward accordingly. Git also uses a special pointer called HEAD to keep track of the branch that you are currently working on. The HEAD always refers to the latest commit on the current branch. Whenever you switch branch, the HEAD also switches to the latest commit on the branch switched.

Example
For example, let's create a Git-managed project called git_branch_test with only the a single-line README.md file:

This is the README. My email is xxx@somewhere.com
$ git init
$ git add README.md
$ git commit -m "Commit 1"

// Append a line in README.md: This line is added after Commit 1
$ git status
$ git add README.md
$ git commit -m "Commit 2"

// Append a line in README.md: This line is added after Commit 2
$ git status
$ git add README.md
$ git commit -m "Commit 3"
 
// Show all the commits (oneline each)
$ git log --oneline
44fdf4c Commit 3
51f6827 Commit 2
fbed70e Commit 1


![image](https://user-images.githubusercontent.com/43105907/160803670-67a4f10b-fcfb-42a1-96ee-c69d31f767d3.png)

![image](https://user-images.githubusercontent.com/43105907/160803760-18c67de6-5fa6-44c3-b9ac-a08e050c67e9.png)

![image](https://user-images.githubusercontent.com/43105907/160803814-7e16d52b-26bd-4008-908b-f1947454310f.png)

![image](https://user-images.githubusercontent.com/43105907/160803886-99c124ac-1ee7-4d5c-a24d-7e9a1805f5d3.png)

![image](https://user-images.githubusercontent.com/43105907/160803987-ff36c422-0b72-456b-a5e6-d169d28e342f.png)

![image](https://user-images.githubusercontent.com/43105907/160804079-877fda6e-42b0-4660-824f-213bb2ed9946.png)

![image](https://user-images.githubusercontent.com/43105907/160804161-d8cc4e4a-1854-4d64-8bb6-480a8e0bfffd.png)

![image](https://user-images.githubusercontent.com/43105907/160804242-12e593c7-287f-4753-8c9f-dfc9a70ee4db.png)

![image](https://user-images.githubusercontent.com/43105907/160804309-b9628f62-21fd-4685-9b79-889c63e82c59.png)

![image](https://user-images.githubusercontent.com/43105907/160804377-8d745d15-1ec8-49fe-9f6f-6672edce9a55.png)

![image](https://user-images.githubusercontent.com/43105907/160804446-4725cac4-2f85-4820-8fa0-658102d05b99.png)

![image](https://user-images.githubusercontent.com/43105907/160804503-e873ca4b-64c0-44b4-b365-75530e49cf08.png)

![image](https://user-images.githubusercontent.com/43105907/160804597-2d3fc3c2-9a51-4675-bc19-676eb47aa991.png)

![image](https://user-images.githubusercontent.com/43105907/160804659-50e531cd-2f23-459d-98c8-94f936cc78ce.png)

![image](https://user-images.githubusercontent.com/43105907/160804745-d3dde9b8-9402-4038-9ba0-9dc2703782ba.png)

![image](https://user-images.githubusercontent.com/43105907/160804819-f38f8997-b731-45c5-90b2-8421eb28b1eb.png)

![image](https://user-images.githubusercontent.com/43105907/160804877-f1bf8fde-618e-4066-85bb-344e8e6bca0e.png)

![image](https://user-images.githubusercontent.com/43105907/160804949-6d65f87c-8287-4953-86f8-b2fdabbd189b.png)

![image](https://user-images.githubusercontent.com/43105907/160805039-1069b5a6-83f7-481a-a481-eb2bfdf573dd.png)

![image](https://user-images.githubusercontent.com/43105907/160805127-839d2808-f8db-4bb9-9d0d-eb7008da2b93.png)

![image](https://user-images.githubusercontent.com/43105907/160805191-d89dd604-fedb-41b2-98cf-2564db411ae4.png)

![image](https://user-images.githubusercontent.com/43105907/160805272-50822371-d06b-4510-9fe9-87860c1c4807.png)

![image](https://user-images.githubusercontent.com/43105907/160805332-d696e311-0db7-429c-b0d4-d318b58602ec.png)
![image](https://user-images.githubusercontent.com/43105907/160806209-1684f882-f9b4-4bf8-9048-a5b66df65a22.png)

![image](https://user-images.githubusercontent.com/43105907/160806282-396fae91-409e-42e6-8f3c-f0fc1dce9ac8.png)

![image](https://user-images.githubusercontent.com/43105907/160806344-2d3a0d11-cbec-4dd2-82cd-16ceda6f531b.png)

![image](https://user-images.githubusercontent.com/43105907/160806410-fb1c701c-a410-4aff-836f-e1d43a2def27.png)

![image](https://user-images.githubusercontent.com/43105907/160806479-24401d99-d58b-456d-a742-2a9d7d21cda2.png)

![image](https://user-images.githubusercontent.com/43105907/160806560-87710aae-8dab-46c1-9288-760a5ee62df7.png)

![image](https://user-images.githubusercontent.com/43105907/160806642-f38fb478-b4b5-4c73-8750-86291c99d96c.png)

![image](https://user-images.githubusercontent.com/43105907/160807054-0c1a6d13-6fe8-4a7b-b4da-d337127d055d.png)

REFERENCES & RESOURCES

GIT mother site @ http://git-scm.com and GIT Documentation @ http://git-scm.com/doc.
Git User's Manual @ http://www.kernel.org/pub/software/scm/git/docs/user-manual.html.
Git Hosts: GitHub @ https://github.com, Bitbucket @ https://bitbucket.org.
Git Tutorials @ https://www.atlassian.com/git/tutorials.
Bitbucket Documentation Home @ https://confluence.atlassian.com/display/BITBUCKET/Bitbucket+Documentation+Home.
Bitbucket 101 @ https://confluence.atlassian.com/display/BITBUCKET/Bitbucket+101.
Jon Loeliger and Matthew McCullough, "Version Control with Git", 2nd Eds, O'reilly, 2012.
Scott Chacon, "Pro Git", Apress, 2009.

