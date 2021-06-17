# Sprint 2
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

## 1.
As a logged-in user, I would like to be able to create a job by filling in the required fields so that I would be able to submit it for other users to see.

**Acceptance Criteria**
* As a logged-in user I want to be able to upload images to a job so that labellers can label these images at some point in the future.
* As a logged-in user I want to be able to add a title to a job so that labellers can browse the potential labelling options by title.
* As a logged-in user I want to have jobs that I create linked to me so that there is a record of jobs that I author.
* As a logged-in user I want to be able to add a description to a job so that labellers can read more about a job and decide if they are interested.
* As a logged-in user I want to be able to add labels to a job so that labellers know what the potential labels are for a particular set of data, and can decide if they are interested.
* As a logged-in user I want to be able to discard a job that I have not yet created so that jobs that I do not want to create are not submitted and I may be returned to the home screen.
* As a logged-in user I want to be able to submit a job that I have created so that labellers can view these at some point in the future.
* As a logged-in user I want to be able to submit a job on mobile so that I have the flexibility to do it on multiple devices.

<br />

## 2.

As a logged in user, I would like to upload the images, so that they can be submitted as part of a job to be labeled in the future.

**Acceptance Criteria**
* As a logged-in user I want to be able to see some visual representation of an image I have uploaded on the screen so that I know which images I have uploaded.
* As a logged-in user I want to be able to submit images along with the job that I have created so that labellers can view these at some point in the future.

<br />

## 3.
As a logged in user, I would like to be able to add labels to the images that I have uploaded so that at some point in the future, people can check them in a radiobox-like fashion

**Acceptance Criteria**
* As a logged-in user I want to be able to add labels to a job so that labellers can view these at some point in the future as an indication of what the images should be labelled as.
* As a logged-in user I want to be able to reflect my labels as part of a list so that the submitter of the job knows what they are entering.

<br />

## 4.
As a logged in user, I would like to view a description of a job in more detail so that I can find out more about the job

**Acceptance tests**
* As a logged-in user I want to be able to view the title of a job so that I know which job I am looking at.
* As a logged-in user I want to be able to view the description of a job in more detail so that I can find out more about it.
* As a logged-in user I want to be able to accept/request a job so that I may complete it at some point in the future.
* As a logged-in user I want to be able to do all of the above on mobile so that I have the flexibility to do it on more than one device.

<br />

## 5.
As a user, I would like to be able to view a list of available jobs in the home screen so that I may view more information about the jobs as well as the jobs I may want to accept

**Acceptance Criteria**
* As a user I want to be able to navigate to the available jobs so that I may browse them.
* As a user I want to be able to view a summarised version of jobs so that I can browse them in a more condensed format.
* As a user I want to be able to click on a button on the card so that I can view more detail about a job.

<br />

## 6.
As a user who has just arrived on the website, I will be able to read about the purpose of the website as well as go to the login or signup pages, so that I can learn about the website as well as sign-up or login.

**Acceptance criteria**
* As a user I want to be able to navigate to the signup page so that I may sign up.
* As a user I want to be able to navigate to the login page so that I may log in.
* As a user I want to see a welcome page so that I can view relevant information about the website.
* As a user I want to be able to do all of the above on mobile so that I may have the flexibility of doing it on more than one device.

<br />

***

## Architecture Diagrams

### Development View

#### Component Diagram

![Component Diagram](https://drive.google.com/uc?export=view&id=1MkkPSqedNzixIHqMZQMiMsPqCig-ir9g)

### Logical View

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=1MrbxH2O8oGemLehEu8Qv4x52wnmCe8Vw)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=17Z0pOXOHB1cAi4lAkz4OzG8WXmtN3Y38)

### Process View

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1u_atuVzmDOy0MEI662lYgSqp0lpdEORS)

### Use Case Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=18MmGCOplvarJEPd7gfLLXCgNEowdEmQ6)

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

_Date:_ 7 May 2021

_Time:_ 13h00 - 14h00

_Attendees:_ 
Jiahao Huo, Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda:** 

* Showing him the things he requested:
  * multiple tabs to navigate between - "jobs to accept" and "my jobs"
  * creating a job - upload pictures and fill in label criteria
  * if there is time: the ability to accept a job
  * at the moment he values functionality over extreme robustness
* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove

**Summary**

Discussed functionality implemented

* View jobs 	
  * Liked the design
* Landing page 
  * Excellent
* If we create a job it will not show up on the view page
  * That’s fine as long as it creates
* Showing the changes in login and registration
  * Happy with progress
  * Check that email is not the PK - happy that is how you meant to do it
* Showing file upload
  * Brok
  * Fixed online
* No login and register once logged in (nav) ---FIX
* Logged in to create a job - may not create a job while not logged in

Next sprint

  * Create a job
  * Accept a job
  * Access control and correct authentication
* When people login they should be able to view their profile to see what they have accepted
* Quality assurance is a problem way down the line - it’s like a side feature
* Show corresponding labels for the correct image
* 3 tabs of jobs in a dashboard (mine, available, currently working on) --- PRIORITY
* Also need to divide job into batch - show credits on create job
* Possibly include reward
* Possibly include money
* Possibly include difficulty - can for now just be indicated by the description and assume people have common sense and will only accept the job if they know how to do it


***

### Sprint Retrospective

_Date:_ 10 May 2021

_Time:_ 10h00 - 11h00

_Attendees:_ 
James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda:** 

* what went well
* what went badly
* how to improve what went badly in the future

**Summary**

What went well

* the network manager was made to make everyone's life easier
* Good progress was made
* we gave ourselves less work this time - I think it was a doable amount for the time frame, as a result we settled into our roles a bit better
* That everyone could still ask for help and everyone was willing to help where they could
* API docs are a lifesaver

What went badly

* we merged late
* members are not vocalizing the amount of work they have left before the end of the sprint so everything is concertinad
* not merging often enough or early on enough
* considering the deadline the final final deadline
* Daily scrum became a formality instead of actually communicating
* Not committing and pushing frequently, it left a lot of functions unavailable
* Not doing the testing correctly

How to do better in future

* Daily scrum every 2 days (@ 10:00)
* Deadline by client meeting, not the tutor meeting
* Have a more back-end focused approach (so it is available)
* TDD properly

***

### Daily Scrum

**12 April 2021**


William Hill — 12/04/2021

Over the weekend, I implemented a database handler so we can test on a mock db, added GET /user tests and finalised the functionality for the post and get requests to the api. Today, I am going to help get the release ready


**14 April 2021**


Joshua Wacks(2143116) — 14/04/2021

Today I will begin reading the documentation on how to setup a standard for design elements in Vue. I am finding it difficult to complete all the tasks required and to work on the project everyday.

Je-Mé — 14/04/2021

Yesterday I attended the meetings we needed to plan our sprint and allocate the tasks, today I am writing the API documentation with William. My computer has been misbehaving as I mentioned, I finally got it fixed so currently my problem is getting everything up and running again (it should be a short term problem though)

Andrew Boyley — 14/04/2021

Yesterday I took part in our scrum meetings. Today I am going to containerize the server. I am struggling to deal with our locked down the wits network is

Luka Zatezalo — 14/04/2021

Yesterday i took part in our scrum meeetings. Today im going look how to design elements in Vue to make the slug for the create a job feature

William Hill — 14/04/2021

Yesterday we were in the scrum meetings (as everyone has son kindly said already :wink: ) and today I'm writing the API documentation with Je-Mé. I'm currently struggling with not being in control of everything to do with the project :sweat_smile:

Luka Zatezalo — 14/04/2021

just stop struggling

William Hill — 14/04/2021

Easy

James Alence — 14/04/2021

yesterday we were in the scrum meetings, today I didn't do much at all just looking up tutorials on how to make slug models for frontend

Ireton Liu — 14/04/2021

I looked into frontend file handling in vue, struggling to come up with meaningful struggles everyday

Je-Mé — 14/04/2021

Oh I was about to ask you what you meant by a meaningful struggle :joy:  imagine that being your struggle

Alex Vogt — 14/04/2021

Today I started creating the view jobs screen just struggling with the work load :joy:


**15 April 2021**


Andrew Boyley — 15/04/2021

Yesterday I made a Docker image for the server. Today I'll work on the the network manager. I'm having problems going to bed on time fml

