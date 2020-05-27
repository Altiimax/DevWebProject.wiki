# Installation <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Coaching 1: 19/02](#coaching-1-1902)
  - [Topics to cover](#topics-to-cover)
  - [Comments per topic](#comments-per-topic)
- [Coaching 2: 04/03](#coaching-2-0403)
  - [Topics to cover](#topics-to-cover-1)
  - [Comments per topic](#comments-per-topic-1)
- [Coaching 3: 11/03](#coaching-3-1103)
  - [Topics to cover](#topics-to-cover-2)
  - [Comments per topic](#comments-per-topic-2)
- [Coaching 4: 18/03](#coaching-4-1803)
  - [Topics to cover](#topics-to-cover-3)
  - [Comments per topic](#comments-per-topic-3)
- [Coaching 5: 25/03](#coaching-5-2503)
  - [Topics to cover](#topics-to-cover-4)
  - [Comments per topic](#comments-per-topic-4)
- [Coaching 6: 22/04](#coaching-6-2204)
  - [Topics to cover](#topics-to-cover-5)
  - [Comments per topic](#comments-per-topic-5)
- [Coaching 7: 29/04](#coaching-7-2904)
  - [Topics to cover](#topics-to-cover-6)
  - [Comments per topic](#comments-per-topic-6)
- [Coaching 8: XX/04](#coaching-8-xx04)
  - [Topics to cover](#topics-to-cover-7)
  - [Comments per topic](#comments-per-topic-7)
- [Coaching X: 13/05](#coaching-X-1305)
- [Coaching X: 20/05](#coaching-X-2005)
## Coaching 1: 19/02
__Theme : Analyse__ 
### Topics to cover

### Comments per topic


## Coaching 2: 04/03
__Theme : Choix Technologies + Prototype backend__
### Topics to cover

### Comments per topic


## Coaching 3: 11/03
__Theme : Prototype Frontend__
### Topics to cover

### Comments per topic


## Coaching 4: 18/03
__Theme : API__
### Topics to cover
1. API Documentation 
   https://documenter.getpostman.com/view/10766769/SzS7Rmiy?version=latest#c0580a28-18f6-4d29-a045-0decf58798a1

2. Demonstrating functional API endpoints
   - See Postman

3. Tests
   - Not yet implemented

4. API implementation with the front end
   - Not yet implemented

5. Api authentification
   - We have created a user Django. At this time, only this user can accès the API.

6. DB is set-up and operational
   - See DB diagram
   - DB is set-up on a raspberry pi and accessible to all the group-members.
   - Dummy-data is used for testing purposes

7. User stories


### Comments per topic
1. /
2. Refactor all the endpoints to avoid creating one endpoint for each request but rather create one endpoint for each major request along with detailed sub-endpoints. 
3. Not urgent but see : postman test, SoapUi, Catalogne studio,...
4. /
5. Maybe create different users for different purposes? 
6. Re-arrange diagram to have a upwards stream. Raspberry is not a long term solution, maybe use the currently available VPS's ?
7. Add api-request to corresponding steps of the detailed US. What is the price ? how is it defined ? => clarify

## Coaching 5: 25/03
__Theme : Collaboration - Equipe__
### Topics to cover
1. GitHub
2. Trello
3. Clockify
4. General group feeling
   
### Comments per topic
1. What git-workflow are we going to use? Better organise code-writing repartition? (not really since a lot of the code is written in branches and thus not visible in the analytics!) Add links to different management-tools. 
2. Implementing User-Stories, modify tags to add clarity
3. Output graphics with the work-repartition by tag
4. /

## Coaching 6: 22/04
__Theme : Fonctionalités- User Stories__
### Topics to cover 
1. From previous coachings:
    -  Huge git-wiki overhaul
    -  User-Stories implementing in Trello
    -  Clockify, graph/task 
    -  Git workflow -> can we make our own workflow based on other ones

2. Show User stories in Trello
   
3. Show Implementation
   1. User Story V.2 implementation 
      - 50% done

   2. User Story V.3 implementation 
      - 99% completed : we only need to redirect to correct page 

   3. User Story M.5 implementation 
      - not done yet

4. App is deployed on server 
    - not done yet  

5. General advancement discussion 

### Comments per topic
1. Add general priority order to User-Stories
2. /
3. 
   - Adapt User-stories to how they really are implemented
   - Correct Sign-in email bug -> backend 
4. /
5. Good discussion, better view of what to expect about the evaluation of the project. 

## Coaching 7: 29/04
__Theme : Testing__
### Topics to cover
1. Added general priority to User-stories

2. Backend testing shown and developped
   - Mostly integration tests because we are working almost entirely with the API coming from our DB.

3. Frontend testing shown and developped

4. Coverage reports for both bacckend and frontend testing.
   - Deep explanation on how it works aswell as what technologies were used for our intern testing.

### Comments per topic
1. Unit tests are extremely fast to launch and proceed. If we need to access a Database, the tests will be way slower therefore it is advised to separate both categories.
2. Important to test the results of the API. 
   - Important to test on the content and not only the 200 status requests.
   - At lmeast for the "main" ones.
3. Need to implement end-to-end tests (aka automatized tests that simulate a client going through the website via a web browser)

## Coaching 8: XX/04
__Theme : Security__
### Topics to cover

### Comments per topic

## Coaching X: 13/05
__Theme : Analysing cotation chart part 1__

1. Analyse : references US when needed and add them in the description of the project.

2. Users Stories : Ending Addtools and Findtools (back-end link).

3. Project management : smaller User stories and do graph in Clockify.

4. Back-end : users rights

5. Server : Put the application on a web server and add an installation guide.

## Coaching X: 20/05
__Theme : Analysing cotation chart part 2__

1. Front-end : do a list of all tool that are in the database and when we click on it, see the group that posses this tool.

2. Back-end : add in database the possibility to choose between per/month, per/day ... when borrowing OR delete the possibility to choose in front-end.

3. Overall : add on the wiki a file with all the versions of the software used.