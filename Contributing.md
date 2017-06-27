1. create a new branch from an up-to-date devel named `<branch-name>-#<issue-id>` , where branch-name is a meaningful name and issue-id is the issue you are working on. `git fetch; git checkout -b <branch-name>-#<issue-id> origin/devel`
2. before you start working push your branch, so people see what you are working on. `git push origin <branch-name>-#<issue-id>`
3. start working and commit your changes! Don't forget to test everything thoroughly.
4. Once you are done, merge devel into your branch and fix any conflicts. `git fetch; git merge origin/devel`
5. Push your branch again `git push origin <branch-name>-#<issue-id>`
6. Create a Pull request on GitHub and wait for someone to merge your branch into devel. Put `closes #<issue-id>` in the title, so the issue gets closed automatically. Check for conflicts and Travis Errors.
7. Once it has been merged you can delete the remote branch using `git push origin :<branch-name>-#<issue-id>`

## Clean up your migrations
If you have generated many migrations during development it might be a good idea to delete them and bundle all changes to the database in one migration.  
To remove unwanted migrations navigate to the `snd/image_board/migrations/` directory and delete the migration files you have generated. **Don't delete the migrations that have been created by others, only the ones that have been added to your local branch in case your created multiple.**
Now run `python manage.py makemigrations`  
You can now commit a single file with all changes, instead of the same changes spread over multiple files.

## Other useful commands
 `git branch -a` - shows all branches (local and in remote) that exist in the project 