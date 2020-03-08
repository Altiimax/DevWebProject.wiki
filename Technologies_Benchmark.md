# Technologies Benchmark

## What strategie for the web app?
Throughout our courses of web development, we've seen three ways of thinking the architecture of a web application : 
* Using a thin-client (the load of calculation is on the server side (also known as fat-server)).
* Using a fat-client (the calculation is on the client-side (also known as thin-server)).
* Split the load between both server and client.

We've consulted each other to see wich solution seemed to suit best the constraint of our application. We then decided to go for a thin-client since our application centralize a map with group registration and renting/borrowing transactions on the server side and fewer user interaction on the client side. It allows users to have a smoother interface and a better UX that suit the purpose of the web app and no more. Furthermore, the maintenance and updates are way more effectives since we only have to do it on the server. The way people will acces the data will then not change a lot. It allows us to have a better evolution perspective.

Source : http://blog.fhblackinc.com/thin-clients-vs-fat-clients-explained?fbclid=IwAR3sdQIPkTBYxu_CarbF9Yj12Bs8S6mGqT60KNnCcqq5rYXG3QIzgGzIwB4

## Wich programmation language for back-end ? 

There were a lot of programming languages that were able to do the job for our web application, however we decided to go with Python, why?

The principal reason is that we've seen throughout our research that Python was growing in influence and many companies were using it. It made us make further research to find why. That's how we've discovered that the IEEE (Institute of Electrical and Electronics Engineers) putted Python as the best programming language of 2019 (with a score of 100) in nearly every field aside from the mobile application programmation. However, packages for mobile application exist and are available (Kivy Python, PyQt, ...).  

Source : https://programmation.developpez.com/actu/276292/Meilleurs-langages-en-2019-selon-l-IEEE-Python-leader-pour-la-troisieme-annee-consecutive-il-s-impose-dans-tous-les-domaines-dans-lesquels-il-est-utilise-du-developpement-web-a-l-embarque/

## Wich framework and why? 

Finding a « benchmark » that takes into account all the frameworks and compare them on a large scale, taking into account pro's and con's, would have been a difficult task and not really helpfull in the end. So we decided at first, to ask our contacts that work on IT field to see what were they using and what their preference were and also to do some tutorials on OpenClassrooms to see what suited the best. That permitted us to see the advantages and disadvantages of some frameworks like Django, TurboGears or Flask. 
Then, we've decided to go for one of the framework that were proposed on the workshop we had : Flask or Django. Finaly, the decision was made to use Django since we didn't have a problem of using it even if it's an heavier framework comparing to Flask. Furthermore, Django posses a lot of documentation and since it's been presented in our workshops, we can ask our teachers if their is any questions. Beside, it's not that difficult to learn.

One of the criteria choosen by our team is the fact that Django is one of the most used framework on the web development field in a lot of actual big companies. The oportunities to develop the application beyond the courses are open and numerous, but as said previously, the documentation is easily accessible and the community behind Django is solid enough to bring us support and feedback if difficulties are encountered. Furthermore, Django use an architecture that is well-known by our group : the MVC structure. This aspect impose us and will impose us to have a certain rigour and to structure our way of coding. Moreover, the fact that big companies have enthrusted Django for their applications, ensure us to have made the right choice.

##### To resume :

| PRO'S (+) | CON'S (-) |
| --------- | --------- |
| <ul><li> Popular development tool. </li><li> It's easy to find documentation. </li><li> The community is active. </li><li> Well-known architecture (MVC) => It implies rigour. </li><li> Easy to learn syntax. </li><li> Portability (suit all kind of web application). </li><li> Used by famous companies such as : **Instagram,** **Spotify,** **The Washington Post,...** => It means that we're using a framework that was thrusted to work with by big companies, proof of a certain quality. </li><li> Seen in course => It's easy to have feedback from our teachers. </li> | <ul><li> Far from being the fastest (for example, in terms of queries/seconde). </li><li> Not really suitable for small project and quick applications. </li><li> Can be an overkill, since it's a big framework and we might not have the utility of all the tools implemented.</li><li> Django is updating slowly, we might not have the latest tech always available.</li></ul>|

Sources : 
•	https://djangostars.com/blog/why-we-use-django-framework/
•	https://datafloq.com/read/advantages-and-disadvantages-of-using-django/3050
•	https://www.softkraft.co/pros-and-cons-of-django-for-python-developers/

Link of the tutorial : https://openclassrooms.com/fr/courses/4425076-decouvrez-le-framework-django

## Wich database management system and why?

