By default TUGag uses a sqlite3 database, which is only good for testing. Supported production databases are MySQL/MariaDB and Postgres. You can set which one to use with environment variables.

`export TUGAG_DATABASE=postgresql` valid values are postgresql and mysql

`export TUGAG_DB_USER=<user>`

`export TUGAG_DB_PASSWORD=<password>`

`export TUGAG_DB_HOST=host` default is 127.0.0.1 if nothing set.

`export TUGAG_SECRET_KEY=a5$edca3a5))b8fb$54ae6-1d236&5274626ba` dont't forget to set a secret key if security is relevant.

`python manage.py migrate` applly migrations to update your database