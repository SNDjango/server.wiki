**Make sure your are tracking an up-to-date devel or that an up-to-date devel is merged into your branch.**

## Errors migrating the database
If you get errors running `python manage.py migrate` try deleting the file _snd/db.sqlite3_ and running the migration again.

## Django errors
If you experience Django errors that others don't you might be missing dependencies or migrations.
Stop your Django server, run `python manage.py migrate` and `pip install -r requirements.txt` (in the project root)

## Travis errors
Travis does nothing but install the packages in requirements.txt, generate a new database and run the server in a clean environment. You should see the exact same errors if you delete your database and run `python manage.py migrate`
If not, create a clean [virtual environment](venv) and run `pip install -r requirements.txt; cd snd; python manage.py migrate` inside. Then fix the problems based on the output you get. 