# Sprint 6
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


# 2.


# 3.


# 4.


# 5.


# 6.


# 7.



***

## Architecture Diagrams

In case of not loading: https://drive.google.com/drive/folders/1ZNXHAE-M8M-LAW-yTv0uapi6nhVDO8Cn?usp=sharing

### Development View

#### Component Diagram
![Component Diagram](https://drive.google.com/uc?export=view&id=1mfD7vMOIGVUBgH5XYiqoYLStmznqfmXe)

### Logical View

#### Class Diagram

![Class Diagram](https://drive.google.com/uc?export=view&id=1HxPRt1oVdAxVJrCcOh93emJnSzUV-xDC)

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=1Xpz7b-pliy2qCBX2xVF2doDSSRUM1UPc)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=1n7xjEiPqrxGi1DHmJmm02Yn0hoevweZk)

### Process View

#### Activity Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1Rh4Tnu8J6NmXM4UvwYzT-P73x8U84Eyu)

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1wa2xI0ievtCkr65PFi3HrALo6Cy2M259)

### Use Case Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1OIheknChm2DltJQDx323zLQn_LmnqoAa)

***

## Minutes
### Sprint Planning
### Meeting With Client
_Date:_ 6 September 2021

_Time:_ 12h30-13h00

_Attendees:_

Jiahao Huo, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Alex Vogt, Andrew Boyley, Luka Zatezalo

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**

This sprint he's looking to see:
* Returning images to poster
* Letting the user know that the batch is about to expire
* Giving rewards to the person
* Reward accumulator on top of screen

In the future he's be interested to see:
* Basic quality assurance
* Have a certain amount of labellers per image for it to be “valid” then
* Choose label with highest amount of choices
* Average the amounts


### Meeting Without Client
_Date:_ 9 September 2021

_Time:_ 10h00-11h00

_Attendees:_

James Alence, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks, Alex Vogt

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks


#### **Summary**

The User Stories identified for completion:
* Labeller should see progress completed of batch
  * Labeller should see progress completed of batch
  * Author should see total progress complete
* Quit job/batch confirmation dialogue
* Inform the user of how much time they have remaining
* Tabs instead of a split screen
  * Create tabs on the dashboard
  * Separate the jobs into different tabs
* Add username + total reward section
  * Make a query to add the completed job to the total reward amount
  * Keep track of a user's rewards
  * Add a visual element to display the total rewards
* Export labelled jobs to csv
  * Create the csv file
  * Download button on front-end
* Author able to see label assigned to each image - viewjob screen
  * Select image label mode as the actual label
* Leaderboard system based on total rewards accumulated
  * Derive the total reward on a request-based basis
  * Retrieve an ordered list of users with their rewards

***


### Backlog Refinement
_Date:_ 17 August 2021

_Time:_ 18h00-19h00

_Attendees:_

Alex Vogt, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks, Luka Zatezalo

Agenda
* Items re-added from sprint 4 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance

***Summary***
No need to edit/modify epics - they still contain all the high-level functionality
Item re-added to backlog form Sprint 5:
* Labeller should see progress completed of batch
New items added to the backlog:
* Different strategies for choosing final label
* Quit job/batch confirmation dialogue
* Inform the user of how much time they have remaining
* Add username + total reward section
* Export labelled jobs to csv
* Author able to see label assigned to each image - viewjob screen
* Leaderboard system based on total rewards accumulated
* Labelled images clickable - see labelling distribution
Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
* Labeller should see progress completed of batch
* Quit job/batch confirmation dialogue
* Inform the user of how much time they have remaining
* Tabs instead of a split screen
* Add username + total reward section
* Export labelled jobs to csv
* Author able to see label assigned to each image - viewjob screen
* Leaderboard system based on total rewards accumulated
* Labelled images clickable - see labelling distribution
* Different strategies for choosing final label
* Implement Mongo Change Streams
* Include control data in uploaded data
* Possibly have a swipe system to move from job to job on mobile
* ADD A DARK MODE
* Ability to update profile
* Ability to signup/login with google/github account
* Ability to signup/login with google/github account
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
* Add race condition to accepting jobs
* Notify user that have received reward

Tasks after re-prioritisation:
* None

Bugs after re-prioritisation:
* Change password rules to use RE



***

### Sprint Review

_Date:_ 6 September 2021

_Time:_ 12h00-12h30

_Attendees:_ 

Alex Vogt, James Alence, Andrew Boyley, William Hill, Je-Mé Kruger-Baartjes, Ireton Liu, Luka Zatezalo, Jiahao Huo, Joshua Wacks

**Agenda:** 

* Showing him the things he requested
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

_Date:_ 7 September 2021

_Time:_ 10h00-10h30

_Attendees:_ 

Alex Vogt, William Hill, Je-Mé Kruger-Baartjes, Luka Zatezalo, Ireton Liu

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



