# Code style
**Python style guide:**
https://www.python.org/dev/peps/pep-0008/

Use PyCharm for development. A free student's license can be obtained from jetbrains.com/student.
PyCharm fixes many issues with code formatting.

Use **docstrings** to document your code. Function descriptions should contain descriptions of input and output paramteres. Class descriptions should contain descriptions of its fields and the exact area of responsibility of that class.
https://www.python.org/dev/peps/pep-0257/

No comments in html and css!

# Commit policies
**Atomic commits**

Every commit should contain one and only one useful change. Never mix functional changes with refactorings. Never fix styling issues together with other changes in a single commit. Every single commit is verified independently and thus must follow all rules as laid out above, build successfully, pass all static code check, pass all tests run as part of pre-merge verification. The change must be reviewable, meaning large refactorings must be broken down into steps that are graspable by a human being. Don't split a conceptually individual change into multiple commits, as these are also hard to review.


**Commit message**

The commit message must document what has changed with this commit and it must explain why it has changed. This is important in order to provide context for the reviewer and for other engineers stumbling on your code change to make sense of it. The commit messages must follow our unified style:

Task-1234: Commit message title, must fit on one line

Description of the commit, what changed and why. Can span multiple
lines, wrapped at 75 chars.

You should prefix the title with the Task id, if the commit is related to that issue. 


**Squashing commits** 

If you have done many commits after one another, dealing with the issue, then it is advied to squash these into one commit to make review easier. Only do this with commits that have not yet been merged into other branches (namely devel).

If you want to push the three latest commits into the first of those three, type following: 
`git rebase -i HEAD~3`. You will now have something like this in your editor: 

pick f392171 Added new feature X

pick ba9dd9a Added new elements to page design

pick df71a27 Updated CSS for new elements 

In order to squash, edit as follows: 

pick f392171 Added new feature X

squash ba9dd9a Added new elements to page design

squash df71a27 Updated CSS for new elements


Then save. You will be prompted to add a new commit message. save again. Run git status to ensure that your commits have been reduced. After successful squash you can push your commit(s). 

More info on Squash here: https://www.devroom.io/2011/07/05/git-squash-your-latests-commits-into-one/ 
 