Joshua Wacks(2143116) — 15/04/2021

Yesterday I read the documentation and some articles on global css files, I set one up and today I am just finishing off the artistic aspects to the file today.  I am struggling to decide which fonts to pick.

William Hill — 15/04/2021

Yesterday, Je-Mé and I wrote the API documentation. Today, I’ll join Andrew with the network manager

Je-Mé — 15/04/2021

Yesterday William and I wrote the API documentation and I tried to sort out our cluster access. Today I'll research the network manager stuff and shadow Andrew and William while they're sorting that out and follow up with Shun. My biggest problem right now is my computer (and of course my very unslow decent into madness as a result of it)

Ireton Liu — 15/04/2021

Today I created the "create_job" page branch for FE, I created a CreateJob.vue component under the components folder for those who are working on that, and currently trying to implement jest on my local branch.

Alex Vogt — 15/04/2021

Today I continued working on the view jobs ui and used dummy data to see what it looks like, and it's looking pretty good, still just struggling with time management

Luka Zatezalo — 15/04/2021

ireton helped me fix some github issues that i was getting for unknown reasons then starting working on the view job screen

James Alence — 15/04/2021

I didnt do much of anything today again, just took a look at the methods of reusing components of a page but committing to do my page tomorrow


**16 April 2021**


Joshua Wacks(2143116) — 16/04/2021

Yesterday I finished up the global css file and created a logo, today I'll push to repo and make sure everyone's happy with the design choices. No real struggles at the moment

Andrew Boyley — 16/04/2021

Yesterday I implemented most of the network manager. Today I will continue working on it. I'm struggling to understand Vuex

Joshua Wacks(2143116) — 16/04/2021

Is that the stuff with Vue store?

Andrew Boyley — 16/04/2021

Yeah it is but the implementation with typescript is weird

James Alence — 16/04/2021

today I made the CreateJobs screen foundation. Ireton taught me how to do testing beforehand so i could follow test driven development

Ireton Liu — 16/04/2021

Today I pushed the jest migration changes and refactored the existing tests. I've pushed these changes to create_job branch. Struggling to find time again.

Je-Mé — 16/04/2021

Yesterday I spent some time with Andrew and William while the network manager was being written. Today I didn't do much project related. My biggest problem is my still broken computer

William Hill — 16/04/2021

I also didn’t do much today, but tomorrow I’m planning on working with Andrew and working it some of the kinks in the network manager. I’m struggling to understand how the network bridges for the docker container work

Luka Zatezalo — 16/04/2021

today was not a busy day for me as well... tomorrow planning on continuing work with the viewJob

Alex Vogt — 16/04/2021


**18 April 2021**


Today I also didn't do much work but tomorrow I'm gonna try and work more on the viewjobs
James Alence — 18/04/2021


**19 April 2021**


Today (yesterday?) I worked with ireton on progress on the create job pop-up specifically the image upload box

Andrew Boyley — 19/04/2021

Today I'll integrate the network manager into the develop branch

Ireton Liu — 19/04/2021

over the weekend i worked with james for some basic file upload functionality on the frontend, have not implemented backend api

Je-Mé — 19/04/2021

Over the weekend I got my laptop set up for the project again, today I got the docker image set up

Luka Zatezalo — 19/04/2021

was a little bit slow this weekend because all the deadlines crept up on me, will catch up the work during this week because it is not so busy

Joshua Wacks(2143116) — 19/04/2021

Yes same thing, just finishing up some deadline and things have been crazy with philosophy but will be back on track tomorrow.

Alex Vogt — 19/04/2021

Yeah I also didn't get much done this weekend with all the deadlines, but tomorrow I'm gonna start on writing up the tests

William Hill — 19/04/2021

I'll hop on this and commit to working on the project again from tomorrow


**20 April 2021**


Joshua Wacks(2143116) — 20/04/2021

Today I pushed the logo and the global css file to develop. I plan to begin working on the landing page tomorrow.

Je-Mé — 20/04/2021

Today I spent some time getting the pills to work right, tomorrow I'll continue with it

Luka Zatezalo — 20/04/2021

Today i worked a little on design on the viewjob screen

William Hill — 20/04/2021

