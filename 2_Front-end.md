# Front end <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Foreword](#foreword)
  - [What strategy for our web app?](#what-strategy-for-our-web-app)
- [Technological Choices](#technological-choices)
  - [Which framework?](#which-framework)
      - [Summary](#summary)
  - [Which css framework?](#which-css-framework)
      - [Summary](#summary-1)

## Foreword

### What strategy for our web app?
Throughout our courses of web development, we've seen three ways of designing the architecture of a web application : 
* Using a thin-client (the calculation load is on the server side (also known as fat-server)).
* Using a fat-client (the calculation load is on the client-side (also known as thin-server)).
* Split the load between both server and client.

We discussed and did some research to see which solution suits best to meet the constraints of our application. We decided to go for a somewhat fat-client and thin-server since our application is meant to be fast and responsible. In making our app thin-server, the server can be able to handle more request for smaller interraction such has putting informations or fetching informations on the database. It provide users with a smooth interface and a better UX since the application is more responsive and doesn't need to wait too much to entirely refresh. Furthermore, the maintenance and updates are way more efficient since we only have to do it on the server. The way people will access the data will not change a lot. It allows us to have a better perspective of evolution. In a counter part, it's hard for this kind of application to be SEO optimized since there is not much Urls, their not really search engine friendly.


## Technological Choices 

### Which framework?

To choose the right framework for the front-end side we decided to, at first, attend to the workshops that were given on : React, Vue and Angular. Our first choice was to work with angular since it imposes us a strict architecture (with components,...). But since we already had a back-end that work with a strict architecture, we decided to go for a lighter framework. After trying out and after doing some research on the internet on View and React, we ended up choosing React. Here is why :   

The main purpose of React is to be fast, scalable and simple. It also uses the MVC architecture , an architecture that we know and which we're familiar with. Furthermore, the framework is easy to learn and uses components to make less redundant coding.

##### Summary 

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Soft learning curve, there is a lot of documentation and React is relatively easy to learn. </li><li> It's easier to create dynamic web application since the framework uses features that permit less coding and easier implementation (HTML tag syntax, reusable components, HTML quotes,...). </li><li> Good performances. </li><li> Has a lot of interesting tools for development (like tools that allows to see the hierarchies of components). </li><li> Used by famous companies such as : **Airbnb,** **Netflix,** **Pinterest,** **Twitter,...** </li><li> Easier to debug with good search engines and in depth testing. </li><li> Appreciated by all the group members. </li> | <ul><li> It's continuously updated, which is a good thing but that implies that we should always keep an eye out for new and better methods.</li><li> The documentation is sometimes too old since the framework constantly changes. </li><li> The fact that React use JSX can be a barrier since it's not that easy to understand at first sight. </li></ul>|

### Which css framework?

We chose to work with Bootstrap since it was partially known by all of the group members and since it's considered to be one of the most used frameworks. We didn't have much to compare it with so Bootstrap seemed to be an obvious choice. 

##### Summary

| PRO'S | CON'S |
| ----- | ----- |
| <ul><li> Easy to get started. </li><li> Posses a lot of useful features and components. </li><li> It has a lot of documentation. </li><li> It's the most used framework for css. </li><li> Bootstrap has a great Grid system that allows the app to be responsive and easily adapted to different screen sizes. </li> | <ul><li> Without style customization the web app may seem a little bit like many other since Bootstrap use a collection of components that have consistent visual style. </li><li> It may be an overkill depending on our need. </li><li> Not everything is easily customizable. </li></ul>|