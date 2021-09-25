# Sprint 5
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
As a logged out user, if I try and accept a job I should be redirected to the login page so that I can authenticate myself before accessing retracted content and functionality.


**Acceptance Criteria**
* Given I am a logged out user, when I try to accept a job, then I would like to be redirected to the login page
* Given I am a logged in user, when I try to accept a job, then I am allowed to and am not redirected to the login page

# 2.
As a logged in user I would like to see the progress of the job I am doing while I am doing it, I would also like to see the progress of the jobs I have created


**Acceptance Criteria**
* Given I am a logged in user, when I am completing a job, then I would like to see the progress of that job
* Given I am a logged in user, when I have created a job, then I would like to see the progress of that job

# 3.
As a user I would like to be able to navigate the labelling functionality such that I can continue a job I have accepted or exit a job I want to continue later.


**Acceptance Criteria**
* Given a continue button, when it is clicked then the user should be able to continue labelling his accepted job.
* Given a quit job button, when it is clicked then the user should leave the labelling screen.

# 4.
As a labeller I would like the labels I enter to save when I move to the next image so that I can label all of the images, on different devices or at different times.


**Acceptance Criteria**
* Given I am a labeller, when I select a label for an image, then the selected label will be highlighted
* Given I am a labeller, when I select the next button, then the labels are saved
* Given I am a labeller, when I select the previous button, then the labels are saved
* Given I am a labeller, when I encounter an image I already have saved labels for, then those labels appear selected already

# 5.
As a labeller, I want to accept only a portion of the job, so I can complete it more quickly and in reasonable time.


**Acceptance Criteria**
* Given I am a labeller, when I accept a job, then I only get a smaller portion (batch) to complete
* Given I am a labeller, when I select the finish button, then I can elect to accept another batch in the same job, if one exists, or just complete the batch and accept no new batches
* Given I am a labeller, when I elect to just finish a job without accepting a new batch, that job is still available for me to accept on the home page, should it still be available to me

# 6.
As a job author, I want the accepted batch to have an expiry time so that a particular labelling batch does not become stagnant, which would result in the job not being able to be completed.


**Acceptance Criteria**
* Given I am the job author, when I accept a batch, then the expiry time should be a fixed period of time into the future
* Given I am the job labeller, when when the expiry time is reached, then I should automatically give up the job

# 7.
As a user I want to click a button to quit a job so that I will not be able to label that job anymore and my labels should be removed from that job.


**Acceptance Criteria**
* Given a quit job button, when it is clicked I would like to be removed from the job, then I can no longer access that batch's labelling functionality.
* Given a quit job button, when it is clicked, then I would like my labels to be removed from that batch.

# 8.
As a labeller I would like to have an interface where so that I can assign labels to images and it can be saved


**Acceptance Criteria**
* given I am a labeller, when the submit button is clicked, then if I have labelled all the images, all my labels are saved and I may elect to accept a new batch
* given I am a labeller, when the next image button is clicked, then I see the next image I need to label
* given I am a labeller, when the previous image button is clicked, then I see the previous image I have labelled (or still need to label)
* given I am a labeller, when the possible labels appear on the screen, then I may select them to label the images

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

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1_JkKiFzujeAxHi-ecW0D-0FH8FYuIGdK)

***

## Minutes
### Sprint Planning
### Meeting With Client
_Date:_ 6 August 2021

_Time:_ 13h30-14h00

_Attendees:_

Jiahao Huo, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks, Alex Vogt, Andrew Boyley, Luka Zatezalo

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**

This sprint he's looking to see:
* Separate labelling page
* Pagination/batching?

In the future he's be interested to see:
* Batching might be more robust - more people can then work on the job, make workload more manageable + more appealing
* Maybe offline support - do later
* View of which jobs are done in sections for poster(progress bar) and in physical jobs for the doers of the job 
* Recommended number of labellers later down the line


### Meeting Without Client
_Date:_ 18 August 2021

_Time:_ 10h00-11h30

_Attendees:_

James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks, Alex Vogt

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks


#### **Summary**

The User Stories identified for completion:
* Divide a job into batches
  * Modify DB to include batch numbers
* Assign labels to images
  * Have an appropriate interface
  * Modify DB so that each labeller can assign own label to an image
  * Have a "finish" button per batch - can't change labels afterwards
  * When "finish", only allow if all images are labelled
* An option for giving up a job/batch
  * User can stop a job
  * Delete labels related to it from DB
* Add a batch expiry time
  * Adding a constant-period expiry time when a user accepts a job
  * On expiry, user gives up batch, and batch is added to the pool again
  * Inform the user of how much time they have remaining
* Accept a batch
  * Make a new collection managing acceptance of jobs and batches
  * When accept a job, randomly assigned a batch
  * When finished a batch, option to accept a another batch
  * If user does not continue accepting batches, can accept job again from available pool
