# Supported Configurations

Manual testing is performed on the following configurations:
1. Windows 8.1/10 Firefox latest.
2. Windows 8.1/10 Chrome latest.
3. Windows 10 Edge latest.
4. MacOS Sierra Safari latest.
5. iOS 10+ Safari latest.
6. Android 4+ Chrome latest.

Other configurations might work but they are not tested and not maintained.

# Test Account

To login on the page with a test user, please use the following credentials: 

Username: test

pwd: (fill in please, whoever created this test-account) 

E-mail: test@test.de (not needed for login) 


# Testing and Travis CI

Unit tests can be found in [tests.py](https://github.com/SNDjango/server/blob/devel/snd/image_board/tests.py)
Django guide for writing tests: [Testing in Django](https://docs.djangoproject.com/en/1.11/topics/testing/)

The tests can be run with `python manage.py test`

Travis runs those tests after every push and when creating a PR. 
The config is located in [.travis.yml](https://github.com/SNDjango/server/blob/devel/.travis.yml)
In Travis the environment variable `BUILD_ON_TRAVIS` is set, that's how different settings can apply when running in the Travis VM.

Travis is only as good as the tests you have written, so go write more tests ;)

# Resolving Local Database Issues
1. `db.sqlite3` löschen.
2. `python manage.py migrate` ausführen.    
3. prüfen ob alle dependencies installiert sind, `pip install -r requirements.txt` im project root.
