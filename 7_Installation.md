# Installation <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Files](#files)
- [Database](#database)
- [Back end](#back-end)
  - [First installation](#first-installation)
  - [Start development server](#start-development-server)
  - [Update packages](#update-packages)
- [Front end](#front-end)
  - [First installation](#first-installation-1)
  - [Start development server](#start-development-server-1)

:heavy_exclamation_mark: Be sure to use the correct commands depending on your operating system (Unix-based or Windows)

## Files
The very first step is to retrieve all the files from our GitHub repository either
1. by cloning the repository to your local machine
    ```bash
    git clone https://github.com/Altiimax/DevWebProject.git  
    ```
2. by manually downloading the repository: [download](https://github.com/Altiimax/DevWebProject/archive/master.zip)

Once the repository is cloned or extracted you should have a file-structure similar to the this : (minor changes may be present!)
```bash
.
└── DevWebProject
    ├── .gitignore
    ├── README.md
    ├── docs
    │   └── ...
    └── toolbox_website
        ├── DB
        │   ├── data
        │   ├── docker
        │   └── docs
        ├── README.md
        ├── requirements.txt
        ├── toolbox_django
        │   ├── manage.py
        │   ├── settings
        │   ├── toolbox_app
        │   └── tools
        └── toolbox_react
            ├── .gitignore
            ├── package-lock.json
            ├── package.json
            ├── public
            ├── readme.md
            └── src
```

:warning: If you don't have the following file structure, please contact one of the project contributors. 

## Database 
//TODO 


## Back end 
### First installation 
In order to run our project we have to set-up our python virtual environment with all the necessary packages such as Django etc.

1. Open a terminal and check that you have at least `python 3.7.4` and `pip` installed
    ```bash
    # UNIX #
    python3 -V
    pip3 -V

    # -------------------------- #

    # WINDOWS #
    py -v
    pip -V  
    ```
2. Navigate to the _toolbox_website_ directory
    ```bash
    cd .../DevWebProject/toolbox_website
    ```
3. Create and activate a new virtual environment
    ```bash
    # UNIX #
    python3 -m venv venv        # creating venv
    source venv/bin/activate    # activating venv
    
    # -------------------------- #

    # WINDOWS #
    py -m venv venv         # creating venv
    venv/Scripts/activate   # activating venv
    ```
4. Install all required modules using the _requirements.txt_ file    
    ```bash
    # UNIX #
    pip3 install -r requirements.txt

    # -------------------------- #

    # WINDOWS #
    pip install -r requirements.txt
    ```
5. Check that all modules were correctly installed 
    ```bash
    # UNIX #
    pip3 freeze

    # -------------------------- #

    # WINDOWS #
    pip freeze
    ```
    Should output something similar to this : 
    ```properties
    asgiref==3.2.3
    Django==3.0.3
    django-cors-headers==3.2.1
    djangorestframework==3.11.0
    Markdown==3.2.1
    Pillow==7.0.0
    psycopg2==2.8.4
    pytz==2019.3
    sqlparse==0.3.1
    ```

### Start development server 
1. Navigate to the _toolbox_website_ directory
    ```bash
    cd .../DevWebProject/toolbox_website
    ```
2. Activate your python venv 
    ```bash
    # UNIX #
    source venv/bin/activate    # activating venv
    
    # -------------------------- #

    # WINDOWS #
    venv/Scripts/activate   # activating venv
    ```
3. Navigate to the _toolbox_django_ directory
    ```bash
    cd toolbox_django
    ```
4. Start development server 
    ```bash
    # UNIX #
    python3 manage.py runserver
   
    # -------------------------- #

    # WINDOWS #
    py manage.py runserver
    ```
5. The server should have started with the following information :
    ```bash
    Watching for file changes with StatReloader
    Performing system checks...

    System check identified no issues (0 silenced).
    April 13, 2020 - 11:51:34
    Django version 3.0.3, using settings 'settings.settings'
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CONTROL-C.
    ```

### Update packages 
You should consider updating your packages if any changes were made in the _requirements.txt_ file. 
1. Navigate to the _toolbox_website_ directory
    ```bash
    cd .../DevWebProject/toolbox_website
    ```
2. Update packages
    ```bash
    # UNIX #
    pip3 install --upgrade --force-reinstall -r requirements.txt

    # -------------------------- #

    # WINDOWS #
    pip install --upgrade --force-reinstall -r requirements.txt
    ```

## Front end 
### First installation

1. Check that you have nodeJs and npm installed 
    ```bash
    node -v
    > v12.16.1
    npm -v
    > 6.13.7
    ```
    If it's not the case please install them from here : https://nodejs.org/en/download/
2. Navigate to the _toolbox_react_ directory
    ```bash
    cd .../DevWebProject/toolbox_website/toolbox_react
    ```
3. Install/update all packages from the _package.json_ file
    ```bash
    npm update
    ```

### Start development server 
To start the React development server simply use the following command 
```bash
npm start
```
If everything has started normally, a localhost webpage should be opened and the terminal output should looks like this :
```bash
Compiled successfully!

You can now view toolbox_react in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.1.16:3000    #this ip might be different!

Note that the development build is not optimized.
To create a production build, use npm run build.
```