* Save current image label when move to next item
  * When move to next image, write the current image's label to the DB
* Add ability to start/continue/exit a job
  * If accepted a job, when view that job, go to labelling page
* Track percentage of a job completed
 * Labeller should see progress completed of batch
 * Author should see total progress complete
* Accept job when logged out should direct to the login page


***


### Backlog Refinement

_Date_: 17 August 2021

_Time_: 18h00-19h00

_Attendees_:
Alex Vogt, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks, Luka Zatezalo

**Agenda**

Items re-added from sprint 4 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance
after

**Summary**

No need to edit/modify epics - they still contain all the high-level functionality
Item re-added to backlog form Sprint 4:
* Refactor job model to include item aggregation
New items added to the backlog:
* Save current image label when move to next item
* Different strategies for choosing final label
* Add race condition to accepting jobs
Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
* Refactor job model to include item aggregation
* Divide a job into batches
* Assign labels to images
* Save current image label when move to next item
* Add ability to start/continue/exit a job
* Track percentage of a job completed
* Indicate unlabelled images to user (in a job)
* Accept job when logged out should direct to the login page
* An option for giving up a job
* Ability to edit your own posted jobs
* Different strategies for choosing final label
* Implement Mongo Change Streams
* View a single image + details in a job
* Include control data in uploaded data
* Tabs instead of a split screen
* Preview of the images (pill top left)
* Add a token in-game currency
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
* Add race condition to accepting jobs

Tasks after re-prioritisation:
* None

Bugs after re-prioritisation:
* Fix ts types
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
  * divide a job into batches
  * assign labels to images
  * giving up a job/batch + expiry of a batch
  * accept a batch
  * save current image label on move to next image
* Anything he wants to change
  * there should be a dialogue when giving up a job
  * possibly make the expiry time longer (although not urgent)
* Anything new he wants to add
  * showing a cumulative reward count somewhere
* Anything he wants to remove
  * none

Next sprint
* Returning images to poster
* Timer on thing
* Giving rewards to the person
* Reward accumulator on top of screen

Not priority (but would be nice)
* Basic quality assurance
* Have a certain amount of labellers per image for it to be “valid” then
  * Choose label with highest amount of choices
  * Average the amounts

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
* communication at the beginning of the sprint - daily scrums were meaningful
* the way multiple people combined to get certain functions done
* we chose the appropriate amount of work for the sprint - nothing was too rushed and it didn't feel slow either
* everyone could still give and receive help
* people are starting to get a good idea on how the frontend and backend work together and are able to work on both

What went badly
* communication towards the end of the sprint - miscommunication caused issues and duplication of work
* leaving testing to the end
* We don't always tell each other where the stuff we have completed can be found (branch, name of files etc)

How to do better in future
* everyone needs to test their own code
* consistent communication and appearance at meetings 
* in future in the daily scrums, don't just say what you've done but also where you have done it so that others know where to find work that they need to use in their own work
* using communication channels


***

### Daily Scrum
William Hill — 16/08/2021

I didn't do much this weekend, today I'm going to sketch out the expiry system.

Luka Zatezalo — 16/08/2021

me too

didnt do much this weekend but will start from today

James Alence — 16/08/2021

havent done anything since friday. today I'm going to add total batches to jobs in database 
and test that and  what i did last week. Today I'm also going to look for more to contribute to

Je-Mé — 16/08/2021

On the weekend I started with testing after mapping out what the screen would look like and today I am going to get the tests functional, with the intention of making the screen tomorrow. No real problems just yet, I'm all good

Joshua Wacks(2143116) — 16/08/2021

Today I am going to plan out how I will implement accepting a batch.

Ireton Liu — 16/08/2021

Started with making the batch collection over the weekend, gonna continue with it today

Andrew Boyley — 17/08/2021

I set up the environment on another system today

Joshua Wacks(2143116) — 17/08/2021

I have not much done work on the stuff yet but I will get started shortly

Je-Mé — 17/08/2021

Yesterday I wrote tests for the UI and made the UI, I also write a function that captured label 
selection input as well as the test for that. I'm going to be expanding more on the screen and testing today

James Alence — 18/08/2021

i guess no live meeting today? :joy:

Luka Zatezalo — 18/08/2021

:rofl:

William Hill — 18/08/2021

Today, James, Luka, and I are going to work on the "giving up a job" functionality

Ireton Liu — 18/08/2021

Have not done much since monday

Vogt, Alex — 18/08/2021

havent done much yet but im going to start today

James Alence — 18/08/2021

since monday I have only started familiarizing myself with the database code. Today I will 
work with Luka and William on implementing some basic functions

Je-Mé — 18/08/2021

Lost track of time a little bit :joy:

