# Sprint 7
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
As a labeller, I would like to have a credibility rating, so that I can see the quality of my labels and so that job authors can see the quality of their image’s labels.

**Acceptance Criteria:**
* Given that I am a labeller, when a job gets completed, then my credibility rating will be updated.
* Given that I am a labeller, when my rating is viewed, then it should be a normalised rating.

# 2.
As an author, I would like to see the average rating of a user labelling my images, so that I can understand with what level of confidence I can trust the labels.

**Acceptance tests:**
* Given that I am on the “Results“ page, then I can see the average rating of a user labelling my images when I have navigated to a particular job
* Given that I am on the "Results" page, then the average rating is rounded off to two decimal places when I have navigated to a particular job


# 3.
As a user, when I download the CSV file, I want to see the labels paired with the original image names, so that I know which image the labels belong to.

**Acceptance tests:**
* Given that I’m a user, the original file name given to the images should be saved.
* Given that I’m a user, I should be able to see the original file names in the CSV I download.


# 4.
As a user I would like to see my credibility rating on the homepage so that I am aware of it

**Acceptance Criteria:**
* Given that I am a logged in user, then I would like to see my credibility rating when I am on the home page
* Given that I am a logged in user, then the credibility rating display should update when I complete a job and my rating is updated


# 5.
As a user I would like to see the reward I could potentially get for completing a job on the “View Job“ so that I know how much reward I could get before I accept the job

**Acceptance Testing:**
* Given that I am a user, then I would like to see the reward I could get for the a job, when I am  on view job
* Given that I am a user, then I would like to see the reward I could get for the a job, when I labelling


# 6.
As a user, I would like to be able to navigate to an area where all the jobs I have already completed are aggregated so that I can access them in one place (say under one tab)

**Acceptance Criteria:**
* Given I am a user, then I can navigate to an area where completed jobs are aggregated when I click on such a tab
* Given I am a user, when I finish a job it appears under the Completed tab


# 7.
As a user, I would like to switch the theme of the UI so that my browsing experience can reflect my theme taste (dark/light)

**Acceptance Criteria**
* Given that I am a user, then I can switch my theme when I select the colour theme switching button
* Given that I am a user, then the browser will remember my theme choice when I open the website again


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
_Date:_ 24 September 2021

_Time:_ 12h30-13h00

_Attendees:_

Jiahao Huo, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Alex Vogt, Andrew Boyley, Luka Zatezalo

**Agenda**

* Identification of most important features for the sprint
* Adding possible features for later to the project backlog

#### **Summary**

This sprint he's looking to see:
* Rating system
* making the logo more dark mode 
* moving the user greeting to a better place

In the future he's be interested to see:
* Have labelled a certain number of jobs before you get a rating
* Possibly in the future it affects their reward
* If you keep labelling badly then we ban you 


### Meeting Without Client
_Date:_ 1 October 2021

_Time:_ 20h00-21h00

_Attendees:_

James Alence, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks, Alex Vogt

**Agenda**

* Identification of most important features for the sprint
* Breaking down the identified features into sub-tasks


#### **Summary**

The User Stories identified for completion:
* Rating system - backend
  * Write a function to determine the total number of "completed" jobs I have labelled
  * Write a function to determine a user's rating - do the normalisation in here
  * Add a check for when the job is completed fully
  * Write a function to compute the rating to add to a user - should be done after all batches are done
* On the Results page, indicate average rating of user that labelled each image
  * Add a "block" under the assigned label, with the average user rating
  * Return the average rating with the most popular labels
* Also store original file names for images
  * Update the export to csv function
  * Don't overwrite the original filename
  * Modify the model to hold this value
* Show user rating on dashboard
  * Ensure the user rating gets returned correctly from endpoint
  * Add the rating to the info section
* Display reward for the user on the View Job page
  * Divide the job reward by the number of batches, and then divide it by the number of required labellers
  * Reflect it on the frontend
* Add a completed tab
  * Add an endpoint to determine all the batches that I have "done"
  * Add another DashboardList
* ADD A DARK MODE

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
No need to edit/modify epics - they still contain all the high-level functionality
Item re-added to backlog form Sprint 7:
* None
New items added to the backlog:
* Rating system - backend
* On the Results page, indicate average rating of user that labelled each image
* Also store original file names for images
* Show user rating on dashboard
* Display reward for the user on the View Job page
* Add a completed tab
Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
* Labelled images clickable - see labelling distribution
* Different strategies for choosing final label
* Implement Mongo Change Streams
* Include control data in uploaded data
* Possibly have a swipe system to move from job to job on mobile
* Ability to update profile
* Ability to signup/login with google/github account
* Reset Forgotten Password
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
* Add race condition to accepting jobs
* Notify user that have received reward

