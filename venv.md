## Python Virtual Environment

A virtual environment is a self-contained directory tree that contains a Python installation and packages. Using a virtual environment keeps packages from being installed globally and gives you a reproducible and clean environment. 
While you can just install all dependencies globally, using a virtual environment is certainly the clean way. 

### Setting up a virtual environment for python3 on Debian/Ubuntu
1. Install the package python3-venv  `apt update; apt install python3-venv`
2. Navigate to the root directory of SNDjango/server
3. run `pyvenv venv`    The tool will now create the directory venv. It's in .gitignore so it does not get tracked by git.
4. to use the virtual environment you have to run `source venv/bin/activate`
5. use pip and python commands as you are used to, but don't forget to activate the virtual environment in every new shell. 

In your virtual environment you can also update pip, which you usually can't do globally without a hasstle.
`pip install --upgrade pip`

### Installing dependencies
To install the dependencies needed to run the django server you need to run `pip install -r requirements.txt`  in the project root. don't forget to activate your virtual environment.