Je-Mé — 18/08/2021

I haven't done anything new since this report. But today I'm hoping to expand the UI so it 
looks different on different screen sizes

Je-Mé — 20/08/2021

Yesterday I was trying to make sure that I did tests for the places where I changed code in existing pages so that I don't mess up our code Coverage. Today I am going to continue with those tests because I didn't quite finish

William Hill — 20/08/2021

Yesterday, Josh and I modified accepting jobs to account for batches. Today, we are going to continue with that

Joshua Wacks(2143116) — 20/08/2021

William and I have completed the accepting a batch backend work, today I will adjust some logic on the front-end

Je-Mé — 20/08/2021

@dev we need to make a concerted effort to do this every day please, I know it's difficult to get back into, I forgot yesterday too but I don't want something small and silly like this to affect our marks

Ireton Liu — 20/08/2021

Have not done much yesterday, will start with implementing the frontend over the weekend
James Alence — 20/08/2021

didnt do anything yesterday or today, gonna do all the testing next

Luka Zatezalo — 20/08/2021

didnt really do much today either will continue work tomorrow

Joshua Wacks(2143116) — 23/08/2021

Can u hear me?

William Hill — 23/08/2021

I didn't do anything over the weekend. I don't think I'm going to be able to do much today 
either, but I'm still continuing with the expiry times

Luka Zatezalo — 23/08/2021

My project wasn't working so didn't end up getting much done

Je-Mé — 23/08/2021

On friday and over the weekend I fixed the tests for all the places where I changes or added code and got that coverage up to 100% today I am planning to pull the real data from the batching through, as up to this point I have been using dummy data, and adjusting the tests accordingly for that

Joshua Wacks(2143116) — 23/08/2021

Today I am going to get the local mongo database working. Over the weekend I finished the work on the accepting a batch for the back end.

Andrew Boyley — 23/08/2021

Today, I am going to implement the MongoDB collection skeleton on the backend

James Alence — 23/08/2021

Today I'm gonna be continuing with testing

Vogt, Alex — 23/08/2021

Today I am going to go through the back end and get started on the progress stuff

Ireton Liu — 23/08/2021

Today I'm going to start unit testing the batches

Ireton Liu — 24/08/2021

Today I continued working on unit testing the batches

Joshua Wacks(2143116) — 25/08/2021

Hey guys, I won't be able to make the meeting today. But I am going to start writing tests for 
the functions I wrote.

William Hill — 25/08/2021

