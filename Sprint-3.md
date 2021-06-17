# Sprint 3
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

As a developer, I want to be able to store the images efficiently so that storage space in the backend won’t fill up as quickly.

**Acceptance Criteria**

* As a developer I want to be able to scale down the dimensions of the image if they are exceeding a limit so that I do not clutter my database with unnecessarily large images.
* As a developer I want to be able to compress the images if the file size exceeds a limit so that I do not clutter my database with unnecessarily large images.


# 2.

As a user I want to be able to upload folders and delete images so that uploading multiple images is easier and I can remove images I don’t want.

**Acceptance Criteria**

* As a user I want to be able to upload a folder and display all the images in it as elements on the screen so that I may see what I uploaded and may have the flexibility to upload a whole folder
* As a user I want to be able to remove the image artifacts from my screen if I do not want to upload them so that they are not submitted along with those that may remain

# 3.

As a logged in user I would like to see which labels are options for a particular labeling job so that I can access whether or not I am capable of completing it.

**Acceptance criteria**

* As a logged in user I want to be able to view labels that are part of a particular job so that I may see if I am interested in labelling it
* As a logged in user I want the labels that are part of a particular job I am viewing to be the directly pulled in from the database so that I may see the labels as they are in the database

# 4.

As a user I would like to know what my reward is for labelling a particular batch of images so that I can decide if it is worth my while

**Acceptance criteria**

* As a user I want to be able to view the reward for a particular job so that I may see if I am interested in labelling it
* As a user I would like the uploader of a particular job to be have field to add a reward amount on create job so that I may view it on view job

# 5.

As a logged-in user, I would like to be able to accept a job from a grid so that I will be able to complete the job

**Acceptance Criteria**
* As a logged-in user I want to be accept a job using a button so that I may have it reserved for doing at some later date

# 6.

As a logged in user, I want to be able to see a dashboard of a preview list of my jobs (that I uploaded), jobs I can accept (available jobs), and jobs I have accepted so that I can quickly view the statuses of and access various job types.

As a logged out user, I want to be able to see a dashboard of available jobs so that I can see potential labelling opportunities.

**Acceptance criteria**

* As a logged in user I want to be able to view a list preview of jobs I uploaded so that I may have a record of what I uploaded
* As a logged in user I want to be able to view a list preview of jobs I can accept so that I may have easy access to them
* As a logged in user I want to be able to view a list preview of jobs have accepted so that I may have easy access to them
* As a logged out user I want to be able to view a of available jobs so that I can see potential labelling opportunities
* As a user I want to be able to do all of the above so that I may have the flexibility to do it on more than one device

# 7.

As a developer, I want the backend to be able to generate session tokens so that I can make network requests which are unique to a specific account

**Acceptance Criteria**
* As a developer I want an API endpoint that can return a JWT so that there is authentication on the site

# 8.

As a user, I would like the app to know when I’m logged in so that I can see content unique to my account

**Acceptance Criteria**

* As a user I want a cookie is saved so that the session can be shown
* As a user I want an internal store (the vueX store) to store session information so that my token (JWT) can be attached to the relevant requests and allow me to access functionality restricted to logged in users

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
_Date:_ 10 May 2021

_Time:_ 12h00-13h00

_Attendees:_

Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks

#### **Summary**

Particular mention was made to resolve any outstanding issues from GitHub Issues.

The User Stories identified for completion:
* Front-end session management
* Back end token management
* Add a dashboard
* Display job reward
* Add labels to job and view job labels
* Be able to upload folders of images/ removed images from imageuploader
* Add back functionality to viewJobs
* compress/normalize images before upload

The Tasks identified for completion:
* Refactor all networking to use the Manager

The Bugs identified for completion:
* Display message if no available jobs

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
* Item re-added to backlog form Sprint 2:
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

_Date:_ 21 May 2021

_Time:_ 13h00-13h30

_Attendees:_ 
Jiahao Huo, Alex Vogt, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda:** 

* Showing him the things he requested:
  * Create a job - Compression introduce, adding labels, labelers and reward field
  * Accept a job
  * Access control and correct authentication
* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove

**Summary**

Discussed functionality implemented

* Showing him the things he requested:
  * Create a job - Compression introduce, adding labels, labelers and reward field (looks good)
  * Accept a job (looks good)
  * Dashboard to represent the above (Looks good - thinks it would be difficult on mobile)
  * Access control and correct authentication (Would like a more complete demonstration next time)
* Anything he wants to change
  * Tabs instead of a split screen
  * Possibly have a swipe system to move from job to job on mobile
  * On an accepted job hide the accept job button
  * when you are logged in you shouldn't see login and register anymore - maybe just logout
* Anything new he wants to add
  * Preview of the images (pill top left)
  * An option for giving up a job
  * Accept job when logged out should direct to the login page
  * As users accept jobs, we update the number of people who can still accept jobs
* Anything he wants to remove

Presentation notes for next time

* show of like 50 images and uploading in batches
* log in as multiple users to showcase the job acceptance

Next sprint
* State management
* Actual labelling
* Interface with image - checkbox fashion
* Light up if not chosen

Not priority (but would be nice)
* Ability to edit your own posted jobs
* changing from split screen to tabs to make the cards bigger (Two columns of jobs)
  * On mobile swipe system

***

### Sprint Retrospective

_Date:_ 24 May 2021

_Time:_ 10h00-10h30

_Attendees:_ 
James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks, Alex Vogt

**Agenda:** 

* what went well
* what went badly
* how to improve what went badly in the future

**Summary**

What went well
* learnt a lot about auth
* everyone seems to have made good progress this scrum
* Daily Scrum in-person meetings (they kept me feeling in touch with the whole project)
* The new sprint deadline being the friday
* Working together and helping one another
* decent communication
* nothing felt too rushed

What went badly
* Tests
* Large workload

How to do better in future
* could vocalize what we need to have done by the end of the sprint more in the daily scrum meetings still
* smaller workload

***

### Daily Scrum
Joshua Wacks(2143116) — 03/05/2021

Finished up the landing page on desktop and mobile. Will push to the repo today and begin on tests.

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

Andrew Boyley — 04/05/202

Checked out cluster solutions

James Alence — 05/05/2021

Nothing from me, gonna  help Josh with his tests some time after the fla test

William Hill — 05/05/2021

Also nothing from me just yet

Ireton Liu — 05/05/2021

got image uploading to work, kinda, i need to work with some one to finish up job uploading

Alex Vogt — 05/05/2021

Today I added the scroll to top button and it's functionality, and I also added a feature that truncates long descriptions that are really long

Luka Zatezalo — 06/05/2021

Today I continued to work on the viewing of pictures as well as adding functionality to the tab menu from the hotbar

Je-Mé — 06/05/2021

I emailed the lecturer to set up a meeting with him yesterday

Andrew Boyley — 06/05/2021

Today I finished the jobs api and documented it all

William Hill — 06/05/2021

Today I helped Andrew with the documentation, and helped Ireton with some issues with the image uploading and storing

Alex Vogt — 06/05/2021

today i updated my UI testing and ran into an issue caused by the v-clamp i added to truncate the the description and i cant seem to figure out how to fix it. if anyone could help me firgure it out it would be very much precipitated

James Alence — 06/05/2021

Added the api call to createjob

Ireton Liu — 07/05/2021

finished image uploading on frontend and backend with the help of william and andrew

Luka Zatezalo — 07/05/2021

attempted to finish implementing infinte scrolling but it did not go well ...
if someone has any resources advice that would be greately appreciated
i saw some post on stack overflow that the v-virtual-scroll doesnt really support gird view to get the images looking nice so not sure what or how to do

James Alence — 09/05/2021

started some architecture diagrams. So far I've made  a sequence diagram and a deployment diagram. I'm not sure if we're expected to make one of each type of diagram. If not should probably just make a few class diagrams for the last few

William Hill — 09/05/2021

For this sprint, we need one diagram per view. You’ve done the Process and Physical views
I’m happy to do the other two views tomorrow

