git merge
• --no-ff: a merge commit will be created in all cases, even if the merge could be resolved as a fast-forward.
• --ff-only: the merge will be resolved only if it is possible to fast-forward.
• --squash: a single commit with all pulled changes will be created on top of the current branch.
• -m: you will be able to edit the message for the merge commit.
• --no-commit: a merge will be performed, but a merge commit will not be created so that you can inspect the result of the merge before committing.

From <https://www.jetbrains.com/help/go/apply-changes-from-one-branch-to-another.html#merge> 



我们通过一个命令来查看到底是哪些文件发生了合并冲突，这个命令是：
git ls-files -s，
该命令输出的第二列的值如果为0表示对应的文件没有冲突，合并成功，如果不为0，则表示产生了合并的冲突，其中具体的值对应的意义是：1表示两个用户之前一个共同版本的对应文件内容；2表示当前用户对应的文件版本；3表示合并后的文件对应的远程版本



通过命令：git show :n:filename查看对应文件的对应版本的内容

From <https://blog.csdn.net/qq_27905183/article/details/78575247> 





关于三路合并算法：
三路合并算法是用于解决冲突的一种方式，当产生冲突时，三路合并算法会获取三个节点：本地冲突的B节点，对方分支的C节点，B，C节点的共同最近祖先节点A。三路合并算法会根据这三个节点进行合并。具体过程是，B，C节点和A节点进行比较，如果B，C节点的某个文件和A节点中的相同，那么不产生冲突；如果B或C只有一个和A节点相比发生变化，那么该文件将会采用该变化了的版本；如果B和C和A相比都发生了变化，且变化不相同，那么则需要手动去合并;如果B，C都发生了变化，且变化相同，那么并不产生冲突，会自动采用该变化的版本。最终合并后会产生D节点，D节点有两个父节点，分别为B和C。

对于冲突路径，index文件记录了三个版本：版本1记录了二者共同的祖先节点，版本2记录了当前分支的顶部，即HEAD，版本3记录了MERGE_HEAD。



git-merge命令中使用的参数


--commit和--no-commit
--commit参数使得合并后产生一个合并结果的commit节点。该参数可以覆盖--no-commit。
--no-commit参数使得合并后，为了防止合并失败并不自动提交，能够给使用者一个机会在提交前审视和修改合并结果。







--edit和-e以及--no-edit 

--edit和-e用于在成功合并、提交前调用编辑器来进一步编辑自动生成的合并信息。因此使用者能够进一步解释和判断合并的结果。
--no-edit参数能够用于接受自动合并的信息（通常情况下并不鼓励这样做）。
	如果你在合并时已经给定了-m参数（下文介绍），使用 --edit（或-e）依然是有用的，这将在编辑器中进一步编辑-m所含的内容。






--ff命令
--ff是指fast-forward命令。当使用fast-forward模式进行合并时，将不会创造一个新的commit节点。默认情况下，git-merge采用fast-forward模式。




--no-ff命令
即使可以使用fast-forward模式，也要创建一个新的合并节点。这是当git merge在合并一个tag时的默认行为。






--ff-only命令
除非当前HEAD节点已经up-to-date（更新指向到最新节点）或者能够使用fast-forward模式进行合并，否则的话将拒绝合并，并返回一个失败状态。


--log[=<n>]和 --no-log
--log[=<n>]将在合并提交时，除了含有分支名以外，还将含有最多n个被合并commit节点的日志信息。
--no-log并不会列出该信息。







--stat, -n, --no-stat命令
--stat参数将会在合并结果的末端显示文件差异的状态。文件差异的状态也可以在git配置文件中的merge.stat配置。
相反，-n, --no-stat参数将不会显示该信息。







--squash 和--no-squash 
--squash 当一个合并发生时，从当前分支和对方分支的共同祖先节点之后的对方分支节点，一直到对方分支的顶部节点将会压缩在一起，使用者可以经过审视后进行提交，产生一个新的节点。
	注意1:该参数和--no-ff冲突







-s <strategy>和 --strategy=<strategy> 
-s <strategy>和 --strategy=<strategy>用于指定合并的策略。默认情况如果没有指定该参数，git将按照下列情况采用默认的合并策略：
	1. 合并节点只含有单个父节点时（如采用fast-forward模式时），采用recursive策略。
	2. 合并节点含有多个父节点时(如采用no-fast-forward模式时)，采用octopus策略。










-X <option>和 --strategy-option=<option>
在-s <strategy>时指定该策略的具体参数（下文介绍）。








-v和 --verbose
显示详细的合并结果信息。




-m <msg>
设置用于创建合并节点时的提交信息。
如果指定了--log参数，那么commit节点的短日志将会附加在提交信息里。




--abort
抛弃当前合并冲突的处理过程并尝试重建合并前的状态。






合并策略

resolve
仅仅使用三路合并算法合并两个分支的顶部节点（例如当前分支和你拉取下来的另一个分支）。这种合并策略遵循三路合并算法，由两个分支的HEAD节点以及共同子节点进行三路合并。
当然，真正会困扰我们的其实是交叉合并（criss-cross merge）这种情况。所谓的交叉合并，是指共同祖先节点有多个的情况，例如在两个分支合并时，很有可能出现共同祖先节点有两个的情况发生，这时候无法按照三路合并算法进行合并（因为共同祖先节点不唯一）。resolve策略在解决交叉合并问题时是这样处理的，这里参考《Version Control with Git》：



这里简单翻译一下：在交叉合并的情况时有一个以上的合并基准点（共同祖先节点），resolve策略是这样工作的：选择其中一个可能的合并基准点并期望这是合并最好的结果。实际上这并没有听起来的那么糟糕。通常情况下用户修改不同部分的代码，在这种情况下，很多的合并冲突其实是多余和重复的。而使用resolve进行合并时，产生的冲突也较易于处理，真正会遗失代码的情况很少。



recursive
仅仅使用三路合并算法合并两个分支。和resolve不同的是，在交叉合并的情况时，这种合并方式是递归调用的，从共同祖先节点之后两个分支的不同节点开始递归调用三路合并算法进行合并，如果产生冲突，那么该文件不再继续合并，直接抛出冲突；其他未产生冲突的文件将一直执行到顶部节点。额外地，这种方式也能够检测并处理涉及修改文件名的操作。这是git合并和拉取代码的默认合并操作。
recursive合并策略有以下参数：


ours
该参数将强迫冲突发生时，自动使用当前分支的版本。这种合并方式不会产生任何困扰情况，甚至git都不会去检查其他分支版本所包含的冲突内容这种方式会抛弃对方分支任何冲突内容。

theirs
正好和ours相反。
theirs和ours参数都适用于合并二进制文件冲突的情况。

patience
在这种参数下，git merge-recursive花费一些额外的时间来避免错过合并一些不重要的行（如函数的括号）。如果当前分支和对方分支的版本分支分离非常大时，建议采用这种合并方式。


diff-algorithm=[patience|minimal|histogram|myers]
告知git merge-recursive使用不同的比较算法。



ignore-space-change, ignore-all-space, ignore-space-at-eol 
根据指定的参数来对待空格冲突。
	• 如果对方的版本仅仅添加了空格的变化，那么冲突合并时采用我们自己的版本
	• 如果我们的版本含有空格，但是对方的版本包含大量的变化，那么冲突合并时采用对方的版本
	• 采用正常的处理过程



no-renames
关闭重命名检测。


subtree[=<path>] 
该选项是subtree合并策略的高级形式，将会猜测两颗节点树在合并的过程中如何移动。不同的是，指定的路径将在合并开始时除去，以使得其他路径能够在寻找子树的时候进行匹配。
