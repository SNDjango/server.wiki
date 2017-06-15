## How to contribute

1. create a new branch from an up-to-date devel named  \<branch-name\>-#\<issue-id\> (for example fix-navbar-#14), where branch-name is a meanigful name and issue-id is the issue you are working on. Creating a branch does NOT check out the branch. `git branch fix-navbar-#14`
2. Now fetch a fresh version of devel. Then check out your newly created branch. `git fetch; git checkout -b fix-navbar-#14 origin/devel`
3. before you start working push your branch, so people see what you are working on.
`git push origin <branch-name>-#<issue-id>`
4. start working and commit your changes!
5. Once you are done, merge devel into your branch and fix any conflicts.
`git fetch; git merge origin/devel`
6. Push your changes.
7. Create a Pull Request and wait for someone to review your code. Put _closes #\<issue-id\>_ in the title. the issue will be automatically closed once your branch gets merged.
8. you can delete your branch after it has been merged.


## Clean up your migrations
If you have generated many migrations during development it might be a good idea to delete them and bundle all changes to the database in one migration.  
To remove unwanted migrations navigate to the `snd/image_board/migrations/` directory and delete the migration files you have generated.  
Now run `python manage.py makemigrations`  
You can now commit a single file with all changes, instead of the same changes spread over multiple files.