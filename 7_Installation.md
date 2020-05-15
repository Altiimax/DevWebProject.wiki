# Installation <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [In production](#in-production)
- [In development](#in-development)
  - [Files](#files)
  - [Database](#database)
    - [Fresh installation (not recommended)](#fresh-installation-not-recommended)
    - [Setup from file (recommended)](#setup-from-file-recommended)
  - [Back end](#back-end)
    - [First installation](#first-installation)
    - [Start development server](#start-development-server)
    - [Update packages](#update-packages)
  - [Front end](#front-end)
    - [First installation](#first-installation-1)
    - [Start development server](#start-development-server-1)

:heavy_exclamation_mark: Be sure to use the correct commands depending on your operating system (Unix-based or Windows)

# In production
Our website has been published using a web-hosting service called "Heroku".
The following explanation is therefor only applicable for Heroku!

0. Make sure that you have created the database on a server and that you have the correct login information. (see __In development__ section for DB installation)
1. Create Heroku account [Heroku](https://id.heroku.com/login)
2. Create Heroku app & install heroku CLI
    > :warning: The app-name will be part of your website URL !
3. Create a folder and navigate into it. 
    ```bash
    mkdir toolboxWebsite 
    cd toolboxWebsite
    ```
4. Clone our repository into this folder.
    ```bash
    git clone https://github.com/Altiimax/DevWebProject.git
    ```
5. Move and/or delete the files and directories to obtain the following directory structure :
    ```bash
    .
    ├── .git
    ├── .gitignore
    ├── Procfile
    ├── build/
    ├── manage.py
    ├── package-lock.json
    ├── package.json
    ├── public/
    ├── requirements.txt
    ├── runtime.txt
    ├── settings/
    ├── src/
    ├── toolbox_app/
    └── toolsImgs/
    ```
    > :warning: you MUST respect this structure !
6. Delete the .git file, initiate a new git repository and link it to heroku's remote repository.
    ```bash
    rm -rf .git
    git init
    heroku git:remote -a 'your-app-name' 
    #this instruction can be found on your Herocu dashboard webpage! 
    ```
7. Install the required buildpacks for Heroku to know what languages we used.
    ```bash
    heroku buildpacks:set heroku/python
    heroku buildpacks:add --index 1 heroku/nodejs
    ```
8. :heavy_exclamation_mark:Open __settings/settings.py__ and uncomment the marked lines for production. (see example below)
   ```python
   ########################################################
    # ! CHECK BOTTOM OF FILE FOR PRODUCTION SETTINGS 
    # ! CHECK FOR COMMENTS IN FILE FOR OTHER PRODUCTION SETTINGS
    ########################################################

    DEBUG = False # ! MUST BE SET TO FALSE IN PRODUCTION
    
    ...
   ``` 
9. :heavy_exclamation_mark: Open __settings/urls.py__ and uncomment the marked lines for production.
10. :heavy_exclamation_mark: Open __src/prod.json__ and change 
    ```json 
    {
        "inDev": true
    }
    ``` 
    to 
    ```json
    {
        "inDev": false
    }
    ```
11. Run the following commands and check for any errors. 
    ```bash
    git add -A
    git commit -m "your commit information"
    git push heroku master
    ```
12. Your website is online at https://`your-app-name`.herokuapp.com

# In development 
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
### Fresh installation (not recommended)
:warning: You must have postgreSQL installed. 

1. Start your postgreSQL server.
2. Open a terminal and connect to your postgresql server as root.
   ```bash
   psql postgres 
   ```
3. Créate a new user/role with the following information: name = 'admin', password = 'devweb2'.
   ```bash
   create role admin with login password 'devweb2'; 
   ```
4. Check if the user has been created.
   ```bash
   \du 
   ```
5. Add permissions to the newly created user
   ```bash 
   alter role admin createdb;
   ```
6. Check that the permissions have been added to the user.
   ```bash
   \du
   ```
7. Quit 
   ```bash
   \q
   ```
8. Reconnect to your postgresql server as the newly created user.
   ```bash
   psql postgres -U admin;
   ```
9. Créate our database scheme 'toolbox_db'
   ```bash
   create database toolbox_db;
   ```
10. Grant all privileges to the admin user (all privileges meaning the one we gave him in the first place)
    ```bash
    grant all privileges on database toolbox_db to admin;
    \connect toolbox_db
    ```
11. Check that the database has been created and that the admin user has acces.
    ```bash
    \list
    ```
12. Quite
    ```bash
    \q
    ```
13. Change the root password to prevent any easy attacks
    ```bash
    psql postgres
    \password
    # follow the instructions on cli
    ```
14. Once done, you will have to create a User in Django and migrate.
    ```bash
    python3 manage.py createsuperuser
    # follow the instructions on cli
    python3 manage.py makemigrations
    python3 manage.py migrate
    ```
:warning: Don't forget to change the IP address of the database in the Django settings.py file !  

### Setup from file (recommended)
1. Copy the folder `../DB/docker/Linux/ ` to the server on which you want to install our database.
2. Make sure you have [docker](https://www.docker.com/) installed on the server.
3. Navigate into the `Linux` folder.
    ```bash
    cd ../Linux/
    ```
4. Run docker-compose to create and start the pre-configured database.
    ```bash
    docker-compose up -d
    # if your docker container isn't started, run "docker-compose up" to view the logs
    ```
5. Enter the docker container and change the root password of postgres.
    ```bash
    docker exec -it postgreSQL bash
    ...
    psql postgres
    \password
    # follow the instructions on cli
    \q
    ```
6. Your database is up and running on your server!

:warning: Don't forget to change the IP address of the database in the Django settings.py file !  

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
    pip3 install -r requirements.txt
    ```
5. Check that all modules were correctly installed 
    ```bash
    pip3 freeze
    ```
    Should output something similar to this : (with possibly more packages !)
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
    pip3 install -r requirements.txt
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