## How to contribute

1. create a new branch from an up-to-date devel named  \<branch-name\>-#\<issue-id\> (for example fix-navbar-#14), where branch-name is a meanigful name and issue-id is the issue you are working on.
`git fetch; git checkout -b <branch-name>-#<issue-id> origin/devel`
2. before you start working push your branch, so people see what you are working on.
`git push origin <branch-name>-#<issue-id>`
3. start working and commit your changes!
4. Once you are done, merge devel into your branch and fix any conflicts.
`git fetch; git merge origin/devel`
5. Push your changes.
6. Create a Pull Request and wait for someone to review your code. Put _closes #\<issue-id\>_ in the title. the issue will be automatically closed once your branch gets merged.
7. you can delete your branch after it has been merged.