Today, Andrew and I worked on finishing the network manager, updating all the view files to use the manager and introduced request error handling in the views. Tomorrow, we plan to merge with Ireton's Jest implementation and write the tests for the manager

Ireton Liu — 20/04/2021

I didn't do much today, planning to wirte test for file upload tomorrow

Alex Vogt — 20/04/2021

Today I also didn't do much, gonna continue tomorrow

James Alence — 20/04/2021

nothing from me today, looking to get the api call ready for create job screen tommorrow

William Hill — 20/04/2021

Don't do the api call just yet, because we're going to be merging the network manager soon, and then you can just use that. In the meantime, just prep the payload that you'll be sending

James Alence — 20/04/2021

alrighty ill just get the json object ready and maybe look for something else to do

William Hill — 20/04/2021

Maybe you could look into and implement more functional tests. So instead of just checking if an element is on-screen, you ensure that the correct error messages are displayed if data validation fails and stuff like that

Andrew Boyley — 20/04/2021

Today I refactored some of Vuex. Will and I also completed the network manager for now.


**21 April 2021**


Luka Zatezalo — 21/04/2021

today i made some touch up on my viewJob page as well as a few tweaks on the side and app bar

i plan on pulling joshes code and merging the styles tomorrow

Alex Vogt — 21/04/2021

today i finished the UI for the view jobs (with dummy data) and also did wrote the tests for the UI, tomorrow I am going to look into connecting to the database and using the database data. But i feel like i might need some help from someone with that so i don't mess anything up:sweat_smile:

Je-Mé — 21/04/2021

Yesterday I did a bit of work on the labels bar and then today I realised that I need to not code first and test second so I spent some time learning how to test. Getting into test first code second is a bit of a challenge but I'm trying :joy:

Ireton Liu — 21/04/2021

today worked on a bit of testing for creating jobs, worked with andrew and willaim to merge jest integration

Andrew Boyley — 21/04/2021

I worked on merging the network manager, researched jest testing for Vuex and added code coverage badges to the repo

James Alence — 21/04/2021

today I added tests to my pages checking if a function is called after a button is clicked, next im going to do tests to check whether the error messages I recieve are correct

William Hill — 21/04/2021

Today I worked on merging the Network Manger with Andrew and Ireton and looked into using Jest to mock an api call for testing - no luck so far


**22 April 2021**


Joshua Wacks(2143116) — 22/04/2021

Today I continued work on the landing screen. I am struggling to decide on some design aspects.
Je-Mé — 22/04/2021

After yesterday's testing research, today I got some testing done for the pills component :grin: tomorrow I plan to flesh it out more and then continue on to the functionality.

Je-Mé — 22/04/2021

You wanna meet to bounce some ideas off me?

Joshua Wacks(2143116) — 22/04/2021

That's a good idea, let me gather some more options and we will do it all in one?
And if anyone wants to pair code some of the backend stuff or even functionality, please just send a message and I'll gladly join

Je-Mé — 22/04/2021

All good. When u wanna fo it?

Joshua Wacks(2143116) — 22/04/2021

Fo it?

Je-Mé — 22/04/2021

Sorry I mean do :rofl:

Joshua Wacks(2143116) — 22/04/2021

How about sometime this Saturday?

Je-Mé — 22/04/2021

Yeah sounds good. We can narrow it down closer to the time

Joshua Wacks(2143116) — 22/04/2021

Thank you!

Luka Zatezalo — 22/04/2021

cleaned up my code a bit and added a button in my page

Andrew Boyley — 22/04/2021

Today I researched into Typescript and Vuex module decorators

William Hill — 22/04/2021

Today, I did more research into using Jest to test api calls

Alex Vogt — 22/04/2021

Today I didn't do much I just did a bit of research into slugs using axios in vue.js


**23 April 2021**


James Alence — 23/04/2021

today I have been trying to do testing of error checkin on validation but im finding it hard to find solutions to my problems because it seems there are some problems specific to typescript and that makes it difficult to find the solution online

Andrew Boyley — 23/04/2021

Damn James is starting daily scrums early

Luka Zatezalo — 23/04/2021

:joy::joy:

He is the commodore for a reason

James Alence — 23/04/2021

