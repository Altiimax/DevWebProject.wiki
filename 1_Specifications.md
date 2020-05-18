# Specifications 

### Table of contents
  - [Context](#context)
  - [Web-application objectives](#web-application-objectives)
  - [Web-application utility](#web-application-utility)
  - [User stories](#user-stories)
    - [User types](#user-types)
    - [General User stories](#general-user-stories)
      - [Visitor (V)](#visitor-v)
      - [Member (M)](#member-m)
      - [GroupMember (GM)](#groupmember-gm)
        - [Lender (GML)](#lender-gml)
        - [Borrower (GMB)](#borrower-gmb)
      - [GroupAdmin (GA)](#groupadmin-ga)
      - [Privacy](#privacy)
      - [Other specifications](#other-specifications)
    - [Detailed User Stories](#detailed-user-stories)
        - [V.1 #P1](#v1-__#p1__)
        - [V.2 #P2](#v2-__#p2__)
        - [M.3 #P4](#m3-__#p4__)
    - [Profile Page Flow-Chart](#Profile-page-flow-chart)
  


## Context
Customer : Matthieu Michotte

The customer, would like to have a website where people could rent  or share various equipments or tools within a certain group such as :
* Gardening tools
* Electrical tools
* Mechanical tools
* Construction tools
* ...

A group can be as small as a few members of a family and as big as an entire city.

The customer wants the website to have two types of groups: 
* __public groups__ : 
  Everyone can see them and ask to join them.
  The groups are only rent-based.
* __private groups__ :
  The groups are only visible for their members. People can only join on invitation.
  The groups can be share OR rent-based.

The customer's technical requirements: 

1. The website should be as simple and intuitive as possible. (see airbnb)

2. Only private persons can be group-creators or group-members (no company or state-controlled entities are allowed).
  
3. People can only ask to join public groups that are within a certain range (km) of their own town. The range should be automatically adjusted according to the town's population density.  

4. A member can only be in 5 different public groups simultaneously. 

5. The website should only be focused on tools. (not cars, toys, ...)
   
6. Payments is not managed by the website. (maybe later)

7. A user-rating should be included (stars mandatory, comments optional)

8. A pre-made "good-conduct charter" should be available on the website for download

9. (optionnal) Paid membership that gives a certain insurance on the member's tools. 


## Web-application objectives
The objectives pursued by our web-application are : 
* Create a user-friendly application with an easy to use and intuitive interface.
* Make the renting and the borrowing of tools way simpler for particulars.
* Avoid over-consumption of materials. If my neighbor has the tools I need, why should I pay for a new one that I'll use once and then keep forever without purpose "just in case".
* Offer a real sharing experience with my neighborhood and other communities.
* Making contact with people in the same trade and also with DIY people of diverse horizons.

## Web-application utility
The web-application should facilitate contact between people who need particular tools in order to promote the sharing or rental of these tools. More people will therefore have access to tools without having to buy them. 
The web-application is also coherent with the times we live in, where over-consumption and ecology are real problems. 

<div style="page-break-after: always; visibility: hidden"> \pagebreak</div> 

## User stories

#####  User types

* __Visitor__ (V) : Person that doesn't have an account.
* __Member__ (M): Person that has an account.
* __GroupMember__ (GM) : Member that is part of one or multiple groups.
  * __Lender__ (GML)
  * __Borrower__ (GMB)
* __GroupAdmin__ (GA): GroupMember that can manage the group. 
> admin website

### General User stories
> :warning: Order of priority is defined by : "#Px" where x is a number. The lower x, the higher the priority level. 

#### Visitor (V)
1. __#P1__ As a visitor you can create an account to become member (sign-up).
   > This US is detailed at the end of this document. [go to detail](#V.1-__#P1__)
2. __#P2__ As a visitor you can search for a tool near a location you entered to find a group that contains that tool.
   > This US is detailed at the end of this document. [go to detail](#V.2-__#P2__)
3. __#P14__ As a visitor you can consult a list or a heat-map of all public groups to find a group in your area. 


 
#### Member (M)
1. __#P/__ As a memeber you can do everything a visitor can do.
2. __#P3__ As a member you can sign-in into your account to consult user-specific data.
3. __#P4__ As a member you can add tools to your toolbox to be able to share/rent them in a certain group (these tools are not visible to the public outside of a group)
   > This US is detailed at the end of this document. [go to detail](#M.3-__#P4__)
4. __#P5__ As a member you can create a new group (either public or private) to help increase the community and fullfil your needs.
5. __#P6__ As a member you can ask to join a public group to be part of the said group.
6. __#P13__ As a member you can accept or deny an invitation to join a public or private group. 



#### GroupMember (GM)
1. __#P/__ As a groupMember you can do everything a Member can do.
2. __#P7__ As a groupMember you can consult the groups you are in to have an overview of said groups.
3. __#P9__ As a groupMember you can consult the specification of a tool and contact the owner by email.
4. __#P15__ As a groupMember you can narrow the search to be more precise with multiple filters such as:
   1. A particular group 
   2. Distance from position
   3. Availability
   4. Lender's rating
   5. (Price) 
5. __#P16__ As a groupMember you can suggest a new groupMember to the GroupAdmin to help him populate the group with interested people. 

##### Lender (GML)
> Is a GroupMember that lends a tool to a borrower.
1. __#P8__ As a lender you can add one of your tools to a specific group and optionally specify :
   1. the maximum duration of the lease 
   2. extra borrow conditions 
   3. (the price/day) 
2. __#P10__ As a lender you can rate/write a review on the Borrower to help others in the making of an opinion on a borrower. 
 
##### Borrower (GMB)
> Is a GroupMember who lends a tool from a Lender. 
1. __#P10__ As a borrower you can rate/write a review on:
   1. the tool's quality
   2. the tool's state
   3. (the tools's price)
   4. the Lender

#### GroupAdmin (GA)
1. __#P/__ As a groupAdmin you can do everything a GroupMember can do.
2. __#P12__ As a groupAdmin you can accept/deny join requests from Members/GroupMembers to wisely populate the group.
3. __#P17__ As a groupAdmin you can accept/deny a GroupMember suggestion to wisely populate the group.
4. __#P18__ As a groupAdmin you can ban people from the group (under certain conditions) to prevent bad borrowers or lenders to stay in the group. 

#### Privacy
1. The website should never give the exact location of a tool but a general area. 
2. All communication should be exclusively done via the website itself (user accounts with integrated message-box) but an email should in case of a new message. (bonus)

#### Other specifications
1. The website needs to be simple and clear 
2. The website should not be polluted with companies, only private persons are allowed


### Detailed User Stories 

To retrieve data or manipulate the database, use the following API : [TOOLBOX API](https://documenter.getpostman.com/view/10766769/SzS7Rmiy?version=latest#a962091d-faa8-4de3-bca3-71fbc708f16b)

##### V.1 __#P1__ 
> _As a visitor you can create an account to become member (sign-up)._

* __As a visitor I have to click on the sign-up button.__
  * This operation brings up a popup with a form containing the following fields 
    * email adress : email (required)
    * first name : char(50) (required)
    * last name : char(30) (required)
    * birthdate : date (required)
    * alias : char(20) (required)
    * password : char (required)
    * password confirmation : char (required)
  
* __I have to complete the from__
  * If and when the "alias" field is being completed, a check should be started to :
    * check the uniqueness of the alias against all other aliases present in the "Persons" table in the database.
      * if the alias is already taken : 
        * a side-note should explain the raison 
      * else
        * /
  * When the "birthdate" field is being completed, a check should be started to :
    * check that the user is at least 18 y/o.
      * if the birthdate is not valid :
        * a side-note should explain the raison 
      * else
        * /
  * When the "email" field is being completed, a check should be started to :
    * check the validity of the email address
    * check the uniqueness of the email against all other emails present in the "Persons" table in the database. 
      * if the email is not valid :
        * a side-note should explain the raison 
      * else
        * /
  * When the "password" field is being completed, a check should be started to :
    * check that the password contains at least 8 characters.
      * if the password is not valid :
        * a side-note should explain the raison 
      * else
        * / 
  * When the "password confirmation" field is being completed, a check should be started to :
    * check that the passwords are the same
      * if the password is not valid :
        * a side-note should explain the raison 
      * else
        * / 
  
  > a check should be started at each input of the user (except on birthdate)

* __I have to click on the confirm button__
  * If all fields are valid 
    * The form should be recovered and a post request should be made to input all the data to the "Persons" table in the database. 
    * The popup-window is closed. 
    * The new member should receive a confirmation email.
    * The new member (former visitor) is immediately logged-in and is redirected to the web-site homepage.
  * else 
    * /
  
* __At any time of the process, I can abort the sing-in by clicking on the cancel button__
  * All the fields are cleared 
  * Nothing is send to the database
  * The popup-window is closed 

![mokup](./img/Sign-Up_mok.png)


##### V.2 __#P2__
> _As a visitor you can search for a tool near a location you entered to find a group that contains that tool._ 

* __As a visitor I have to complete the form at the home page__

* __I have to click on the "search" button__
  * When the search button is clicked, an API request is made to find all public groups that contain the given tool and are within range of the given location. 
  * The results of this request can be displayed in two ways :
    1. a list of all groups and their description
    2. a map with a marker for each group 

* __I can click on a group to show more details__
  * A small popup should display the following information :
    * the group's name
    * the group's location
    * the total amount of members 
    * all the tools it contains
    * A "JOIN" button (will not work if the user is a visitor!)
    -> all these items should be retrieved using the api
  
* __If I want to be able to borrow a tool, I need to become a member!__
  * See user story V.1

![mokup](./img/Home_mok.png)


##### M.3 __#P4__
> _As a member you can add tools to your toolbox to be able to share/rent them in a certain group (these tools are not visible to the public outside of a group)_

* __As a member I can add a new tool to my toolbox by clicking on the "add new tool" button on the "my tools" section in my profile page.__
  * This operation brings up a popup with a from containing the following fields 
    * Tool name : char(30) (required)
    * Tool description : text (optional)
    * Tool price : decimal(8,2) (required)
    * 5 image place holders (Minimum 1 image required)

* __I have to complete the from__
  * The price must be between 0.00 and 999999,99 
  * The user has 2 possibilities to add an image :
    * drag and drop into the popup
    * click on a "+" and search through it's system file-explorer

* __I have to click on the confirm button__
  * If all fields are valid 
    1. The "Tool name" field, the "Tool description" field and the "Tool price" field  should be recovered from the form. The "Id_Person" (PK) of the current user should also be retrieved. All this data should be sent with a post request to the "Tools" table in the database. 
    2. All the images should be send with a post request to the "ToolImages" table in the database.
    * The popup-window is closed 
    * The new tool is visible in his tool-list on the "my-tools" page.
  * else
    * /

* __At any time of the process, I can abort the process by clicking on the cancel button__
  * All the fields are cleared 
  * Nothing is send to the database
  * The popup-window is closed 

![mokup](./img/Add-Tool_mok.png)


### Profile page flow chart
> Use the zoom option of your browser to have a detailed view!

![flowchart](./img/Profile_flowchart.png)