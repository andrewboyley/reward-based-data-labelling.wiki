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
* Given that I am on the “Mine“ page, then I can see the average rating of a user labelling my images when I navigate to a particular job


# 3.
As a user, when I download the CSV file, I want to see the labels paired with the original image names, so that I know which image the labels belong to.

**Acceptance tests:**
* Given that I’m a user, the original file name given to the images should be saved.
* Given that I’m a user, I should be able to see the original file names in the CSV I download.


# 4.
As a user I would like to see my credibility rating on the homepage so that I am aware of it

**Acceptance Criteria:**
* Given that I am a logged in user, then I would like to see my credibility rating when I am on the home page


# 5.
As a user I would like to see the reward I could potentially get for completing a job on the “View Job“ before I accept the job.

**Acceptance Testing:**
* Given that I am a user, then I would like to see the reward I could get for the a job, when I am  on view job
* Given that I am a user, then I would like to see the reward I could get for the a job, when I labelling


# 6.
As a user, I would like to be able to navigate to an area where all the jobs I have already completed are aggregated so that I can access them in one place (say under one tab)

**Acceptance Criteria:**
* Given I am a user, then I can navigate to an area where completed jobs are aggregated when I click on such a tab
* Given I am a user, when I finish a job it appears under the finished jobs tab


# 7.
As a user, I would like to switch the theme of the UI so that my browsing experience can reflect my theme taste (dark/light)

**Acceptance Criteria**
* Given that I am a user, then I can switch my theme when I select the colour theme switching button
* Given that I am a user, then I can choose to switch to light mode or dark mode when I click on the theme switching button


***

## Architecture Diagrams

In case of not loading: https://drive.google.com/drive/folders/1ZNXHAE-M8M-LAW-yTv0uapi6nhVDO8Cn?usp=sharing

### Development View

#### Component Diagram
![Component Diagram](https://drive.google.com/uc?export=view&id=181nD3vXntqmBwrfRPIkBqEM2oY4g45Nk)

### Logical View

#### Class Diagram

![Class Diagram](https://drive.google.com/uc?export=view&id=1DrO-UYd0U7_Q7ZN4NlVDj-NLaTKiwTGl)

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=1GvqMgj3j7fpbog417GCwzX21UjnmcfV-)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=1RUiRD_dC7dyWAo9C0CVYoJrRd7YsgyIS)

### Process View

#### Activity Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1TPlVfR_llDN4a_K0bSFwoxYcOlVtheoL)

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1vrWaNM-r8Q6dkL5IwBOUpj1v3TWbaR2b)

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
_Date:_ 8 Sept 2021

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

_Date:_ 25 September 2021

_Time:_ 14h00-14h30

_Attendees:_ 

Alex Vogt, James Alence, William Hill, Je-Mé Kruger-Baartjes, Ireton Liu, Luka Zatezalo, Jiahao Huo, Joshua Wacks

**Agenda:** 

* Showing him the things he requested
* Anything he wants to change
* Anything new he wants to add
* Anything he wants to remove

**Summary**

Discussed functionality implemented

* Showing him the things he requested:
  * Returning images to poster
  * Timer letting person know how much time they have left to complete the batch
  * Giving rewards to the person
  * Reward accumulator on top of screen
* Anything he wants to change
  * None
* Anything new he wants to add
  * completed jobs tab
  * reward per batch visible to user so that they can see how much reward they would get for completing a batch
* Anything he wants to remove
  * None
Next sprint
* Rating system
* Cap on number of jobs you can complete - based on above rating system
* Add completed tab

Not priority (but would be nice)
* progress bar updating bug
* completed tab label compared to real labels - label memo
* completed datasets that are available publicly - with consent of uploader (possibly for money)
* suspension for sustained bad labelling (possibly)
* your rating affects the reward you get (possibly) or alternatively you get bonuses for rewarding well
* must have completed a certain number of jobs before you get a rating and you stay unrated until that time

Things we need to consider when doing this sprints assigned things
* How often must the rating of the user update
* weighted average rating vs star based rating (or possibly both at once)
* suggestion: there is a threshold for a valid label that is a percentage of the total available labels 
  (so, if there are ten labels, the top 3 are considered "valid", and valid labels add to you cred score)