Tasks after re-prioritisation:
* Change password rules to use RE

Bugs after re-prioritisation:
* None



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

Discussed functionality implemented

* Showing him the things he requested:
  * Finished Job Tab
  * User rating
* Anything he wants to change
  * None
* Anything new he wants to add
  * just touch ups
* Anything he wants to remove
  * None
Next sprint
* Just focus on touch ups and making the project as beautiful as possible

Not priority (but would be nice)
* progress bar updating bug
* completed tab label compared to real labels - label memo
* completed datasets that are available publicly - with consent of uploader (possibly for money)
* suspension for sustained bad labelling (possibly)
* your rating affects the reward you get (possibly) or alternatively you get bonuses for rewarding well
* must have completed a certain number of jobs before you get a rating and you stay unrated until that time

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
Everyone asked for help if they needed it
* not too much work assigned, everyone seemed to have a good understanding of what they were doing
* Better daily scrum habits
* Good teamwork

What went badly
* leaving stuff until the last minute

How to do better in future
* perhaps set smaller goals, make apparent in scrum meetings what you would like to get done by when even if you dont end up succeeding. it would put the whole thing into more perspective
* lets just grind the next sprint early on and try and get it done before the AAA test, then we can put this project to bed


***

### Daily Scrum

William Hill — 03/10/2021

This weekend, I finished the functions to determine if a job is fully completed and to count the number of completed jobs that a user has been involved in labelling. I also added in the relevant tests and the backend coverage is now 82%

Joshua Wacks(2143116) — 03/10/2021

For the average rating for the labels should I add it to the stuff that is downloaded with the csv?

William Hill — 03/10/2021

No, just add it to the Results page

Je-Mé — 03/10/2021

This weekend I didn't do anything project related, will get on it asap though

Joshua Wacks(2143116) — 04/10/2021

@dev are we meeting this morning?

Je-Mé — 04/10/2021

Ugh we were meant to

James Alence — 04/10/2021

We still can if need be

Coming now

Vogt, Alex — 04/10/2021

I am out at the moment getting my second dose of the vaccine, cause I thought the meeting was supposed to be at 12

Luka Zatezalo — 04/10/2021

today i didnt do much as i was busy with the OS project and test coming up

Joshua Wacks(2143116) — 06/10/2021

Is it possible to do the meeting at 10:15 today?

Je-Mé — 06/10/2021

Apologies for being late for that meeting guys. Got stuck in something. I caught up with the people who were still in the meeting towards the end. This 
morning I started looking at the work I need to do for the sprint. Please daily scrum  @dev

For documentation's reference a lot of our scrums have taken place online and we then did not document them in the chats at the time, but they did take place

James Alence — 06/10/2021

havent started my part yet, will do them today so that josh and alex can get started

Ireton Liu — 06/10/2021

Haven't started my part. 


William Hill — 06/10/2021

I’m still done 🤪 and I also mentioned that we need to fix some of the bugs from last sprint

Je-Mé — 06/10/2021

It would be awkward if you became undone 😂

Luka Zatezalo — 06/10/2021

i havent started my part yet


Ireton Liu — 06/10/2021

it seems that multer automatically renames the original file name to "blob" if the length of the filename exceeds a certain length, its also very 
inconsistent tho, so not sure how i would preserve the original file name in that case

Je-Mé — 06/10/2021

That's not idea

Je-Mé — 06/10/2021

How do we show the user the files they uploaded with the original file names

Ireton Liu — 06/10/2021

It's all good in the front end, but when the file passes through multer to be stored on the backend, it gets automatically renamed

James Alence — 06/10/2021

I worked on updating the user ratings for most of the day after william helped me but theres a few aspects about how to do backend stuff that I'm 
struggling with. will probably need a bit of help

William Hill — 06/10/2021

Can we just add the file name as a body parameter when we make the request? So maybe we manually rename them all on the front end to short names like 
a.jpg etc. and then we also store the mapping from the short name to the actual name, and transmit that mapping as part of the request?

That might be a bit complicated though

James Alence — 07/10/2021

woked more on my part today, gonna meet with william to sort out the parts I dont know

Ireton Liu — 07/10/2021

haven't figured out away to reliably do this, will keep trying, my concern is that what if the order of the files aren't the same when they arrive at the 
backend, then there is no reliable way to assign the file names to the corresponding file

