# Sprint 2
<br/>

Table of contents

[Use Cases](#use-cases)

Use Case Diagram

Minutes

&nbsp; Sprint Planning

&nbsp; Backlog Refinement

&nbsp; Sprint Review

&nbsp; Sprint Retrospective

&nbsp; Daily Scrum


***


## Use Cases

***

## Use Case Diagram

* 
***

## Minutes
### Sprint Planning
### Meeting With Client
_Date:_ 9 April 2021

_Time:_ 13h30-14h00

_Attendees:_

Jiahao Huo, Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**

This sprint he's looking to see
* multiple tabs to navigate between - "jobs to accept" and "my jobs"
* creating a job - upload pictures and fill in label criteria
* if there is time: the ability to accept a job
* at the moment he values functionality over extreme robustness

In the future he's be interested to see
* if you're logged in on one tab and you open a new tab you are logged in there too
* if you lose internet connectivity or you stop halfway through a labelling session you don't have to start all over again you can pick up where you left off


### Meeting Without Client
_Date:_ 13 April 2021

_Time:_ 18h00-19h30

_Attendees:_

Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks

#### **Summary**

Particular mention was made to resolve any outstanding issues from GitHub Issues.

The User Stories identified for completion:
* Develop a 'create a job' screen
  * Create the Job slug vue page
  * Add forms to the page
  * Submit job to API
  * Create collections in database
  * Create API endpoint
  * Add a discard button
* Be able to upload images as part of a job
  * Create image upload API endpoint
  * Compress/normalize images to some standard client side
  * Create image upload form
* Be able to upload labels (to use as tags at a later date)
  * Add the label text box
  * Add vuetify pills for each label inside the text box
* Create a view job screen
  * Create the view job slug
  * Fetch data from API to populate slug
  * Add buttons to accept job
  * Add button/ui element to go back
  * Lazy load images from API
  * Create image fetch API endpoint
* Create a list of jobs in summary/card form
  * Create the job card slug
  * Create list layout for job cards
  * Fetch job from API
  * Add to top button to list layout
* Add a landing page
  * Add about text
  * Add buttons to login or go to profile if logged in
  * Add concept art

The Tasks identified for completion:
* Set up MEVN stack on Lamp
* Create a network manager module
* Write API documentation
* Containerise server
* Migrate to jest for front-end testing
* Use a naming convention

***

### Backlog Refinement
### Sprint Review
### Sprint Retrospective
### Daily Scrum