***

### Sprint Retrospective

_Date:_ 27 September 2021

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
* Right amount of work to finish without rushing too much
* Better daily scrum habits
* Good teamwork
* Earlier soft-deadline 
* Learned a lot during the sprint

What went badly
* Nothing :open_mouth: 

How to do better in future
* Keep a similar workload in future - we just need to get the 5 user stories done and dusted


***

### Daily Scrum

Je-Mé — 10/09/2021

We have not been doing daily scrum because all we've been doing so far this sprint is having meetings and we were all present in the meetings so there was nothing to scrum about. Our first daily scrum will take place today

William Hill — 10/09/2021

Today, James and I are going to work together to determine what the labels for an image are

William Hill

Today, James and I are going to work together to determine what the labels for an image are

William Hill — 10/09/2021

We have done this. And we also added the relevant tests in

Luka Zatezalo — 10/09/2021

dang

[16:20]

guys are on a mission

William Hill — 10/09/2021

Just want to get it out of the way so I can focus on other stuff 

James Alence — 10/09/2021

worked with william to get image labels

Luka Zatezalo — 10/09/2021

i didnt do much today, will do more tomorrow

@William Hill

We have done this. And we also added the relevant tests in

James Alence — 10/09/2021

We didnt do the tests, i cant take credit for that 

[20:10]

that was all you

Luka Zatezalo — 10/09/2021

xD

Je-Mé — 10/09/2021

I too didn't do very much today was catching up with some other stuff and putting out fires

Ireton Liu — 10/09/2021

I didn't do much today either

13 September 2021

Joshua Wacks(2143116) — 13/09/2021

Today I am going to get the quit a job dialog up and figure out why I am unable to accept a job

Andrew Boyley — 13/09/2021

Today I plan to create a component for the leaderboard on the frontend

William Hill — 13/09/2021

I didn't do much over the weekend. All I have left to do is print the data to a csv file, which I'm probably only going to get round to this weekend-ish

Ireton Liu — 13/09/2021

Haven't done much over the weekend, will start with my story sometimes this week

Je-Mé — 13/09/2021

Didn't really do much work on the weekend for the project but today/tomorrow I am planning to start working on the home page to include my total in the page as a visual component

Luka Zatezalo — 13/09/2021

sorry i missed the meeting i got sent to do some errands that ended up taking way to long

[12:46]

over the weekend i didnt do much SD, i was busy with other courses, i plan on starting my section of the SD sprint today (edited)

@Luka Zatezalo

sorry i missed the meeting i got sent to do some errands that ended up taking way to long

Je-Mé — 13/09/2021

All good it happens

James Alence — 13/09/2021

gonna get started on the job results page today

14 September 2021

Je-Mé — 14/09/2021

Yesterday I helped Josh with some setup and today I played around with the components I'd be using to display the reward stuff, not done with that yet though, so I'll probably continue with it tomorrow as well

James Alence — 14/09/2021

been trying to make the results page, a few things i need to ask about but then should be smooth sailing from there

William Hill — 14/09/2021

We can chat about it during the meeting tomorrow

Ireton Liu — 14/09/2021

Still haven't done anything yet

Je-Mé — 14/09/2021

@dev daily scrum

Luka Zatezalo — 14/09/2021

was trying to get the timer done but run into a little bit of a wall (edited)

[22:37]

would like a little help from william tomorrow if he is free 


Vogt, Alex — 14/09/2021

I haven't done much but tomorrow I'm going to continumne with getting the progress stuff to work

15 September 2021

Je-Mé — 15/09/2021

@dev daily scrum

William Hill — 15/09/2021

Didn't do anything today except figure out how I'm going to implement the csv stuff

Je-Mé — 15/09/2021

Didn't do anything project related today, hoping to get going on it tomorrow

James Alence — 15/09/2021

today i continued with the jobresults page, almost done 

Ireton Liu — 15/09/2021

still haven't done anything 

Luka Zatezalo — 15/09/2021

am very small brain so im stuck  , didnt make much progress (edited)

16 September 2021

Luka Zatezalo — 16/09/2021

