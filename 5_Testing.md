# Testing <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Backend](#backend)
  - [Pytest](#pytest)
  - [Postman](#postman)
- [Frontend](#frontend)

## Backend

### Pytest
To perform backend tests we used a python module called __pytest__ which has a specific version for Django. 

Since the (nearly) only purpose of our backend is to provide an API, we focussed our tests on the api itself. Django and pytest don't provide an easy way to design unit-tests for the api but instead they recommend some kind of integration-tests (strictly speaking these are not unit-tests since they require a running database server but they don't use the original database! Django creates a test-database which we fill with dummy data on which tests can be made. So it is kind of a mix between unit-tests and integration-tests.) 

__Example of API GET-request test on _/api/persons/_ endpoint :__

![get person](img/Backend-Test_example.png)
> :warning: Note that we did not test all of our endpoints as thoroughly as the example shown above. We usually tested if the response status-code was the one expected. This is of course not enough to really test if the data received is indeed the right one!
> Because this project has already taken a lot of our time and the fact that we manually tested our API with Postman, we didn't continue implementing more in-depth tests even though we easily could! 

<br>

__Test Code Coverage results made on 19/05/2020 :__

![Backend test-coverage](img/BackendTestCoverage.png)

### Postman

In addition to these scripted tests, we manually tested our API while creating it using Postman. This gave us a real-time feedback and a nice visual context for each api request we made. 

## Frontend