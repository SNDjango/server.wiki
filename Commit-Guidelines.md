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