@William Hill helped me with getting the timer done, i just need to add a little flair , @William Hill  also implemented a backend timer for me to use. (edited)

William Hill — 16/09/2021

willilam lol

[22:20]

It was just an endpoint to get the expiry time for a user for a batch

William Hill

willilam lol

William Hill — 16/09/2021

And he edited it 

17 September 2021

@William Hill

And he edited it 

Luka Zatezalo — 17/09/2021

Je-Mé — 17/09/2021
I made some progress on my job, got the username stuff to work and also was working out the logic for the reward total

[21:58]

@dev daily scrum

Luka Zatezalo — 17/09/2021

didnt do much today ended up spending my entire day studying for PC, will continue tomorrow

Vogt, Alex — 17/09/2021

Yesterday I I had to correct some calculations for some special cases and today I didn't get anything done, but I'm going to continue tomorrow

19 September 2021

James Alence — 19/09/2021

im having a bit of trouble with my fontend stuff, gonna be working on it tho

Luka Zatezalo — 19/09/2021

wish i could help but im dumb

@James Alence

im having a bit of trouble with my frontend stuff, gonna be working on it tho

Je-Mé — 19/09/2021

Let me know if you wanna hop in a call

@Je-Mé

Let me know if you wanna hop in a call

James Alence — 19/09/2021

would be okay if i message you tomorrow? I'm gonna try it a bit more on my own but my brain is smooth

@James Alence

would be okay if i message you tomorrow? I'm gonna try it a bit more on my own but my brain is smooth

Je-Mé — 19/09/2021

No problem

Je-Mé — 19/09/2021

I finally managed to get my stuff working properly thanks to some help from Ireton earlier today. All I have left to do now is test it and polish on the front end. I'm not completely happy with how it looks yet.

William Hill — 19/09/2021

This weekend, I got the backend working for creating a csv file, and added in the relevant tests. All I now have to do now is add the corresponding interface

20 September 2021

Joshua Wacks(2143116) — 20/09/2021

I will be catching up on a few of my courses today

Je-Mé

I finally managed to get my stuff working properly thanks to some help from Ireton earlier today. All I have left to do now is test it and polish on the front end. I'm not completely happy with how it looks yet.

Je-Mé — 20/09/2021

Since this, I started looking at the tests, and from what I changed, two were failing. I resolved the one completely but the other one isn't a real resolution because I just commented out the expectations until I figure out how to do it correctly. I need to speak to @Ireton Liu about those tests when he has a moment because they pertain the the page we are working on together.

Vogt, Alex — 20/09/2021

Today I managed to finish the labeling progress, I'm just going to write the test up for it for the rest of the day

Luka Zatezalo — 20/09/2021

today i am continuing with the timer

Je-Mé — 20/09/2021

Remember guys we want to merge tomorrow

Ireton Liu — 20/09/2021

I finalized the tabs and the homepage tests

William Hill — 20/09/2021

Today I implemented the interface for exporting a job. I still need to add tests though
[17:01]

I also made a decent error dialog

@William Hill

I also made a decent error dialog

Je-Mé — 20/09/2021

Legend

William Hill — 20/09/2021

We can change everything to use it when we do the merge

22 September 2021

Je-Mé — 22/09/2021

@dev are we having a scrum meeting today?

Je-Mé

@dev are we having a scrum meeting today?

Je-Mé — 22/09/2021
We don't need to but like was just wondering

Je-Mé — 22/09/2021

Yesterday Will helped me fix the error handling on the endpoint I had made and also helped me sort out the data persisting on refresh of the page.

@Je-Mé

@dev are we having a scrum meeting today?

James Alence — 22/09/2021

i completely forgot 

@James Alence

i completely forgot 

Je-Mé — 22/09/2021

All good we probably didn't have an aweful lot to scrum about since everything is basically done

James Alence — 22/09/2021

quickly pushed the fix for the results button

24 September 2021

Vogt, Alex — Yesterday at 17:02

I fixed the calculation issue with the job progress

Luka Zatezalo — Yesterday at 20:26

over the weekend i fixed the jobTimer test

James Alence — Today at 11:12

finishing last few tests today

Je-Mé — Today at 11:16

Did documentation and diagrams over the weekend and need to do backend testing today

