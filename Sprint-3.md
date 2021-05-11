# Sprint 3
<br/>

[User Stories](#user-stories)

[Architecture Diagrams](#architecture-diagrams)

&nbsp; &nbsp; [Logical View](#logical-view)

&nbsp; &nbsp; &nbsp; &nbsp; [State Diagram](#state-diagram)

&nbsp; &nbsp; [Development View](#development-view)

&nbsp; &nbsp; &nbsp; &nbsp; [Component Diagram](#component-diagram)

&nbsp; &nbsp; [Physical View](#physical-view)

&nbsp; &nbsp; &nbsp; &nbsp; [Deployment Diagram](#deployment-diagram)

&nbsp; &nbsp; [Process View](#process-view)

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

### Development View

#### Component Diagram

![Component Diagram]()

### Logical View

#### State Diagram

![State Diagram]()

### Physical View

#### Deployment Diagram

![Deployment Diagram]()

### Process View

#### Sequence Diagram

![Sequence Diagram]()

### Use Case Diagram

![Use Case Diagram]()

***

## Minutes
### Sprint Planning
### Meeting With Client
_Date:_ 7 May 2021

_Time:_ 13h30-14h00

_Attendees:_

Jiahao Huo, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**

This sprint he's looking to see:
* Create a job
* Accept a job
* Access control and correct authentication
* 3 tabs of jobs in a dashboard (mine, available, currently working on) --- PRIORITY
* Show corresponding labels for the correct image
* When people login they should be able to view their profile to see what they have accepted (part of dashboard)

In the future he's be interested to see:
* Also need to divide job into batch - show credits on create job
* Quality assurance is a problem way down the line - it’s like a side feature
* Possibly include reward
* Possibly include money
* Possibly include difficulty - can for now just be indicated by the description and assume people have common sense and will only accept the job if they know how to do it


### Meeting Without Client
_Date:_ 

_Time:_ 

_Attendees:_

Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks

#### **Summary**

Particular mention was made to resolve any outstanding issues from GitHub Issues.

The User Stories identified for completion:


The Tasks identified for completion:


***

### Backlog Refinement
_Date:_ 11 May 2021

_Time:_ 12h00-13h00

_Attendees:_

Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**


* Items re-added from sprint 2 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance
  * after

#### **Summary**

* No need to edit/modify epics - they still contain all the high-level functionality
* Item re-added to backlog form Sprint 1:
  * compress/normalise images before upload
  * Be able to upload folders of images/ removed images from image uploader
  * Add labels to job and view job labels
* New items added to the backlog:
  * Refactor all networking to use the Manager
  * Add back functionality to viewJobs
  * Display job reward
  * Back end token management
  * Front-end session management
  * Display correct nav items based on user state
  * View a single image + details in a job
  * Display message if no available jobs
  * Divide a job into batches
  * Add a token in-game currency
  * Able to earn reward
  * Fulfil a job
  * Include job/batch difficulty rating - ML/heuristic
  * Use tokens to buy already-labelled datasets
  * Create user rating/job feedback
* Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
  * compress/normalize images before upload
  * Add back functionality to viewJobs (maybe)
  * Be able to upload folders of images/ removed images from imageuploader
  * Add labels to job and view job labels
  * Display job reward
  * Accept a job
  * Add a dashboard
  * Back end token management
  * Front-end session management
  * Display correct nav items based on user state
  * View a single image + details in a job
  * Divide a job into batches
  * Add a token in-game currency
  * View the status of jobs that I posted
  * Able to earn reward
  * ADD A DARK MODE
  * Include control data in uploaded data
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
  * Fulfil a job
  * Include job/batch difficulty rating - ML/heuristic
  * Use tokens to buy already-labelled datasets
  * Create user rating/job feedback
* Tasks after re-prioritisation:
  * Refactor all networking to use the Manager
* Bugs after re-prioritisation:
  * Display message if no available jobs
  * Fix ts types
  * Change password rules to use RE



***

### Sprint Review

_Date:_ 

_Time:_ 

_Attendees:_ 
Jiahao Huo, Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda:** 

* Showing him the things he requested:
  * 
* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove

**Summary**

Discussed functionality implemented



Next sprint



***

### Sprint Retrospective

_Date:_ 

_Time:_ 

_Attendees:_ 
James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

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