Today*

Please just upload them to the google drive

Luka Zatezalo — 09/05/2021

today ireton and alex helped me with some things on my page as well as calling the api to get the pictures from the backend

James Alence — 09/05/2021

will do

I've added a subfolder "architecture diagrams" in the diagrams folder

Je-Mé — 09/05/2021

Thank you James. I think a good way to go is to save the draw.io files and the PNGs on the drive, that way we can change them should they need changing

James Alence — 09/05/2021

drawio accepts png's as existing diagrams that can be edited, so im not sure if drawio files are neccesary

Je-Mé — 09/05/2021

Oh alright, in that case nevermind :joy:

Luka Zatezalo — 09/05/2021

make the api call to populate the slug and implemented lazy loading

Je-Mé — 11/05/2021

@dev we need to start with this again

Yesterday we were all meeting online to sort out our presentation for sprint 2 - I will include those as meeting minutes when I add these to the week 3 wiki

William Hill — 11/05/2021

We’re only starting the in-person meeting tomorrow right?

And we’re meeting for the backlog and sprint planning later today

Je-Mé — 11/05/2021

Well yesterday kinda was an in-person meeting

Je-Mé — 11/05/2021

Yes so we can consider that minutes for daily scrum today too

William Hill — 11/05/2021

Okay cool

Joshua Wacks(2143116) — 11/05/2021

Did we not have a meeting now at 12?

Je-Mé — 11/05/2021

Yeah I thought so too

William Hill — 12/05/2021

Guys, are we doing the daily scrum call today?

Je-Mé — 12/05/2021

Thought so? Didn't we say it was at 10?

William Hill — 12/05/2021

Today, I will update the file naming and url scheme. And I have also agreed to help James find his way around the network manager

Joshua Wacks(2143116) — 12/05/2021

Today, I will clone from the server side repo. I may need help from someone to understand Docker and some other things.

James Alence — 12/05/2021

Today, I will meet up with William to understand the network manager

Andrew Boyley — 12/05/2021

I'll tackle the JWT process and flesh out the architecture needed between the frontend and the server

Je-Mé — 12/05/2021

Didn't do much yesterday, I'll help William with the file naming and Url scheme later today

Ireton Liu — 12/05/2021

I will get started and try finish folder uploading

Luka Zatezalo — 12/05/2021

I'm gonna start refactoring my code

Alex Vogt — 12/05/2021

Didnt do anything yesterday, today im gonna fix my testing from my previous sprint

William Hill — 13/05/2021

Yesterday, Je-Mé and I redid the file naming scheme. Today I'm going to address the closing CreateJob form issue

Ireton Liu — 13/05/2021

yesterday i finished folder uploading and delete image before upload, today i will work with andrew on jwt authentication

Luka Zatezalo — 13/05/2021

Yesterday i was looking in how breakpoints work in vue to get a more dynamic picture layout

Joshua Wacks(2143116) — 13/05/2021

If you need any help with that by the way just shout, especially with the testing

Je-Mé — 13/05/2021

Yesterday I fixed the naming with William and today I started writing some tests for my tasks

Alex Vogt — 14/05/2021

Today I started fixing my tests from last sprint and they are passing but there are still errors somehow so I'm gonna try and fix that tomorrow

James Alence — 14/05/2021

nothing from me today, will start refactoring tomorrow

Joshua Wacks(2143116) — 14/05/2021

Do we have a daily scrum meeting this morning?

Alex Vogt — 14/05/2021

thats what i thought

Luka Zatezalo — 14/05/2021

i believe so

Andrew Boyley — 14/05/2021

Yesterday, Ireton and I generated the JWTs and today, we'll have the middleware to authenticate the API ready

Joshua Wacks(2143116) — 14/05/2021

Yesterday I finished learning about the backend, today I will write functions for the aggregation of images

Je-Mé — 14/05/2021

Yesterday I started writing the tests for my code, I'm continuing with that today - I'm hoping to have it done today and start with writing my actual code on the weekend

Luka Zatezalo — 14/05/2021