:joy:

Joshua Wacks(2143116) — 23/04/2021

Today I met with Je-Me to run past some design aspects with her. I am continuing work on the landing page.

Ireton Liu — 23/04/2021

Today i researched and worked on testing quite extensively, testing for file upload is still in progress. struggling very much with typescript BS, absolutely hating it

Je-Mé — 23/04/2021

Today I added a bit more functionality to the pills textcomponent and met with Josh to discuss some of the design aspects. I had a bit of a weird typscript problem where it wouldn't run the server because it was upset about the typing of certain things

James Alence — 23/04/2021

problems with typescript seems to be a common theme:joy:


**26 April 2021**


William Hill — 26/04/2021

Over the weekend, I attempted to write the network tests, but I’m still having trouble getting all the different parts to work. @Andrew Boyley please can we sit together on this today? I’m sincerely regretting wanting to try typescript in the first place

Andrew Boyley — 26/04/2021

Sure

William Hill — 26/04/2021

Is 3 alright?

Luka Zatezalo — 26/04/2021

was very lazy and really didnt do much today, will continue tomorrow

Je-Mé — 26/04/2021

Over the weekend I got some bugs with my component ironed out. I tried to get more ironed out today but was unsuccessful. Tomorrow I'm hoping to get the last of my bugs sorted out

Andrew Boyley — 26/04/2021

Today I modified the vuex store to use decorators. This will make the process of making vuex modules/stores way easier and simplify the testing process

Je-Mé — 26/04/2021

Legend - thank you

James Alence — 26/04/2021

today i did tests for error checking with help from ireton, the only thing i really have left on my plate is the api call

Alex Vogt — 26/04/2021

Today I did some research into testing and nothing else really, but tomorrow I'm going to be working on the back end of my stuff

**27 April 2021**

Had a meeting to discuss if we thought we would make it to the end of the sprint with everything, given the typescript issues. Everyone had their visual stuff sorted out and the network manager was almost done so after everyone shared what they were doing we confirmed that we would finish in time. 


**28 April 2021**


Je-Mé — 28/04/2021
Oops. Yesterday our daily scrum was held online I'll record it as minutes in the when I record it

Je-Mé — 28/04/2021

@dev daily scrum

More testing no progress fingers crossed for tomorrow :rofl:

Joshua Wacks(2143116) — 28/04/2021

Making landing page responsive to mobile, getting there :slight_smile:

That is meant to be this :  ) smiling face:rofl: Always forget it automatically changes it

Andrew Boyley — 28/04/2021

Today I made the jobs model with William on the server

Luka Zatezalo — 28/04/2021

i looked into how to change the view job screen to be more of what the team wanted

William Hill — 28/04/2021

I’ll hop on this

Ireton Liu — 28/04/2021

I added more test cases to image uploading, starting to get the hang of frontend testing in general

Joshua Wacks(2143116) — 28/04/2021

Just out of interest has everything been done with mobile responsivity in mind or is that something we can focus on later?

William Hill — 28/04/2021

This should definitely be done as we go along. It is an essential requirement after all
Joshua Wacks(2143116) — 28/04/2021

Cool thank you, it normally isn't too bad, but when things get more visual it gets tricky making sure they both look good

William Hill — 28/04/2021

Most of the time it’s just media queries we need to add to handle things like sizes of containers and positioning of elements, so stuff like making sure everything is aligned
And a horizontal scroll bar is sacrilege. So we definitely need to get of that if it appears

Joshua Wacks(2143116) — 28/04/2021

yes exactly

Andrew Boyley — 28/04/2021

When dealing with vuetify, a lot of it is in the components parameters

Joshua Wacks(2143116) — 28/04/2021

Do you know how to change the component parameters using a method once we've checked the md/sm etc?

Alex Vogt — 28/04/2021

Today I looked into using css gird instead of the vuetify stuff, and if I'm being honest i didn't have much success XD. Tomorrow I'll give it another shot and also start looking at the backend stuff now that the jobs model is done

James Alence — 28/04/2021

nothing from me today, gonna push what i have tomorrow


**29 April 2021**


Alex Vogt — 29/04/2021

Today I was a bit busy so I only did a bit of research into some of the back end stuff