Luka Zatezalo — 07/10/2021

I worked a little on my sprint today

Je-Mé — 07/10/2021

Ah thank you for remembering Luka

I did no work on my task today - been wild. Hopefully I'll get onto it tomorrow/the weekend 🙃

Luka Zatezalo — 07/10/2021

Honestly haven't really been able to do much tho because I've been focused on the OS test and project but hopefully everything will be done by monday

James Alence — 08/10/2021

I worked more on my part today, i think im really close to getting it done

William Hill — 08/10/2021

Have you pushed your latest code? I’ll have a look tomorrow and just touch base with you

James Alence — 08/10/2021

oh i havent, sorry for late reply

i will now

James Alence — 08/10/2021

pushed

Luka Zatezalo — 09/10/2021

I failed to implement the endpoint for my job but i think it is because my brain is a little fried rn, will try again tomorrow with fresh eyes and 
hopefully make some poggress 

Ireton Liu — 09/10/2021

found the issue, finished my tasks

James Alence — Yesterday at 11:49

gonna try finish my task today

Luka Zatezalo — Today at 02:07

Have a weird error I can't fix

Je-Mé — Today at 02:08

I'm still busy with mine, I'm sure there isn't much about it that's complicated just had a lot on my plate. Hopefully I get it sorted before we merge 
later todat

Luka Zatezalo — Today at 02:09

What time is the merge tomorrow?

Je-Mé — Today at 02:09

9 or 10

Luka Zatezalo — Today at 02:09

Rip

Je-Mé — Today at 02:09

Can't quite remember

Luka Zatezalo — Today at 02:10

Me and ireton are going for the vaccine tomorrow at 10

Je-Mé — Today at 02:10

Oof

Please tell me you'll be at the meeting with the client? 😂

Luka Zatezalo — Today at 02:10

I should be

Will probably be home by 11ish

When we went for first dose the wait time was very short so it should be fine

Je-Mé — Today at 02:11

Yeah, times aren't so long anymore because of vaccine hesitancy

So client meeting seems alright then, I will ask to scoot it by half an hour for Josh though

And then what about the merge?

Luka Zatezalo — Today at 02:13

I pushed my changes to a branch called completed I'm pretty sure it should be working so the fix is probably very simple

Je-Mé — Today at 02:14

Okay cool

Je-Mé — Today at 02:38

I think I'll need some help with my part too if anyone's available later today 

Joshua Wacks(2143116) — Today at 10:03

Ahh I just got load shedding, I've got it from 10-12:30

Je-Mé — Today at 10:03

Ah damn

I asked the guy about moving the meeting

Joshua Wacks(2143116) — Today at 10:04

Thank you, let's see what he says

Je-Mé — Today at 10:57

@dev jiahuo says 1 is okay, moved meeting to then

Joshua Wacks(2143116) — Today at 10:58

Perfect, thank you

Andrew Boyley — Today at 13:13

Boom, dark theme

Luka Zatezalo — Today at 13:14

the meeting is now

Andrew Boyley — Today at 13:15

Oh shit

Luka Zatezalo — Today at 13:15

xD

Je-Mé — Today at 13:15

Sprint Review 7

Monday, 11 October · 1:00 – 2:00pm

Google Meet joining info

Video call link: https://meet.google.com/qmu-mxdv-tih

Or dial: ‪(US) +1 570-783-1278‬ PIN: ‪994 281 270‬#

Meet

Real-time meetings by Google. Using your browser, share your video, desktop, and presentations with teammates and customers.

Image

James Alence — Today at 13:49

gonna start my testing as soon as load shedding is oer

over*

William Hill — Today at 13:50

Guys, theres still quite a few issues with functionality - please will you double check that all your stuff is working as it should

Je-Mé — Today at 13:51

Will do

Joshua Wacks(2143116) — Today at 13:52

You mentioned there will be a normalized rating, is that is what is returned by userRating()?

Ireton Liu — Today at 13:55

hey guys, sorry about the csv functions not working, i'm an idiot and i didn't push

William Hill — Today at 19:49

Yes

Je-Mé — Today at 22:34

My new functionality works but something broke and now the old functionality I had doesn't work anymore. I'm going to wake up early and give it another 
crack tomorrow but I need help with it I don't know why it's break. So if anyone has a moment for that I'd appreciate that @dev

William Hill — Today at 22:36

Do you want to look at it now or in the morning?

Je-Mé — Today at 22:37

We can try now if you're up for that

William Hill — Today at 22:38

Yeah