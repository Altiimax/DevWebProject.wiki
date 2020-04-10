# Back end <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Technological Choices](#technological-choices)
  - [Which programming language ?](#which-programming-language)
  - [Which framework ?](#which-framework)
      - [Summary](#summary)

## Technological Choices 

### Which programming language ?

There are a lot of programming languages that are able to do the job for our web application, however we decided to go with Python, why?

The main reason is that we've seen throughout our research that Python was growing in influence and many companies were using it. It made us make further research to find out why. That's how we've discovered that the IEEE (Institute of Electrical and Electronics Engineers) putted Python as the best programming language of 2019 (with a score of 100) in nearly every field aside from the mobile application programmation. However, packages for mobile application exist and are available (Kivy Python, PyQt, ...).  

### Which framework ?

Making a « benchmark » that takes into account all the frameworks and compare them on a large scale, taking into account pro's and con's, would have been a difficult task and not really helpful in the end. At first, we decided to ask people who work in the IT industry what framework they were using and what their preferences were. We also started some OpenClassroom tutorials to see what suited the best. That gave us a better understanding of the advantages and disadvantages of some frameworks like Django, TurboGears or Flask. 
We finally decided to go for one of the framework were introduced during the workshops we had : Django. This framework is heavier than Flask but we liked working with it and the fact that it was more structured is, for our project, a good thing! Furthermore, Django has a lot of online documentation and since we had a workshops on it, we can always ask our teachers if we can't solve an issue by ourselves.

One of the chosen criteria is the fact that Django is one of the most used framework in web development and widely used in a lot of  big companies such as Instagram, Spotify or even Youtube. The opportunities to develop and deploy the application beyond the course are big and numerous. Furthermore, Django uses an architecture that is well-known by our group, the MVC architecture. This aspect contrains us to be rigorous in the way of structuring our code. Moreover, the fact that big companies have entrusted Django for their applications, ensure us to have made the right choice.

##### Summary 

| PRO'S (+) | CON'S (-) |
| --------- | --------- |
| <ul><li> Popular development tool. </li><li> It's easy to find documentation. </li><li> The community is active. </li><li> Well-known architecture (MVC) => It implies rigour. </li><li> Easy to learn syntax. </li><li> Portability (suit all kind of web application). </li><li> Used by famous companies such as : **Instagram,** **Spotify,** **The Washington Post,...** => It means that we're using a framework that was thrusted to work with by big companies, proof of a certain quality. </li><li> Seen in course => It's easy to have feedback from our teachers. </li> | <ul><li> Far from being the fastest (queries/seconde). </li><li> Not really suited for small projects and quick applications. </li><li> Can be an overkill, since it's a big framework and we might not have the utility of all the tools implemented.</li><li> Django is updating slowly, we might not have the latest tech always available.</li></ul>|