The technology choosen for the database is PostgreSQL for many reason mentionned below. But the principal one is certainly the fact that all of the group members like to work with it and it motivate us to put as much effort as possible to make a functionnal and complete project. An other aspect was the fact that we had less difficulties to work with Django on PostgreSQL comparing to the problems encountered when working on MySQL.

##### To resume :

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Easy implementation via Django (tested and approuved). </li><li> Has a good amount of interesting and usefull features. (such as SQL SubSelect, triggers, views, ...) </li><li> Has a lot of interfaces available. </li><li> It's Open Source. </li><li> Used by famous companies such as : **Apple,** **Yahoo!,** **Facebook,** **Instagram,...** </li><li> Python language supported (unlike MySQL). </li><li> Accessible documentation (easy to find). </li><li> Appreciated by all the group members. </li> | <ul><li> Slower performances than some of its competitors (mostly when doing big transactions). </li><li> Data Base using SQL so we're limited to do relationnal implementation. </li><li> Mostly used for complexe transactions and big systems.</li></ul>|

Sources :
•	 https://www.aalpha.net/blog/pros-and-cons-of-using-postgresql-for-application-development/
•	https://www.keycdn.com/blog/popular-databases
•	https://hackr.io/blog/postgresql-vs-mysql

## Wich front-end framework?

To choose the right framework for the front-end side we decided to, at first, attempt to the workshop that were given on 3 framework : react, vue and angular. Our first choice was to work with angular since it impose a strict architecture (with components,...). But since we already had a back-end that work with an architecture, we decided to go for a lighter and smoother framework. Our test led us to choose React. But before being sure it was the right choice, we've searched on internet and found some informations that were conforting us that it was the framework of our need. 

The main purpose of React is to be fast, scalable and simple. In also used the MVC architecture so it's again an architecture that we know and wich we're familiar with. Furthermore, the framework is easy to learn and use components to make less redudant programmation.

##### To resume : 

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Soft learning curve, there is a lo of documentation and React is relatively easy to learn. </li><li> It's easier to create dynamic web application since the framework use features that permit less coding and easier implementation (HTML tag syntax, reusable components, HTML quotes,...). </li><li> Good performances. </li><li> Has a lot of interesting tools for development (like tools that allows to see the hierarchies of components). </li><li> Used by famous companies such as : **Airbnb,** **Netflix,** **Pinterest,** **Twitter,...** </li><li> Easier to debug with good search engines technologies and testing. </li><li> Appreciated by all the group members. </li> | <ul><li> It has continuous updates and we should always see if there is no new method that work better. => It implies to keep constantly an eye on every changes made. </li><li> The documentation is sometimes too old since the framework constantly change. </li><li> The fact that React use JSX can be a barrier since it's not that easy to understand at first sight. </li></ul>|

Sources : 
* https://aglowiditsolutions.com/blog/pros-and-cons-of-reactjs/?fbclid=IwAR0Uski6lar6ARnwQHoS_l_o2ZSLu4uWSlU1iyKWOHTrNIyZio6H9V-EH1c
* https://xbsoftware.com/blog/price-of-popularity-pros-and-cons-of-reactjs-and-react-native/?fbclid=IwAR03nd6kNqb5x0ZlQBbxSm8KfNh_msuKXADQXA4qmYWB4Raf1ULBxTHquU4

## Wich css framework?

We've choosen to work with Bootstrap since it was partially known by all of us and since it is considered to be one of the main framework in term of utilisation. We didn't have much to compare with so Bootstrap seemed to be the one we needed. 

##### To resume :

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Easy to get started. </li><li> Posess a lot of usefull features and components. </li><li> It has a lot of documentation. </li><li> It's the most used framework for css. </li><li> Bootstrap has a great Grid system that allows the app to be responsive since the devices used to view the web app can differ. </li> | <ul><li> Without style customization the web app may seems a litle bit like many other since Bootstrap use a collection of components that have consistent visual style. </li><li> It may be an overkill depending on our need. </li><li> Not everything is easily customizable. </li></ul>|

Sources :
* https://www.ostraining.com/blog/coding/bootstrap/?fbclid=IwAR0d7aQkfTv6EnSqgJmr_sDqQUJcDYxUdkOS6kWCnZPZ4zRWrpGTpf596mk
* https://bootstrapcreative.com/pros-cons-using-bootstrap-web-development/?fbclid=IwAR0XAm5gqqSemWIkUz-5GDwupC9pD49uu79MhNlTZWkU_6yleLN6Y5Rf49A