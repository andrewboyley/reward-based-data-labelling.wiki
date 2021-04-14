# Sprint 2
<br/>

[User Stories](#user-stories)

[Use Case Diagram](#use-case-diagram)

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

## 1.
As a logged-in user, I would like to be able to create a job by filling in the required fields so that I would be able to submit it for other users to see.

**Acceptance Criteria**
* Have a field to upload a collection of images
* Be able to add a title to the job
* Be able to have the job linked to my user
* Be able to add a description to the job
* Have a button to submit my job once I am done filling out the info
* Have a section where I can add labels to my data
* Have a button that discards the job and takes me out of the create job screen
* Must be mobile responsive

<br />

## 2.

As a user, I would like to upload the images, so that they can be submitted as part of a job to be labeled in the future.

**Acceptance Criteria**
* Have an area where uploaded files are reflected.
* Be able to upload files by selecting files/folder.
* Have a button that shows the file explorer where files can be selected.
* Reflect the images as part of the job once uploaded.
* Be able to remove uploaded images.

<br />

## 3.
As a user, I would like to be able to add labels to the images that I have uploaded so that at some point in the future, people can check them in a radiobox-like fashion

**Acceptance Criteria**
* Have a field that allows you to add labels
* Have a button that submits that label
* The label is reflected as part of a list once added (pills)
* The user should be able to submit a label by pressing enter
* The labels should be contained within the components data as an array

<br />

## 4.
As a logged in user I would like to view a description of a job in more detail so that I can find out more about the job

**Acceptance tests**
* Job title present
* Description of job present
* Possible labels to label the images shown(?)
* Options to accept/request the job available
* Option to go back to job list present
* The page is mobile responsive

<br />

## 5.
As a user I would like to be able to view a list of available, accepted and posted  jobs in the home screen so that I may view more information about the jobs as well as the jobs I have accepted and and the jobs I may want to accept

**Acceptance Criteria**
* Have navigation between available, accepted and posted jobs
* Card views containing summarized  job details present to show the user
* Users should be able to click on cards to view cards in greater detail

<br />

## 6.
As a user who has just entered the page i will be able to see about the website as well as go to the login or signup page so that i can learn about the website as well as sign-up or login.

**Acceptance criteria**
* Be able to go to the sign-up page
* Be able to go the the login page
* See a nice welcome page filled with the relevant information about the website.
* The page is mobile responsive

<br />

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

Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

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
_Date:_ 13 April 2021

_Time:_ 9h00-10h30

_Attendees:_

Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**


* Items readded from sprint 1 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance
  * before
  * after

#### **Summary**

* No need to edit/modify epics - they still contain all the high-level functionality
* Item re-added to backlog form Sprint 1:
  * Set up MEVN stack on Lamp
  * Have content that can only be viewed by logged in users
* New items added to the backlog:
  * Relook at sprint 1 - make sure can handle pass/fail cases (BUG)
  * Fix ts types (BUG)
  * Use a naming convention (BUG)
  * Add visual hints to sign up page for failed data validation
  * Migrate to jest for front-end testing
  * Change password rules to use RE
  * Link sessions across tabs/pages
  * When labelling, have real-time updates to DB
  * Add support for offline functionality
  * Create a job
  * Accept a job
  * View Jobs
  * Create a lanning zone
  * Add home page (with a dashboard)
  * View the jobs that I posted
  * Have tabs to navigate the site internally
* Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
  * Create a UI element standard
  * Develop a 'create a job' screen
  * Be able to upload images as part of a job
  * Be able to upload labels (to use as tags at a later date)
  * Create a view job screen
  * Create a list of jobs in summary/card form
  * Add a landing page
  * View the status of jobs that I posted
  * Add a Homepage (with a dashboard)
  * Accept a job
  * ADD A DARK MODE
  * Include control data in uploaded data
  * Ability to update profile
  * Have the ability to view the page on mobile devices (responsive)
  * Have content that can only be viewed by logged in users
  * Ability to signup/login with google/github account
  * Reset Forgotten Password
  * Have tabs to navigate the site internally
  * Add authentication (like JWT)
  * Have ability to browse as guest
  * Link sessions across tabs/pages
  * When labelling, have real-time updates to DB
  * Add support for offline functionality
  * Stay logged in
* Tasks after re-prioritisation:
  * Set up MEVN stack on Lamp
  * Migrate to jest for front-end testing
  * Containerise server
  * Write API documentation
* Bugs after re-prioritisation:
  * Use naming convention
  * Fix ts types
  * Add visual hints to sign-up
  * Change password rules to use RE
  * Fix front-end error handling


***

### Sprint Review
### Sprint Retrospective
### Daily Scrum