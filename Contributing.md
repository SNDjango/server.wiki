## How to contribute

1.  First fetch a fresh verion of devel. Then create a new branch from an up-to-date devel named  \<branch-name\>-#\<issue-id\> (for example fix-navbar-#14), where branch-name is a meanigful name and issue-id is the issue you are working on. Creating a branch does NOT check out the branch. For creating new branch: `git branch fix-navbar-#14`
2. Then check out your newly created branch. `git checkout <branch-name>-#<issue-id> origin/devel`
3. before you start working push your branch, so people see what you are working on. `git push origin <branch-name>-#<issue-id>:<branch-name>-#<issue-id>`
4.A Start working on your local repository (Do the changes you want to make). 
4.B: Now it´s time to commit your changes! First: Use `git status`, then use `git add /<FOLDER>/<FOLDER>/<filename>.<filetype>` for each file you have added or updated. Then finally do `git commit` or alternatively `git commit -m "<YOUR COMMIT MESSAGE HERE>"`
5. Once you are done, merge devel into your branch and fix any conflicts.
`git fetch; git merge origin/devel` (You don´t have to make a merge message, git has created a default one for you. just hit save and exit (or :x in vim)
6. Push your changes. `git push origin <branch-name>-#<issue-id>`
6.B IF NEEDED: MIGRATE YOUR CHANGES! `python3 manage.py migrate` (or python without 3, depending on which device you are using and if you have several python versions installed)
7. Run server before you make your pull request, to check your own code. `python3 manage.py runserver`. If you want to make more changes, you don´t have to end the session, let it running and just refresh the page after changing your files. Remember you need to commit again if you have made any changes. (Follow through steps from 4B). 
8. Create a Pull Request and wait for someone to review your code. Do NOT create a pull request until you are certain you are done! 
9.? Put _closes #\<issue-id\>_ in the title. the issue will be automatically closed once your branch gets merged.
10. After a colleague has reviewed your code and merged it, you can delete your branch after it has been merged. 


## Clean up your migrations
If you have generated many migrations during development it might be a good idea to delete them and bundle all changes to the database in one migration.  
To remove unwanted migrations navigate to the `snd/image_board/migrations/` directory and delete the migration files you have generated.  
Now run `python manage.py makemigrations`  
You can now commit a single file with all changes, instead of the same changes spread over multiple files.