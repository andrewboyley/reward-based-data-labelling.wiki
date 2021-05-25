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



***

## Architecture Diagrams

In case of not loading: https://drive.google.com/drive/folders/1ZNXHAE-M8M-LAW-yTv0uapi6nhVDO8Cn?usp=sharing

### Development View

#### Component Diagram
![Component Diagram](https://drive.google.com/uc?export=view&id=1HQ4By4cUQt70a-Pf0ozjNsLhMUcZbpP_)

### Logical View

#### Class Diagram

![Class Diagram](https://drive.google.com/uc?export=view&id=138GauVOlmU1NXv8NAc6oPzdRA4slVSFk)

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=1lx4DlVGJc8DXQ20yf99N9649GkAV5M4P)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=1_P0cv8O3BetG2Vb-pMU10cZC2QxA_sca)

### Process View

#### Activity Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1Ud2_Tbu6CX_bVJhugnks1-wTJcmQnnd9)

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1zBSFLpgFmMUY-aO0J65grW3wq4AFwvdD)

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

_Date:_ 

_Time:_ 

_Attendees:_ 

**Agenda:** 

* Showing him the things he requested:

* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove

**Summary**

Discussed functionality implemented

* Showing him the things he requested:

* Anything he wants to change

* Anything new he wants to add

* Anything he wants to remove

Next sprint


Not priority (but would be nice)


***

### Sprint Retrospective

_Date:_ 

_Time:_ 

_Attendees:_ 

**Agenda:** 

* what went well
* what went badly
* how to improve what went badly in the future

**Summary**

What went well


What went badly

How to do better in future


***

### Daily Scrum
