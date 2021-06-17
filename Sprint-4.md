# Sprint 4
<br/>

[User Stories](#user-stories)

[Architecture Diagrams](#architecture-diagrams)

&nbsp; &nbsp; [Logical View](#logical-view)

&nbsp; &nbsp; &nbsp; &nbsp; [Class Diagram](#class-diagram)

&nbsp; &nbsp; &nbsp; &nbsp; [State Diagram](#state-diagram)

&nbsp; &nbsp; [Development View](#development-view)

&nbsp; &nbsp; &nbsp; &nbsp; [Component Diagram](#component-diagram)

&nbsp; &nbsp; [Physical View](#physical-view)

&nbsp; &nbsp; &nbsp; &nbsp; [Deployment Diagram](#deployment-diagram)

&nbsp; &nbsp; [Process View](#process-view)

&nbsp; &nbsp; &nbsp; &nbsp; [Activity Diagram](#activity-diagram)

&nbsp; &nbsp; &nbsp; &nbsp; [Sequence Diagram](#sequence-diagram)

&nbsp; &nbsp; [Use Case Diagram](#use-case-diagram)

[Minutes](#minutes)

&nbsp; [Sprint Planning](#sprint-planning)

&nbsp; &nbsp; &nbsp; &nbsp; [Meeting With Client](#meeting-with-client)

&nbsp; &nbsp; &nbsp; &nbsp; [Meeting Without Client](#meeting-without-client)

&nbsp; [Backlog Refinement](#backlog-refinement)

&nbsp; [Sprint Review](#sprint-review)

&nbsp; [Sprint Retrospective](#sprint-retrospective)

&nbsp; [Daily Scrum](#daily-scrum)


***

## User Stories

# 1.

As a logged in user, I would like to use my JWT to make authenticated requests for my data so that I can perform different actions and access this data securely.

**Acceptance Criteria**
* As a logged in user I want a token to be added to all my requests so that I may access content restricted without it.
* As a logged out user I want to be redirected to a login page if I try to access restricted pages while logged out so that I may login
* As a logged in user I want my token to be removed from requests so that someone else may not access my content using that token

# 2.

As a logged out user, I would like to retrieve a JWT from the server so that I can access my personal content and perform authenticated actions.

**Acceptance Criteria**

* As a logged out user I want a JWT to be passed around rather than my user ID so that I can interact with the system securely
* As a logged out user I want the ability to translate a JWT to a user ID so that I can interact with the system securely
* As a logged out user I want my JWT to be verifiable so that I can interact with the system securely
* As a logged out user I want be able to issue a JWT so that I can interact with the system securely

# 3.

As a user, I want only the relevant navigation menu items to be displayed to me so that I am not able to perform actions for which I am not authorised (and be unnecessarily redirected).

**Acceptance Criteria**

* As a logged out user the sign up and log in buttons must be visible so that I can login or signup
* As a logged in user the sign up and log in buttons must not be visible so that I do not get unnecessary error messages when clicking on functionality I should not be able to access
* As a logged out user the logout button must not be visible so that I do not get unnecessary error messages when clicking on functionality I should not be able to access
* As a logged in user the logout button must be visible so that I can logout
* As a logged out user the create job button not must be visible so that I cannot create a job that is associated with no account
* As a logged in user the create job button must be visible so that I create a job that is associated with my account

# 4.

As a user I would like to know if there are still slots available for accepting a job so that jobs don’t get overfilled.

**Acceptance Criteria**
* As a user I would like the system to keep track of how many people have signed up for a job so that it can know when the job is full
* As a user I would not like to be able to accept a job that is full so that jobs do not get over full

# 5.

As a user, I would like the accept button to be hidden for a job if I have already accepted/created it so that I don’t have superfluous components on my screen.

**Acceptance Criteria**

* As a user I would not like to be able to see the accept button on a job when I have already accepted it so that I don't get errors trying to access functionality I should not be able to access
* As a user I would not like to be able to see the accept button on a job when I was the creator of a job so that I don't get errors trying to access functionality I should not be able to access

***

## Architecture Diagrams

In case of not loading: https://drive.google.com/drive/folders/1ZNXHAE-M8M-LAW-yTv0uapi6nhVDO8Cn?usp=sharing

### Development View

#### Component Diagram
![Component Diagram](https://drive.google.com/uc?export=view&id=1Z-yFfkjtfarO-3t_OAkb2vkCLQPTsDmB)

### Logical View

#### Class Diagram

![Class Diagram](https://drive.google.com/uc?export=view&id=1i-PyDYgeDuKcYopBTLxI7ROrBzpEvwI-)

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=1Fv_KjHVcnvtTDLc2wr_wkZ4YCHUqGb5S)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=1_P0cv8O3BetG2Vb-pMU10cZC2QxA_sca)

### Process View

#### Activity Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1gIkd02IwtCLU-1K6SpI89BZxAefkWgxJ)

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1wa2xI0ievtCkr65PFi3HrALo6Cy2M259)

### Use Case Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1u1FPCRX6P75e3X1mtZJAI5cJD7GvgejL)

***

## Minutes
### Sprint Planning
### Meeting With Client
_Date:_ 21 May 2021

_Time:_ 13h30-14h00

_Attendees:_

Jiahao Huo, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**

This sprint he's looking to see:
* State management
* Associate actions with a specific user
* Actual labelling
  * Interface with image - checkbox fashion
  * Light up if not chosen

In the future he's be interested to see:
* Giving up a job
* Tabs instead of a split screen
* Possibly have a swipe system to move from job to job on mobile


### Meeting Without Client
_Date:_ 25 April 2021

_Time:_ 18h00-19h00

_Attendees:_

James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks

#### **Summary**

Particular mention was made to resolve any outstanding issues from GitHub Issues.

The User Stories identified for completion:
* Display correct nav items based on user state
  * When logged in, have ability to logout (linked to auth)
* Refactor job model to include item aggregation
* Create a mock API
  * Mock httpClient
  * Mock each api module
* Create a mock of the vuex store
  * Mock user module
  * Mock job module 
* Implement front end authentication
* Implement back end authentication
* On an accepted/authored job hide the accept job button
* Associate created jobs with current user
* As users accept jobs, we update the number of people who can still accept jobs

The Tasks identified for completion:
* Robust testing

***

### Backlog Refinement

_Date:_ 25 May 2021

_Time:_ 12h00-13h00

_Attendees:_

Alex Vogt, James Alence, Andrew Boyley, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Items re-added from sprint 3 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance
  * after

#### **Summary**

* No need to edit/modify epics - they still contain all the high-level functionality
* Item re-added to backlog form Sprint 3:
  * Display correct nav items based on user state
  * Refactor job model to include item aggregation
* New items added to the backlog:
  * Tabs instead of a split screen
  * Possibly have a swipe system to move from job to job on mobile
  * On an accepted job hide the accept job button
  * Preview of the images (pill top left)
  * Label Job
  * An option for giving up a job
  * Accept job when logged out should direct to the login page
  * As users accept jobs, we update the number of people who can still accept jobs
* Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
  * Display correct nav items based on user state
  * Refactor job model to include item aggregation
  * Implement front end authentication
  * Implement back end authentication
  * Associate created jobs with current user
  * As users accept jobs, we update the number of people who can still accept jobs
  * On an accepted/authored job hide the accept job button
  * Assign labels to images
  * Add ability to start/continue/exit a job
  * Indicate unlabelled images to user (in a job)
  * An option for giving up a job
  * Implement Mongo Change Streams
  * Accept job when logged out should direct to the login page
  * Track percentage of a job completed
  * Ability to edit your own posted jobs
  * View a single image + details in a job
  * Include control data in uploaded data
  * Tabs instead of a split screen
  * Divide a job into batches
  * Preview of the images (pill top left)
  * Add a token in-game currency
  * View the status of jobs that I posted
  * Possibly have a swipe system to move from job to job on mobile
  * Able to earn reward
  * ADD A DARK MODE
  * Ability to update profile
  * Have the ability to view the page on mobile devices (responsive)
  * Have content that can only be viewed by logged in users
  * Ability to signup/login with google/github account
  * Reset Forgotten Password
  * Have tabs to navigate the site internally
  * Have ability to browse as guest
  * Link sessions across tabs/pages
  * When labelling, have real-time updates to DB
  * Add support for offline functionality
  * Stay logged in
  * Be able to search for jobs
  * Add job expiration dates
  * Add filter section to home dashboard
  * Include job/batch difficulty rating - ML/heuristic
  * Use tokens to buy already-labelled datasets
  * Create user rating/job feedback
  * View past jobs 
* Tasks after re-prioritisation:
  * None
* Bugs after re-prioritisation:
  * TESTING!!
  * Fix ts types
  * Change password rules to use RE

***

### Sprint Review

_Date:_ 4 June 2021

_Time:_ 13h00-13h30

_Attendees:_ 

Alex Vogt, James Alence, Andrew Boyley, William Hill, Je-Mé Kruger-Baartjes, Ireton Liu, Luka Zatezalo, Jiahao Huo

**Agenda:** 

* Showing him the things he requested
* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove

**Summary**

Discussed functionality implemented

* Showing him the things he requested:
  * Authentication
  * Uploading many (like 50) images
  * Accept button not visible when a job cannot be accepted by the logged in user
  * Login and Register no longer visible when logged in
* Anything he wants to change
  * Make plus button create job so that its easier to know what it does
  * Should not have unavailable jobs in the available job column --bug
* Anything new he wants to add
  * Nothing on the current screens
* Anything he wants to remove
  * Nothing on the current screens

Next sprint
* Labelling

Not priority (but would be nice)
* Tabs instead of split screen
* Make plus button create job so that its easier to know what it does

***

### Sprint Retrospective

_Date:_ 7 June 2021

_Time:_ 10h00-10h30

_Attendees:_ 

Alex Vogt, James Alence, Andrew Boyley, William Hill, Je-Mé Kruger-Baartjes, Ireton Liu, Luka Zatezalo, Joshua Wacks

**Agenda:** 

* what went well
* what went badly
* how to improve what went badly in the future

**Summary**

What went well
* we completed the right amount of content for the marking for the fourth sprint in a row
* we all pull together at the end to make sure that we get things sorted (even if it was going a bit awry before)
* Seeing our project come to life
* Set a good amount of work for this sprint
* Setup a peer coding type thing as at this stage it's hard to understand everyone else's code while trying to implement new things
* Worked together to get testing up to par
* How conservative we were with our scope this sprint.

What went badly
* I think work for the sprint started a bit late (but I understand why so I don't have a real problem)
* We weren't very clear about who would be testing what until quite late in the game
* Not a lot of time for SD
* That we still left quite a bit till the last minute (not sure what else we could have done though)
* Because we left it till the last minute, communication plummeted
* How disorganized we were with time management in terms of this sprint and other assignments
* Confusion around who was doing what

How to do better in future
* don't think there's much, maybe just asking more questions sooner
* being more vocal on what tests need to be done far in advance to deadline
* communication could still be improved between peoples code that depended on other peoples work


***

### Daily Scrum

Today we were marked and had meetings in preparation for the upcoming sprint

Luka Zatezalo — 25/05/2021

@dev is it okay with everyone if we start the sprint planning a little earlier like 5 pm ?

Je-Mé — 25/05/2021

That might be a bit difficult for me - it's chore time at my house

Luka Zatezalo — 25/05/2021

if it is at 6 i might have to leave a little early if it goes on to long

Je-Mé — 25/05/2021

when do you need to leave?

Luka Zatezalo — 25/05/2021

okay nevermind

itll actually be fine

6 is perfect for me:sweat_smile:

Joshua Wacks(2143116) — 25/05/2021

I am busy from 5-6pm this evening

Je-Mé — 25/05/2021

Okay I think this resolved itself then :joy:

Je-Mé — 25/05/2021

Today we had a meeting to determine the tasks we need to do and assign them to people - 
now that we all have tasks from tomorrow we can do a proper daily scrum

Je-Mé — 26/05/2021

@dev since we decided not to do the in person meeting today, we need to scrum today via text

Ireton Liu — 27/05/2021

in person meeting today ?

Je-Mé — 27/05/2021

Well usually it's mon, wed, fri

Ireton Liu — 27/05/2021

ah okay

Je-Mé — 27/05/2021

Both yesterday and today I was working on my hide accept button and my reduce remaining labellers tasks. I have left the hide accept button for now because it relies on the ID of the user and it's going to need to be redone once the token stuff is working, the other one is on its way though. I'm having a bit of a problem with selective rendering (something I need to do for both tasks). I've narrowed it down to the render happening before the async job module stuff is called in the mounted section and my selective rendering depending on that stuff called in the function. I'm not sure if there is a way around that but I'll keep looking.

James Alence — 27/05/2021

today I was busy with other work, tomorrow I will start looking into creating the mock store

Luka Zatezalo — 27/05/2021

today i also really didnt get much done

Joshua Wacks(2143116) — 28/05/2021

I have been very busy with CGV, but will begin with job aggregation soon

William Hill — 28/05/2021

I haven't really been able to get much done up till now - cgv is quite demanding. As soon as 
the beta is done, I will crank SD

Luka Zatezalo — 28/05/2021

been busy with other projects and tests so SD work has been slow planning on catching up soon

Je-Mé — 28/05/2021

Yesterday I was struggling on my problem of selectively displaying things due to the order of the calls. In the meeting today I received some suggestions that I will try and implement today

Ireton Liu — 28/05/2021
^

Alex Vogt — 28/05/2021

i didnt do anything as i was not sure what  my tasks were, but they were clarified in the meeting today, and today i will get started on my work

James Alence — 29/05/2021

Nothing from me today will try get stuff done soon

Luka Zatezalo — 29/05/2021

^

Joshua Wacks(2143116) — 31/05/2021

@dev Did we have a meeting today?

Today I will look into getting my item aggregation done

William Hill — 31/05/2021

Still nothing much for me, I have been working on ideas for implementing the mock API and I'm pretty sure I'm on the right track. Currently struggling with time management and getting all the projects done on time

Ireton Liu — 31/05/2021

same with me here

Je-Mé — 31/05/2021

I have improved the coverage of the jobs tests and have found a way to hide a particular job based on criteria from the job. I think I'll change it to just having the accept button hidden and still leave the job viewable so that they don't disappear into the aether

James Alence — 31/05/2021

same with me

Luka Zatezalo — 31/05/2021

sorry i didnt come i slept through my alarm :sweat: , havent done much yet but will continue working on testing tomorrow

Je-Mé — 31/05/2021

All good. I know you guys have all been hitting your other subjects hard

Alex Vogt — 31/05/2021

today i will continue with the testing today, i started yesterday on the tests and they going 
pretty okay

Je-Mé — 31/05/2021

Has your coverage improved

William Hill — 02/06/2021

@dev Let's all agree to have all the bugs and functionality working for the Sprint Review on 
Friday. We should aim to be done by tomorrow evening so we can merge and handle any errors that crop up. If you have done your functionality, then please focus on your tests. We need an 80% coverage overall by Monday

Andrew Boyley — 02/06/2021

Today, Ireton and I worked on resolving the Vuex bugs regarding the auth

Je-Mé — 02/06/2021

How far away do you think we are from refactoring the code to fit the new changes

Andrew Boyley — 02/06/2021

Planning on doing it tomorrow

Je-Mé — 02/06/2021

Perfect

James Alence — 02/06/2021

Worked on tests for login today and used it to try mock the vue store

Joshua Wacks(2143116) — 02/06/2021

Today I fixed up the image aggregation , I just need someone to help me add the right API call to use the image aggregation

Je-Mé — 02/06/2021

Today I tried to improve the test coverage in create job and unfortunately did not succeed

Ireton Liu — 02/06/2021

Today i worked with andrew to fix some bugs with auth, i also fixed my coverage  on imageuploader

James Alence — 02/06/2021

got the store tests working now

Ireton Liu — 02/06/2021

Ah shit, we made some changes to how the store is implemented to get the Auth stuff working

Luka Zatezalo — 02/06/2021

:rofl:

Ireton Liu — 03/06/2021

Can we work through it over the weekend together after things are finalised @James Alence

James Alence — 03/06/2021

no problem, shouldnt be too bad

Luka Zatezalo — 03/06/2021

Started working on tests for the app bar then got hit with the shed :rofl:

So will have to continue that tomorrow

Luka Zatezalo — 03/06/2021

planning on continuing some testing with james and try finish my user story

William Hill — 03/06/2021

Yesterday, I id quite a bit of research into mocking apis. Today, I'm going to try and 
implement some of that

Joshua Wacks(2143116) — 03/06/2021

Today, I will create a call to get images by imageID

Je-Mé — 03/06/2021

Yesterday I was trying to figure out how the store works so that I can implement my task in a less hacky way, I'm going to try and meet with James later to sort that out
