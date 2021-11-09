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
* Given that I am a user, when I switch to dark mode then the logo will complement the rest of the colours.
* Given that I am a user, when I switch to light mode then the logo will have a compatible look to the rest of the page. 

# 3.
As a user, when I get a form validation error I would like to get a useful error message rather than a symbolic error so that I can better understand what is wrong.

Acceptance criteria: 
* given I am using a form, when a form validation error is triggered, then an error message appears
* given I am a user, when I interact with forms on the site, then I find the error messages aesthetically similar


# 4.
As an author I would like to be warned that the job is incomplete when the labels are exported to CSV before the job is done so that I am aware that the data may not be reliable.


Acceptance criteria: 
* Given I am an author, when “export .csv” is clicked before the job is done then a warning message appears.
* Given I am an author, when “export .csv” is clicked after the job is done then no warning message appears.

# 5.
As a user I would like to see my name more easily on the leader board so that I can see how I compare to everyone else.


Acceptance criteria: 
* Given I have progress on a job, when I view the leader board then my name will be highlighted.
* Given I do not have progress on a job, when I view the leader board then no name will be highlighted.

# 6.
As a user, when I switch to mobile view I would like the formatting to be convenient so that navigation is easier on mobile.

Acceptance criteria: 
* Given that I am in mobile view, when I view a Job Summary Card, then its content it reworked so that it displays correctly.
* Given that I am in mobile view, when I view my Home Page, then the leaderboard becomes collapsable.
* Given that I am in mobile view, when I view my Dashboard, then navigation arrows appear to view all the tabs.


***

## Architecture Diagrams

In case of not loading: https://drive.google.com/drive/folders/1ZNXHAE-M8M-LAW-yTv0uapi6nhVDO8Cn?usp=sharing

### Development View

#### Component Diagram

