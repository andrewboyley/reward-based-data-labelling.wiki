# Sprint 8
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
As a user I would like to see my user name on the app bar at all times so that I know which account I am using.


**Acceptance criteria:**
* Given that I am a user, when I am logged in then I will see my username on the app bar.
* Given that I am a user, when I am logged out then I will not see my username on the app bar.

# 2.
As a user I would like to see the logo when in dark mode so that it is clearly visible.


Acceptance criteria:
* Given that I am a user, when I switch to dark mode then the logo will change to one different to the one on light mode.
* Given that I am a user, when I switch themes then the logo will have a compatible look to the rest of the page. 

# 3.
As a user, when I get a form validation error I would like to get a useful error message rather than a symbolic error so that I can better understand what is wrong.

Acceptance criteria: 
* given I am using a form, when a form validation error is triggered, then an error message appears
* given I am a user, when I interact with forms on the site, then I find the error messages aesthetically similar


# 4.
As a user I would like to be warned that the data is not the desired standard when .csv is exported before the job is done so that confusion about data reliability is avoided.


Acceptance criteria: 
* Given I am an author, when “export .csv” is clicked before the job is done then a warning message appears.
* Given I am an author, when “export .csv” is clicked after the job is done, no warning message appears.

# 5.
As a user I would like to see my name more easily on the leader board so that I can see how I compare to everyone else.


Acceptance criteria: 
* Given I have progress on a job, when I view the leader board then my name will be highlighted.
* Given I do not have progress on a job, when I view the leader board then no name will be highlighted.

# 6.
As a user, when I switch to mobile view I would like the formatting to be convenient so that navigation is easier on mobile.

Acceptance criteria: 
* Given that I am in desktop view, then the following are changed, when I change to mobile view:
  * Cards are resized
  * Progress bars are resized
  * Login and register buttons are added to burger menu


***

## Architecture Diagrams

In case of not loading: https://drive.google.com/drive/folders/1ZNXHAE-M8M-LAW-yTv0uapi6nhVDO8Cn?usp=sharing

### Development View

#### Component Diagram

![Component Diagram](https://drive.google.com/uc?export=view&id=1Yk-d2DvtAH2gJrOt8CCCFUUVWZPkn3z7)

### Logical View

#### Class Diagram

![Class Diagram](https://drive.google.com/uc?export=view&id=12gqg_Fv3CxUhARbQOOSQI-Lnu7VfuRuq)

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=17-JjzYl6zXot5tHO3ZXNXDahoKXQoXmR)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=1_rCCTQTGCRs3vuJaorO-5YAB-QmtnSWw)

### Process View

#### Activity Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1TPlVfR_llDN4a_K0bSFwoxYcOlVtheoL)

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1nrhKnM48gWlJz7UBZjxmIr9VnK86cUd3)

### Use Case Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1N1YLdldjttC32XqAR0Ae81y-1B9M-4lk)

***

## Minutes
### Sprint Planning
### Meeting With Client
_Date:_ 12 October 2021

_Time:_ 11h30-12h00

_Attendees:_

Jiahao Huo, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Alex Vogt, Andrew Boyley, Luka Zatezalo

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**
This sprint he's looking to see:
* polish stuff like:
  * making sure the dashboard tabs display properly on mobile
  * Cap on num jobs - based on above
  * Add completed tab

In the future he's be interested to see:
* The app is basically done, anything new we do now would be user requested


### Meeting Without Client
_Date:_ 18 October 2021

_Time:_ 18h00-20h00

_Attendees:_

James Alence, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks, Alex Vogt

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks


#### **Summary**

The User Stories identified for completion:
* Add user's name on the navigation bar
  * Move the dark/light button into the navigation bar on mobile
  * Move the hello user message to the top of the navigation bar rather than in the leaderboard on the side
* Make logo dark mode compatible
  * make the logo dark mode compatible
* Add form consistency
* Warning message when .csv is exported before job is done
* Current user's name highlight on the leaderboard
  * Highlight the user that is logged in on the leaderboard
Improved mobile responsiveness
* Resize cards
* Resize progress bars
* Login and Register buttons added to burger menu


***


### Backlog Refinement
_Date:_ 1 Oct 2021

_Time:_ 21h00-21h30

_Attendees:_

Alex Vogt, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks, Luka Zatezalo

Agenda
* Items re-added from sprint 4 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance

***Summary***



***

### Sprint Review

_Date:_ 11 October 2021

_Time:_ 13h00-13h30

_Attendees:_ 

Alex Vogt, James Alence, William Hill, Je-Mé Kruger-Baartjes, Ireton Liu, Luka Zatezalo, Jiahao Huo, Joshua Wacks, Andrew Boyley

**Agenda:** 

* Showing him the things he requested
* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove


**Summary**

* Showing him the things he requested
  * better mobile responsiveness
  * moving the user greeting to a better place - likes the placement
  * progress bar delay
* Anything he wants to change
  * none
* Anything new he wants to add
  * (non-critical) password recovery
* Anything he wants to remove
  * None


***

### Sprint Retrospective

_Date:_ 12 October 2021

_Time:_ 11h00-11h30

_Attendees:_ 

Alex Vogt, William Hill, Je-Mé Kruger-Baartjes, Luka Zatezalo, Ireton Liu, Andrew Boyley, Joshua Wacks, James Alence

**Agenda:** 

* what went well
* what went badly
* how to improve what went badly in the future

**Summary**
What went well
* even though we were all busy we still managed to get our various tasks done
* there has always been an ability to ask for help if needed
* over time we started getting a better idea of how much work we can realistically do in a sprint
* the workload was pretty decent. This was helped by the fact that we designed the systems well and in a modular manner from the beginning

What went badly
* we dropped the ball a bit on communication
* keeping track of deadline

What we should improve in future
* none, I think we did well all things considered


***

### Daily Scrum

