# Database <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Technological Choices](#technological-choices)
  - [Wich database ?](#wich-database)
      - [Summary](#summary)
- [Database diagram](#database-diagram)

## Technological Choices 

### Wich database ?

The chosen technology for our database is PostgreSQL and this for many reason mentioned below. One of the main reasons though is the fact that all of the group members like to work with it. It encourages us to put as much effort as possible to make a functional and complete project.
It's also good to mention that we were hesitating between PostgreSQL and MySQL and therefor decided to try both of them. We encountered a lot of difficulties linking a MySQL database to Django whereas nearly none with PostgreSQL. This test made us choose PostgreSQL as our database. 

##### Summary

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Easy implementation via Django (tested and approuved). </li><li> Has a good amount of interesting and usefull features. (such as SQL SubSelect, triggers, views, ...) </li><li> Has a lot of interfaces available. </li><li> It's Open Source. </li><li> Used by famous companies such as : **Apple,** **Yahoo!,** **Facebook,** **Instagram,...** </li><li> Python language supported (unlike MySQL). </li><li> Accessible documentation (easy to find). </li><li> Appreciated by all the group members. </li> | <ul><li> Slower performances than some of its competitors (mostly when doing big transactions). </li><li> Data Base using SQL so we're limited to do relational implementation. (which in our case doesn't matter since we need a relatonal database!) </li><li> Mostly used for complexe transactions and big systems.</li></ul>|


## Database diagram
![db diagram](https://github.com/Altiimax/DevWebProject/blob/master/toolbox_website/DB/docs/db_schematic.png) 