**30 April 2021 **


James Alence — 30/04/2021

Today i pushed my error checking tests and the associated code

Je-Mé — 30/04/2021

@dev daily scrum

Finally got the last visual thing working. I've been trying with the testing but still battling to get it to call the method within the test.

Andrew Boyley — 30/04/2021

Today I did research into mongoose schemas and models

Ireton Liu — 30/04/2021

Today i got fileuploads to show up on the UI, going to fine tune that more later on

Joshua Wacks(2143116) — 30/04/2021

Today I continued work on the landing page

James Alence — 30/04/2021

do you mean the acutal ui element showing in the screen or the actual files are shown in the upload box?

Ireton Liu — 30/04/2021

i puhsed it so you can have a look

James Alence — 30/04/2021

Cool

Luka Zatezalo — 30/04/2021

continued some work on the viewjob page


**1 May 2021**


Alex Vogt — 01/05/2021

Continued with the view jobs page

Joshua Wacks(2143116) — 03/05/2021

Finished up the landing page on desktop and mobile. Will push to the repo today and begin on tests.


**3 May 2021**


Je-Mé — 03/05/2021

I spent a lot of time preparing for our tests this week so I don't have anything to report

Luka Zatezalo — 03/05/2021

removed the carousel for implemeting the pictures and started changing it into the infinite scroll that people preferred got about half way with that

Ireton Liu — 03/05/2021

I researched into how to set up backend file handling

James Alence — 03/05/2021

nothing from me today, but still need to start getting the api call set up

William Hill — 03/05/2021

I did some more research into the mock api. I’ll get back into the swing of things once the two tests are behind us

Andrew Boyley — 03/05/2021

Same with me

Alex Vogt — 03/05/2021

same here


**4 May 2021**


Luka Zatezalo — 04/05/2021

@dev
Hi All, 

I have received a couple of queries regarding the documentation of Sprint 2, specifically the architecture diagrams. You are required to provide at least one diagram per view (Logical, Development, Process & Physical) and a use case diagram. In total you should have at least five diagrams which are maintained through each sprint. 
from rylan

Joshua Wacks(2143116) — 04/05/2021

Did not do much today, I will begin tests on the landing screen with James soon.

Luka Zatezalo — 04/05/2021

planning on continueing work a little later when im done studying for SD

Je-Mé — 04/05/2021

@dev daily scrum

Tried to trouble shoot the testing again today, nothing much came of it

Ireton Liu — 04/05/2021

Continued looking into file uploading in the backend

Andrew Boyley — 04/05/2021

Checked out cluster solutions


**5 May 2021**


James Alence — 05/05/2021

Nothing from me, gonna  help Josh with his tests some time after the fla test

William Hill — 05/05/2021

Also nothing from me just yet

Ireton Liu — 05/05/2021

got image uploading to work, kinda, i need to work with some one to finish up job uploading

Alex Vogt — 05/05/2021

Today I added the scroll to top button and it's functionality, and I also added a feature that truncates long descriptions that are really long


**6 May 2021 **


Luka Zatezalo — Yesterday at 01:42

Today I continued to work on the viewing of pictures as well as adding functionality to the tab menu from the hotbar

Je-Mé — Yesterday at 06:28

I emailed the lecturer to set up a meeting with him yesterday

Andrew Boyley — Yesterday at 21:02

Today I finished the jobs api and documented it all

William Hill — Yesterday at 23:52

Today I helped Andrew with the documentation, and helped Ireton with some issues with the image uploading and storing

Alex Vogt — Yesterday at 23:55

today i updated my UI testing and ran into an issue caused by the v-clamp i added to truncate the the description and i cant seem to figure out how to fix it. if anyone could help me firgure it out it would be very much precipitated

James Alence — Yesterday at 23:57

Added the api call to createjob


**7 May 2021**


Ireton Liu — Today at 00:10

finished image uploading on frontend and backend with the help of william and andrew

Luka Zatezalo — Today at 00:49

attempted to finish implementing infinte scrolling but it did not go well ...
if someone has any resources advice that would be greately appreciated
i saw some post on stack overflow that the v-virtual-scroll doesnt really support gird view to get the images looking nice so not sure what or how to do