![Component Diagram](https://drive.google.com/uc?export=view&id=1ZmpaTQzYqKPjFfy80Gn5NwGXJUYeo3mi)

### Logical View

#### Class Diagram

![Class Diagram](https://drive.google.com/uc?export=view&id=1K5M9aXb0gnXfZaPsTYo2XlKnUArxTSsO)

#### State Diagram

![State Diagram](https://drive.google.com/uc?export=view&id=1AHm8guNaEtN5dUIAg68iv--xGIvoTeW3)

### Physical View

#### Deployment Diagram

![Deployment Diagram](https://drive.google.com/uc?export=view&id=1y0WBAIAgIGOOaB4gBh5UoUC_ZR-JDN9p)

### Process View

#### Activity Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=19uYjGLRLrtw-NjL3Y0f7EDWOJKsZgGHw)

#### Sequence Diagram

![Sequence Diagram](https://drive.google.com/uc?export=view&id=1F1mEs_ncqKQcCyqY0hnweby3qdccnFBW)

### Use Case Diagram

![Use Case Diagram](https://drive.google.com/uc?export=view&id=1EDK2w4mtSUDZP3RgLxJi_zRDiPQkEEEz)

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
_Date:_ 18 Oct 2021

_Time:_ 20h00-21h00

_Attendees:_

Alex Vogt, James Alence, Ireton Liu, William Hill, Je-Mé Kruger-Baartjes, Joshua Wacks, Luka Zatezalo

Agenda
* Items re-added from sprint 7 to the backlog
* Adding any new items to the product backlog
* Reorganising the product backlog by importance

***Summary***

No need to edit/modify epics - they still contain all the high-level functionality

Item re-added to backlog form Sprint 7:
* None
New items added to the backlog:
* Add user's name on the navigation bar
* Make logo dark mode compatible
* Add form consistency
* Warning message when .csv is exported before job is done
* Current user's name highlight on the leaderboard
* Improved mobile responsiveness
* no network connection page
Order of the backlog (stories) after re-prioritisation (and breaking down into PBIs):
* Add user's name on the navigation bar
* Make logo dark mode compatible
* Add form consistency
* Warning message when .csv is exported before job is done
* Current user's name highlight on the leaderboard
* Improved mobile responsiveness
* no network connection page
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
* None

Bugs after re-prioritisation:
* Change password rules to use RE

***

### Sprint Review

_Date:_ 31 October 2021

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

_Date:_ 1 November 2021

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

Luka Zatezalo — 20/10/2021

I'm going to miss the daily scrum tomorrow morning for reasons 👀 but I am planning on trying to do it tomorrow but the week is quite busy with other subject work

Sorry for missing

Je-Mé — 20/10/2021

Oh my word. I missed it too

Almost like I need to set an alarm, I'm losing track of time

Have not gotten round to my task just yet but I will be getting round to it today/tomorrow

@dev daily scrum

James Alence — 20/10/2021

I haven't started yet either, will get to it soon

William Hill — 20/10/2021

I also haven’t started. Will only get to it next week probably, after the test

Ireton Liu — 20/10/2021

haven't started on my side

James Alence — 22/10/2021

nothing on my side yet again, gonna start tomorrow

Je-Mé — 22/10/2021

Thank you for remembering to do this

Luka Zatezalo — 22/10/2021

I will get started on it after the PC test today

James Alence — 23/10/2021

went through the resizing today. didnt get much done but i +- get it now. gonna meet with 
josh tomorrow to properly divide work

James Alence — 24/10/2021

worked with josh today made some progress, we have a pretty good plan of getting things 
done though

Je-Mé — 25/10/2021

Still have not made much progress on my work, but it will get more of my attention this week 
when there are slightly fewer things drawing my attention away

Joshua Wacks(2143116) — 25/10/2021

Are we meeting today at 10?

Je-Mé — 25/10/2021

That was the plan altough idk how feasable it is

Luka Zatezalo — 27/10/2021

Sorry for missing the daily scrum tomorrow again but PC and AAA have not been kind to me, 
I really haven't looked much into SD but I will try to finish my section before Friday but 
hopefully tomorrow

William Hill — 27/10/2021

Crap, sorry guys, but I completely forgot about this, I’m not going to be home in time 🙈

I also haven’t done anything yet. I’ll start in the next day or two

James Alence — 27/10/2021

Won't make the meeting, didn't continue anything tho

Je-Mé — 27/10/2021

So I think let's just cancel that meeting then

Ireton Liu — 27/10/2021

i fixed the issue with labels starting with numbers by adding an extra generic term in front for 
the class; fixed the delayed updated of the progress bar, this was caused by not awaiting an 
asynchronous update of the labels before calculating the new progress, so the calculation 
was done using old data, i fixed it by calling the calcProgress function explicitly at each 
button click after awaiting for the label update to finish

can't find where the third issue i have to fix is

the 

Author Dashboard List not displaying 'View More' button #19

Ireton Liu — 27/10/2021

would be greatly appreciated if someone who has time double check that they are indeed 
working as intended, it's pushed to a branch called bug-fixes

Je-Mé — 27/10/2021

On the dashboard, there is the author tab, and that blue button that shows more doesn't 
show up

Ireton Liu — 27/10/2021

it shows when i ran it

Je-Mé — 27/10/2021

Oh whoops

Je-Mé — 28/10/2021

This sprint would be more eventful I'm sure if everything else wasn't quite so eventful 😂  
still haven't moved on my work @dev daily scrum

Luka Zatezalo — 28/10/2021

i have also not done anything yet

Ireton Liu — 28/10/2021

done with my part, made sure tests are passing

Luka Zatezalo — 28/10/2021

wasnt letting me using that emoji

i feel cheated

James Alence — 28/10/2021

Today I removed login and signup buttons from the appbar and added them to the burger 
menu when in mobile view

William Hill — 28/10/2021

Today I mimicked Je-Mé. I'll start on my stuff in the morning

James Alence — 28/10/2021

I redid the forms on login and finally got working tests on login 😫

Joshua Wacks(2143116) — 29/10/2021

Hey guys I've got most of my jobs done, but my wisdom teeth have decided to make an 
appearance and it's quite painful. So I'm getting through the work, just at a slower pace.

Je-Mé — 29/10/2021

Hectic. I think your body could sense you needed some extra help to do all your work so it thought it would help you out by writing your wisdom teeth into the play - that's not lekker sorry to hear that

Ireton Liu — 29/10/2021
okay so i found the view more button not showing issue

i have no reliable way of recreating it, and i think i managed to fix it

don't know tho

need someone else to have a look there

a side effect of the fix is that if a section doesn't have a single item, then the view more 
button doesn't even show up

i don't really understand why that bug is happening and how my solution fixed it

William Hill — 30/10/2021

Guys, the service workers is a bit harder to get working with our current set up than I initially 
realise. I’ll try a few more things, but I may not be able to get it working reliably in time

Je-Mé — 30/10/2021

All good. We picked more user stories than we needed. Thank you for your efforts 😊

William Hill — 30/10/2021

If anyone needs me to help, then I’ll contribute my share there 😁

Luka Zatezalo — Yesterday at 12:10
this is what the dark mode imagine looks like, if we want the circle to stay green ill make 
another png 

must just let me know so i can do it

Joshua Wacks(2143116) — Yesterday at 12:12

I like this dark mode version

Luka Zatezalo — Yesterday at 12:12

but the circle

should it be pink or green

i should have put this in graphics sorry

Joshua Wacks(2143116) — Yesterday at 12:35

It 'should' be green but I like the look of the pink, I am not sure what everyone else will think 
though

William Hill — Yesterday at 13:02

What are the other colours we use in dark mode? If they're green, then the logo should be 
green, otherwise it'll look all mismatched. But if they're not green, then go with the pink

James Alence — Yesterday at 14:48

finished up the resizing of the mobile stuff

Joshua Wacks(2143116) — Today at 08:44

@dev what time are we meeting today?

Je-Mé — Today at 09:20

10

for merge and 11 with client

Ireton Liu — Today at 09:57

I'm gonna be 5 minutes late for this

Ireton Liu — Today at 11:01

can someone send the link pls

William Hill — Today at 11:01

meet.google.com/epu-gtoz-hyt

Joshua Wacks(2143116) — Today at 19:28

Are we meeting tomorrow to confirm everything?

Je-Mé — Today at 22:27

Yes

Je-Mé — Today at 22:27

At 11