Yesterday, @Luka Zatezalo  and I fixed how available and accepted jobs were being found 
(for the dashboard etc.), and also implemented accepting a job initially (that doesn't follow on from a previous batch). Today, we are going to work on giving up a batch

Je-Mé — 25/08/2021

Yesterday I started trying to get the data to pull through to the labelling page correctly, I ran 
into a few issues but I'm still working on it

Joshua Wacks(2143116) — 25/08/2021

If you run into problems, give me a shout I have some free time

Je-Mé — 25/08/2021

I will thank you

Luka Zatezalo — 25/08/2021

Will and I worked on deleting labels from batches, and removing the user from the job

Je-Mé — 25/08/2021

@dev don't forget daily scrum

Ireton Liu — 25/08/2021

Still working on unit testing the batches

Ireton Liu — 26/08/2021

Added a few more tests yesterday, and got some more coverage. Haven't done anything 
today

Andrew Boyley — 26/08/2021

Met with Will to discuss the frontend and backend functions needed for labelling

Joshua Wacks(2143116) — 26/08/2021

Finished setting up the local db

William Hill — 26/08/2021

As Andrew said above. We also realised we would need to implement methods to actually 
retrieve an entire batch, including image information.

Je-Mé — 26/08/2021

Didn't do much today will hop onto some more stuff tomorrow

@James Alence @Vogt, Alex @Luka Zatezalo daily scrum

Luka Zatezalo — 26/08/2021

worked a little on the front end of removing jobs but didnt do much as i was catching up 
other work i was behind

James Alence — 26/08/2021

didnt do anything today, just catching up with the course work iv been neglecting:yum:

Vogt, Alex — 26/08/2021

I have been having pc issues and have been spending all day trying to sort that out, but 
hopefully I'll get it sorted by tomorrow morning but  not I have managed to set up on a different pc so I'll be able to continue tomorrow morning either way

Joshua Wacks(2143116) — 27/08/2021

@dev Is there a scrum meeting today?

Je-Mé — 27/08/2021

yes

Je-Mé — 27/08/2021

I think so?

Have you guys sorted out your tut times?

Joshua Wacks(2143116) — 27/08/2021

For AAA?

Joshua Wacks(2143116) — 27/08/2021

Today I am going to continue testing and work with @Je-Mé on getting the images

Luka Zatezalo — 27/08/2021

today i am planning on finishing the implementation for giving up a job on the front end

Je-Mé — 27/08/2021

So this morning I was investigating how tot get the images for the batches and possibly the implementation of a next unlabelled image(which becomes trivial after images are gotten), if I can get some of that done today that would be helpful but it may stretch into the weekend
I realise @Ireton Liu and @Andrew Boyley didn't hear about the soft deadline set for sunday to have the functionality finished and doing testing until the deadline so I'm just putting it here so they know

Je-Mé — 27/08/2021

@dev daily scrum

Ireton Liu — 27/08/2021

I have not done much yesterday and today, planning on finishing the frontend over the weekend

James Alence — 27/08/2021

havent done anything today

Vogt, Alex — 28/08/2021

Today I didn't do much as I had family commitments but tomorrow I'm going to need some 
help with the back end stuff as I haven't really worked with it and I have ran into some trouble

Luka Zatezalo — 29/08/2021

i worked on the front end delete job today

Andrew Boyley — 31/08/2021

Today I worked on implementing an endpoint to update/add a label to an item in a batch

Je-Mé — 31/08/2021

Today I made the label page responsive and added a finish button

Ireton Liu — 31/08/2021

I will implement the accept next batch functionality tonight

not sure if it's already done but i amended the changes i made to the accept batch/job calls 
cause by the confusion

William Hill — 31/08/2021

We have already implemented a findNext function and endpoint for this. And there is also an 
addLabeller endpoint and function for the batches. So it should just be a sequence of api 
calls on your part

Today, I fixed up some of the logic for when the Accept button is displayed. I'm going to work with Je-Mé now to implement the logic for when the label button should be displayed. And then I'm also going to add the finishing touches to the expiry time

James Alence — 01/09/2021
today I tried to help alex with his batch progess and I wasnt very helpful :sweat_smile:

wont be able to make it to daily scrum tomorrow because i will be at the doctor

Luka Zatezalo — 01/09/2021

today i didnt do much, was finish work for other courses, will pick it up again tomorrow

Je-Mé — 01/09/2021

So last night Will and I sorted out getting the correct images for labelling and getting the data 
we'd need about batches, today I need to fix the sizing of the image so that it's square

Luka Zatezalo — 01/09/2021

merged with je-me and william, now i will want to test my work just to make sure it works 
before i merge and then i will be starting with testing

Ireton Liu — 01/09/2021

Yesterday I finished the accept job after batch is completed functionality

William Hill — 01/09/2021

Today I worked with Andrew to implement the updating of labels. I also made it so existing 
labels load properly, and that label changes persist on the front-end as well.

William Hill — 01/09/2021

And I have also finished the batch expiry times :grin:

Luka Zatezalo — 03/09/2021

today i will be working on testing

Ireton Liu — 03/09/2021

Found an issue regarding image upload WITH Luka yesterday and fixed that, will be working 
on testing today

Je-Mé — 03/09/2021

Didn't do much yesterday aside from the merge meeting, and today I'm going to try again to 
fix the squareness

Je-Mé — 03/09/2021

Very with there

Ireton Liu — 03/09/2021

Added a few more test cases for batch controller, tho the size of batch controller got much bigger than I thought, so would be great if people who worked on some functions in there wrote some tests for them as well, i've fixed the broken tests relating to the labelleditems

Luka Zatezalo — 03/09/2021

I had family things to attend to so didn't end up doing much

Ireton Liu — 03/09/2021

Also i forgot to branch out so i just pushed to develop(not like develop was passing 
anyways)

William Hill — Yesterday at 22:27

This weekend I fixed the failing job tests, and added tests for the labelled items

Je-Mé — Today at 14:51

This weekend I fixed one of the failing tests and stuffed around with making the image square. I think I managed to find a fix for the squareness which I will push shortly. Today, I fixed the other test case on Label that was broken so now 2 of the 4 failing test cases pass. Will and I also resolved a weird edge case today. No real issues other than time to report on.

@dev daily scrum

Ireton Liu — Today at 14:55

Finished a few more tests on backend, i believe the coverage on backend is now on 85%

William Hill — Today at 14:55

Legend

I'm currently integrating Luka's deleteJobs stuff with develop

Ireton Liu — Today at 14:57

who is fixing the tests for front end?

Je-Mé — Today at 14:57

Me, James, Josh and whoever else feels like jumping in

Ireton Liu — Today at 15:08

false alarm it is still at 76 :(

my bad

Je-Mé — Today at 15:09

Your legend status has been revoked :joy:

Ireton Liu — Today at 15:11

I was looking at the wrong branch :(

James Alence — Today at 15:52

im gonna update the diagrams if need be

Ireton Liu — Today at 16:31

added tests for finishjobdialog, that specific component is at 80+ coverage


