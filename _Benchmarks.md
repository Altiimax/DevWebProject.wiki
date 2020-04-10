# Technologies Benchmark

## What strategie for the web app?
Throughout our courses of web development, we've seen three ways of designing the architecture of a web application : 
* Using a thin-client (th calculation load is on the server side (also known as fat-server)).
* Using a fat-client (the calculation load is on the client-side (also known as thin-server)).
* Split the load between both server and client.

We discussed and did some research to see which solution suits best to meet the constraints of our application. We decided to go for a somewhat thin-client since our application is centralized around an interactive map. This will provide the users with a smooth interface and a better UX. Furthermore, the maintenance and updates are way more efficient since we only have to do it on the server. The way people will access the data will not change a lot. It allows us to have a better perspective of evolution.

## Which programming language for the back-end ? 

There are a lot of programming languages that are able to do the job for our web application, however we decided to go with Python, why?

The main reason is that we've seen throughout our research that Python was growing in influence and many companies were using it. It made us make further research to find out why. That's how we've discovered that the IEEE (Institute of Electrical and Electronics Engineers) putted Python as the best programming language of 2019 (with a score of 100) in nearly every field aside from the mobile application programmation. However, packages for mobile application exist and are available (Kivy Python, PyQt, ...).  

## Which framework and why? 

Making a « benchmark » that takes into account all the frameworks and compare them on a large scale, taking into account pro's and con's, would have been a difficult task and not really helpful in the end. At first, we decided to ask people who work in the IT industry what framework they were using and what their preferences were. We also started some OpenClassroom tutorials to see what suited the best. That gave us a better understanding of the advantages and disadvantages of some frameworks like Django, TurboGears or Flask. 
We finally decided to go for one of the framework were introduced during the workshops we had : Django. This framework is heavier than Flask but we liked working with it and the fact that it was more structured is, for our project, a good thing! Furthermore, Django has a lot of online documentation and since we had a workshops on it, we can always ask our teachers if we can't solve an issue by ourselves.

One of the chosen criteria is the fact that Django is one of the most used framework in web development and widely used in a lot of  big companies such as Instagram, Spotify or even Youtube. The opportunities to develop and deploy the application beyond the course are big and numerous. Furthermore, Django uses an architecture that is well-known by our group, the MVC architecture. This aspect contrains us to be rigorous in the way of structuring our code. Moreover, the fact that big companies have entrusted Django for their applications, ensure us to have made the right choice.

##### To summarize :

| PRO'S (+) | CON'S (-) |
| --------- | --------- |
| <ul><li> Popular development tool. </li><li> It's easy to find documentation. </li><li> The community is active. </li><li> Well-known architecture (MVC) => It implies rigour. </li><li> Easy to learn syntax. </li><li> Portability (suit all kind of web application). </li><li> Used by famous companies such as : **Instagram,** **Spotify,** **The Washington Post,...** => It means that we're using a framework that was thrusted to work with by big companies, proof of a certain quality. </li><li> Seen in course => It's easy to have feedback from our teachers. </li> | <ul><li> Far from being the fastest (queries/seconde). </li><li> Not really suited for small projects and quick applications. </li><li> Can be an overkill, since it's a big framework and we might not have the utility of all the tools implemented.</li><li> Django is updating slowly, we might not have the latest tech always available.</li></ul>|

Link of the tutorial : https://openclassrooms.com/fr/courses/4425076-decouvrez-le-framework-django

## Wich database management system and why?

The chosen technology for our database is PostgreSQL and this for many reason mentioned below. One of the main reasons though is the fact that all of the group members like to work with it. It encourages us to put as much effort as possible to make a functional and complete project.
It's also good to mention that we were hesitating between PostgreSQL and MySQL and therefor decided to try both of them. We encountered a lot of difficulties linking a MySQL database to Django whereas nearly none with PostgreSQL. This test made us choose PostgreSQL as our database. 

##### To summarize :

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Easy implementation via Django (tested and approuved). </li><li> Has a good amount of interesting and usefull features. (such as SQL SubSelect, triggers, views, ...) </li><li> Has a lot of interfaces available. </li><li> It's Open Source. </li><li> Used by famous companies such as : **Apple,** **Yahoo!,** **Facebook,** **Instagram,...** </li><li> Python language supported (unlike MySQL). </li><li> Accessible documentation (easy to find). </li><li> Appreciated by all the group members. </li> | <ul><li> Slower performances than some of its competitors (mostly when doing big transactions). </li><li> Data Base using SQL so we're limited to do relational implementation. (which in our case doesn't matter since we need a relatonal database!) </li><li> Mostly used for complexe transactions and big systems.</li></ul>|

## Which front-end framework?

To choose the right framework for the front-end side we decided to, at first, attend to the workshops that were given on : React, Vue and Angular. Our first choice was to work with angular since it imposes us a strict architecture (with components,...). But since we already had a back-end that work with a strict architecture, we decided to go for a lighter framework. After trying out and after doing some research on the internet on View and React, we ended up choosing React. Here is why :   

The main purpose of React is to be fast, scalable and simple. It also uses the MVC architecture , an architecture that we know and which we're familiar with. Furthermore, the framework is easy to learn and uses components to make less redundant coding.

##### To summarize : 

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Soft learning curve, there is a lot of documentation and React is relatively easy to learn. </li><li> It's easier to create dynamic web application since the framework uses features that permit less coding and easier implementation (HTML tag syntax, reusable components, HTML quotes,...). </li><li> Good performances. </li><li> Has a lot of interesting tools for development (like tools that allows to see the hierarchies of components). </li><li> Used by famous companies such as : **Airbnb,** **Netflix,** **Pinterest,** **Twitter,...** </li><li> Easier to debug with good search engines and in depth testing. </li><li> Appreciated by all the group members. </li> | <ul><li> It's continuously updated, which is a good thing but that implies that we should always keep an eye out for new and better methods.</li><li> The documentation is sometimes too old since the framework constantly changes. </li><li> The fact that React use JSX can be a barrier since it's not that easy to understand at first sight. </li></ul>|

## Which css framework?

We chose to work with Bootstrap since it was partially known by all of the group members and since it's considered to be one of the most used frameworks. We didn't have much to compare it with so Bootstrap seemed to be an obvious choice. 

##### To summarize :

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Easy to get started. </li><li> Posses a lot of useful features and components. </li><li> It has a lot of documentation. </li><li> It's the most used framework for css. </li><li> Bootstrap has a great Grid system that allows the app to be responsive and easily adapted to different screen sizes. </li> | <ul><li> Without style customization the web app may seem a little bit like many other since Bootstrap use a collection of components that have consistent visual style. </li><li> It may be an overkill depending on our need. </li><li> Not everything is easily customizable. </li></ul>|