Yesterday was refactoring my code but didnt get very far hopefully will be done by today

Alex Vogt — 14/05/2021

yesterday i did the test fixes and added the error message for when there are no jobs available and today im just gonna fix some error that popped p in the test

William Hill — 14/05/2021

Damn, sorry I missed the call guys, my appointment ran over :see_no_evil:

Luka Zatezalo — 14/05/2021

dont worry william we forgive you

William Hill — 14/05/2021

But yesterday I fixed the createJob form not closing and today I’m going to get started with the dashboard

James Alence — 14/05/2021

today I created the job.api, job module and the associated tests. Gonna start refactoring next

Luka Zatezalo — 15/05/2021

Today i finished refactoring the viewJob page

James Alence — 15/05/2021

spent today debugging to no avail.

Ireton Liu — 17/05/2021

Are we meeting in person today?

Je-Mé — 17/05/2021

That was the plan yes
is the plan*

Andrew Boyley — 17/05/2021

Loadshedding has me today

Je-Mé — 17/05/2021

Would you like to move it to a different time?

Andrew Boyley — 17/05/2021

Not really. I'll just send my messages through. I've got a ton of other work

Je-Mé — 17/05/2021

Cool

Joshua Wacks(2143116) — 17/05/2021

I worked on accepting a job, today I will change the model to add users to the job and not the other way around

William Hill — 17/05/2021

I didn't do much over the weekend for the project, today I'm going to start working on getting some visuals up and running

Luka Zatezalo — 17/05/2021

Over the weekend I refactored my code

Je-Mé — 17/05/2021

On weekend I started writing the background code so that I can check that against my tests from last week today I'm gonna do some documentation and fixed a few problems I found with the documentation

Andrew Boyley — 17/05/2021

Today I researched the differences between using JWT and session IDs

Andrew Boyley — 18/05/2021

Today I implemented the auth middleware so that we can protect endpoints with a JWT

Je-Mé — 18/05/2021

Spent some time fixing the tests today

Alex Vogt — 18/05/2021

Today I started working on the grid stuff

William Hill — 19/05/2021

I’ll be there in a minute

Joshua Wacks(2143116) — 19/05/2021

Today I will make the API call to accept a job

William Hill — 19/05/2021

Today, I will continue working on the dashboard

Luka Zatezalo — 19/05/2021

Today i will work on adjusting and fixing the app bar

James Alence — 19/05/2021

Today i will attempt to fix the job api

Je-Mé — 19/05/2021

Today I am threading my tests functionality and frontend stuff together to make sure they all work together

Ireton Liu — 19/05/2021

Will work on image compression, file type checking and size limitation

Andrew Boyley — 19/05/2021

Today I worked on the frontend state management of auth

James Alence — 19/05/2021

finished refactoring for createjob and viewJob calls, gonna see if i can finish the image uploader calls tonight

Alex Vogt — 19/05/2021

Today I worked on the back button

William Hill — 20/05/2021

Yesterday I got most of the dashboard working, all that still needs to be done is connecting it to the right api calls, which is what I'm doing today with Josh. And then testing :frowning:

Ireton Liu — 20/05/2021

yesterday i got some basic file compression, file type checking and select files for upload working

James Alence — Yesterday at 00:23

today I finished refactoring

William Hill — Yesterday at 01:16

Yesterday*
Yesterday, I worked with Josh to add endpoints to get different job categories (authored, available, accepted) and updated my dashboard lists to display the correct jobs. And I also modified the List Jobs page to take in props such that it will display all jobs of a specific category (or just all jobs, in the case of a logged out user - hacky solution to figure this out, will need to change to user state).

Luka Zatezalo — Yesterday at 12:56

@dev  something came up and i really gotta go, im sorry, hopefully ill be back before the meeting is over
again  really sorry

Je-Mé — Yesterday at 12:57

Should be fine, we'll just let the client know you had a personal matter to attend to

Luka Zatezalo — Yesterday at 12:58

thank you

Je-Mé — Yesterday at 21:52

Got last if the looks sorted of my code, testing still needed, merged and presented to client
