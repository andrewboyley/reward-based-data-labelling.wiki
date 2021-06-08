# Sprint 1

Table of Contents

[User Stories](#user-stories)

[Minutes](#minutes)

&nbsp; [Sprint Planning](#sprint-planning)

&nbsp; [Backlog Refinement](#backlog-refinement)

&nbsp; [Sprint Review](#sprint-review)

&nbsp; [Sprint Retrospective](#sprint-retrospective)

&nbsp; [Daily Scrum](#daily-scrum)


***

## User Stories

## 1.
As a registered user, I want to be able to login so that I can view personalised data

**Acceptance Tests**

* As a registered logged-out user I want to be able to sign in to a website so that I can view a personalised welcome message.

* As a user I want to be able to view the login screen on a mobile device so that I can still use the site effectively.

<br />

## 2. 
As a user (logged in and logged out), I want to be able to view the home page so that I can access different functionality.

**Acceptance Tests**

* As a logged in user I want to be able to view the home page so that I can view content relevant to my account.

* As a user I want to be able to view the home screen on a mobile device so that I can still use the site effectively.

<br />

## 3. 
As a unregistered user, I want to be able to view the sign up so that I can use jinx* functionality

_*jinx is the name of the application_

**Acceptance Tests**

* As a unregistered user I want to be able to fill in the form for creating my account on the website so that my account can be created.

* As a user I want to be able to view the sign up screen on a mobile device so that I can still use the site effectively.

<br />

## 4. 
As a logged-in user, I want to be able to log out so that my session can be ended.

**Acceptance Tests**

* As a logged-in user I want to be able to log out so that I can end my session and be redirected to the login screen.

* As a user I want to be able interact with the logout functionality on a mobile device so that I can still use the site effectively.

<br />

## 5. 
As a logged-in user, I want to be able to view personalised data so that I can have a personalised expression.

**Acceptance Tests**

* As a logged-in user, I want to be able to view personalised data so that I can have a personalised experience.

* As a user I want to be able to view my personalised content on a mobile device so that I can still use the site effectively.

## Use Case Diagram
![Use Case Diagram](https://drive.google.com/uc?export=view&id=1eSClxWlt3wD7rux9ahtCYSxDrEJt68UL)

## Minutes

### Sprint Planning
_Date:_ 1 April 2021

_Time:_ 13h00-14h00

_Attendees:_

Jiahao Huo, Alex Vogt, James Alence, Andrew Boyley, Ireton Liu, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes

**Agenda**

* Discussion of project topic
* Identification of most important features for the sprint

#### **Summary**

Basic functionality
* Desktop application
* Just login and one image with a selector to start
* Login functionality
  * Job posters (submitting of data)
  * Job acceptors (Tabs – available/accepted/completed jobs)
* Accept job
* Test labels available and specified by client (including an “other” label if the thing they are looking for is not in the image)
* Receive points for labelling – only images – not real money right now
* Ratings (peers and/or system) – to validate

More advanced
* Good user experience for multiple screen sizes
* Include other data types (text, audio, video etc) to be labelled
* Using ratings for other things, like to scale
  * the reward – this might mess up the math
  * the confidence level
  * A threshold for data being sufficiently labelled based on ratings
* Break tasks into smaller pieces and split the reward between them
  * Possibly break the tasks into small, medium and large tasks and assign a time commitment to each one
    * Some labelled (10%) and some unlabelled data (90%) for verification
    * Time limit on the data labelling
    * Give prize to whoever finishes labelling it first (not sure this is a good idea because I feel like it encourages sloppiness)
* Instructional video for how to label the data on the labeler side of the page
* "velocity" value for each batch based on difficulty

Most important for now: Login functionality and basic UI

***

### Backlog Refinement
_Date:_ 2 April 2021

_Time:_ 9h00-10h30

_Attendees:_

Alex Vogt, Andrew Boyley, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Break Login PBI into smaller tasks
* Break User Interface PBI into smaller tasks
* Find out which other prerequisites are needed in order to get the base functionality we need to deliver

#### **Summary**
1. Set up server repo on GitHub
2. Design the database
3. Set up MEVN stack on Lamp
4. Set up continuous integration
5. Create Signup screen
6. Create Login screen
7. Implement database
8. Design and implement login UI
9. Design and implement signup UI
10. Design and implement home UI
11. Design and implement profile UI
12. Browse as guest functionality


Broken down into User Story oriented tasks
1. Create Login Screen
2. Create Home Screen
3. Create Sign up Screen
4. Ability to logout
5. Content only viewable to logged in users

Plus the following to get everything up and running
* Set up server repo on GitHub
* Design the database
* Set up MEVN stack on Lamp
* Set up continuous integration

***

### Sprint Review
_Date:_ 9 April 2021

_Time:_ 13h00-13h30

_Attendees:_

Jiahao Huo, James Alence, Ireton Liu, Alex Vogt, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks

**Agenda**

* Evaluating the effectiveness of the user stories implemented
* Adding new functionality where necessary
* Cutting functionality where necessary

#### **Summary**
* Login Screen shown
  * Cant see password until eye is clicked
  * Login event
  * Result: Happy
* Sign up screen shown
  * Button moving between login and signup shown
  * Q: Does it also work for the back button?
  * A: Yes
  * Result: Happy
* Overall result of frontend: Happy with progress
* Backend shown
  * Request processed through Postman
  * Data shown as json
  * Interaction with DB
  * Result: Happy
* Overall result of backend: Happy with progress
* Discussion about lack of access to virtual machine at MSL 


***

### Sprint Retrospective
_Date:_ 12 April 2021

_Time:_ 14h15-15h00

_Attendees:_

James Alence, Ireton Liu, Alex Vogt, William Hill, Luka Zatezalo, Je-Mé Kruger-Baartjes, Joshua Wacks, Andrew Boyley

**Agenda**

* Evaluating the sprint and stating what went well, what went poorly and how we intend to improve in the future

#### **Summary**
What went well

* Everyone mentioned that they were really grateful they could ask for help, that other people asked for help and that help was provided
* A few people mentioned that they were grateful it wasn’t a problem that they weren’t familiar with a problem set and could learn on the go, rather than contribute nothing
* Additionally, those who knew had a better idea of what was happening were grateful for the willingness to learn
* William mentioned that he thought we broke down the user stories into sufficiently doable tasks, although they could probably be broken down even further
* Meaningful meetings - little to no talking in circles

What went poorly

* We all agreed we bit off a bit more than we can chew this week and we need to take on less work in the future
* We need to learn more about testing - that learning curve was surprisingly high
* We need to do TDD not code then test
* Weird assignment of tasks where certain tasks were blocked by other tasks caused a few problems for us including some people having nothing to do, being unable to access the files you need to be working on because two tasks depend on one another and poor communication around the handoff process

How to do better in future

* Break tasks down smaller - small enough that one task can easily be done in a day
* Push to the feature branches more often (daily if possible)
* Learn how to do test driven development properly and then do it
* Start with thinking about tests do dummy calls
* Then write tests
* Then write functionality
* Merge once there is a fully functional feature, don’t wait to do all the merges at the end
* Manage jira board better so that tasks spend some time in the “in progress” column rather than going straight from todo to done
* Improve error handling
* Use typescript with its types instead of using it like javascript
* Have a meeting about naming conventions so that they can be more uniform



***

### Daily Scrum

**29 March 2021**


James Alence — 29/03/2021

I have a philosophy tutorial at 14:15 on thurday
Would it be the end of the world if I'm not present?

Luka Zatezalo — 29/03/2021

works for me

Je-Mé — 29/03/2021

He wrote back again and asked for 1 to 2
I'll ask him if 14h30 would be acceptable and if it's not can the tutorial people double book themselves in a pinch

Ireton Liu — 29/03/2021

sorry i tutor at a later time slot
14:15 - 15:15

Je-Mé — 29/03/2021

So William and Andrew are you guys willing to double book yourselves. Do you need to be there on voice

William Hill — 29/03/2021

So we’re doing 1 - 2 then? I’ll move my tut to an hour later

Je-Mé — 29/03/2021

It's the time the supervisor wants
So ideally yes
Just making sure as many people as possible are present
Seems most people are cool though, can I book it?

William Hill — 29/03/2021

Okay, let’s do it then

Joshua Wacks(2143116) — 29/03/2021

I just want to confirm , what time is the meeting on Thursday?

William Hill — 29/03/2021

13:00 to 14:00


**30 March 2021**


Je-Mé — 30/03/2021

I've sent out invitations to everyone and have set up a template for meeting minutes: https://drive.google.com/drive/folders/1PI8Rm0EwtzOoVSpvTAUGlmoOkEKwo2GH?usp=sharing
Meet Google Drive – One place for all your files
Google Drive is a free way to keep your files backed up and easy to reach from any phone, tablet, or computer. Start with 15GB of Google storage – free.
We can try editing it collaboratively for this meeting and if it doesn't work we can try something else
To access the template: Flu Fighters/Meetings/Client


**31 March 2021**


Ireton Liu — 31/03/2021

Hey guys, when should we go through the list of questions that we want to ask tomorrow in the meeting

Ireton Liu — 31/03/2021

I did not receive any invitation, did you have my email?

Joshua Wacks(2143116) — 31/03/2021

That's a good point, do you guys want to do this evening or tomorrow morning?

Je-Mé — 31/03/2021

I thought so. Did anyone else not receive an invitation?

William Hill — 31/03/2021

These are the email addresses used for the invites

Je-Mé — 31/03/2021

Ireton and Andrew both have 2 for some reason :woman_shrugging: the ones I used were all gathered from the wits database of emails

I can try again with an email you specify and see if that works

Andrew Boyley — 31/03/2021

I think I'm andrew.boyley2 lol

Ireton Liu — 31/03/2021

i think i am too
as in ireton.liu2

Je-Mé — 31/03/2021

I'll fix that

Ireton Liu — 31/03/2021

not andrew.boyley2

Andrew Boyley — 31/03/2021

XD

Je-Mé — 31/03/2021

I should hope not

Ireton Liu — 31/03/2021

maybe i am andrew.boyley1

just to be safe do you mind just using this email: 2089889@students.wits.ac.za
Thanks!

Je-Mé — 31/03/2021

See if it came through now?

Ireton Liu — 31/03/2021

perfect, got it, thank you

Andrew Boyley — 31/03/2021

Same

Je-Mé — 31/03/2021

Perfect
Now about this pre-meeting meeting. When would you like to have it?

William Hill — 31/03/2021

Let's do it tomorrow morning. Is 10 fine?

Andrew Boyley — 31/03/2021

Yeah. I will be tutoring during the actual meeting but I'll propose questions

Joshua Wacks(2143116) — 31/03/2021

Yes 10am tomorrow sounds good

William Hill — 31/03/2021

Steve said it was alright if we moved our tut time to an hour later

Andrew Boyley — 31/03/2021

I get that, but what I'm worried about is if my students get that. They're not as sharp as your group is :upside_down:

Je-Mé — 31/03/2021

I'm alright with that

William Hill — 31/03/2021

Oh I wouldn't worry. One of them replied to my message about the time asking what time the tut is:man_facepalming:

James Alence — 31/03/2021

sounds good

Joshua Wacks(2143116) — 31/03/2021

Hey guys, so I'm taking my laptop in  tomorrow (it's been having some problems) at 12. I'll hopefully be able to use another device while it's in, and be back by 1pm, for the meeting, even if I'm using discord on my phone. If I can't make it at 1 tomorrow I do apologise, 12 tomorrow is the only time I can take it in.

Je-Mé — 31/03/2021

I feel your pain. My computer has been misbehaving the last while as well

Joshua Wacks(2143116) — 31/03/2021

What's your computer been up to?

Je-Mé — 31/03/2021

The driver for the integrated graphics failed :upside_down: so now everything in my screen is extra large and my computer sounds like it's preparing for takeoff when I do anything too big :joy:
What's happening with yours

Joshua Wacks(2143116) — 31/03/2021

My laptop is length than a month old and every odd hour it'll crash with a BSOD, I have updated every driver known to man, partitioned the drives, run every hardware test available and even reformatted and reinstalled OS. All for it to crash randomly, so it must be hardware and the longer I wait the longer they'll say it's my fault I didn't bring it in. I'm trying to arrange a loan device that's why I have to go in at 12 tomorrow.
*less

Je-Mé — 31/03/2021

I've also had a huge battle of the drivers :woman_facepalming: it must suck for it to happen when it's brand new though :confused: hope you get it sorted

Joshua Wacks(2143116) — 31/03/2021

Can't you download a new driver from your integrated drivers website?
Thank you, let's hope for the best

Je-Mé — 31/03/2021

I have :joy: I have downloaded all the drivers and removed all the drivers and wiped everything and started over :rofl: it's been rough. Been phoning the support people for a whole month now and I finally got through today so hopefully it's the home stretch now


**1 April 2021**


Andrew Boyley — 01/04/2021

Fml I'm coming now. Just woke up

Je-Mé — 01/04/2021

https://www.clickworker.com/solutions/
clickworker.com
Our Solutions: copywriting, research, tagging & much more
Use the enormous potential of our international crowd and have your orders completed quickly, with high quality and reasonable price. Copywriting, ...
https://www.mturk.com/product-details
https://github.com/USCDataScience/supervising-ui
GitHub
USCDataScience/supervising-ui
Web UI for labelling dataset for supervised learning. - USCDataScience/supervising-ui

Je-Mé — 01/04/2021

I need to go for 5 minutes I'll come back now

Je-Mé — 01/04/2021

So in the drive link I sent Meetings/Client/Questions is the questions we discussed asking him 
 - which can be used as an agenda to reduce dawdling
https://www.g2.com/categories/data-labeling

Also found some more examples of what we're trying to build

01/04/2021

William Hill — 01/04/2021

Guys go to the Initial Questions doc
That's the agenda

Ireton Liu — 01/04/2021

i don't see it?

Ireton Liu — 01/04/2021

hey guys, we just need to plan a meeting for what we are going to use to build the platform

Luka Zatezalo — 01/04/2021

i think ppl want to have a meeting tomorrow to discuss what we should do
but maybe do one later today because of good firday but i dont mind whenever

Ireton Liu — 01/04/2021

i'm good for later today

Luka Zatezalo — 01/04/2021

same
i also just wrote some of the things jia told us to do in a notepad, like some of the specifications he wanted, its a little messy tho

Je-Mé — 01/04/2021

Later today at what time?
I'm happy to do today or tomorrow

Joshua Wacks(2143116) — 01/04/2021

Hey guys sorry I could not make the meeting how was it?

Je-Mé — 01/04/2021

How is @everyone feeling about a doing the meeting where we discuss what we want to do today/tomorrow

Je-Mé — 01/04/2021

It went well. If you want to check out the key points you can do so on the google drive

Andrew Boyley — 01/04/2021

I'm fine with today or tomorrow

Je-Mé — 01/04/2021
The drive is pinned in this chat and the doc is in meetings/client

James Alence — 01/04/2021

can only do late afternoon tomorrow or today

Ireton Liu — 01/04/2021

Same

Je-Mé — 01/04/2021

So those who indicated tonight as an option, what time?

Luka Zatezalo — 01/04/2021

im basically free all the time so doesnt really matter to me what ever is easier for everyone else

William Hill — 01/04/2021

We need to do the backlog refinement, which will take quite a few hours I think. It would be better doing it first thing one morning. And then we can tackle the Sprint Planning meeting that afternoon

William Hill — 01/04/2021

If we do today, I'm only going to be able to join at like 8

Ireton Liu — 01/04/2021

i'm good with 8 today

Luka Zatezalo — 01/04/2021

Same

Joshua Wacks(2143116) — 01/04/2021

I won't be able to do 8 today

Je-Mé — 01/04/2021

When can you do Joshua?

Joshua Wacks(2143116) — 01/04/2021

I can do anytime tomorrow, or until 7 this evening

Je-Mé — 01/04/2021

Looks like tomorrow is better then :joy: when? I'm up with the sparrows so I don't mind
I think @James Alence indicated he can only do in the afternoon?

James Alence — 01/04/2021

yeah, ill be away for most of the day tomorrow

Ireton Liu — 01/04/2021

will everyone be free on saturday?

Joshua Wacks(2143116) — 01/04/2021

Yes I am just working most of this Saturday. We can 12:30 though?

William Hill — 01/04/2021

Let’s do tomorrow afternoon then
2 o clock?

Joshua Wacks(2143116) — 01/04/2021

Good with me

William Hill — 01/04/2021

And we’ll to the sprint planning either later on Friday or Saturday

Je-Mé — 01/04/2021

I'm working all of Saturday - but I could do in the evening (from about 7)

Je-Mé — 01/04/2021

I can do that

William Hill — 01/04/2021

@James Alence is it alright with you if we do backlog refinement without you tomorrow morning? And then you can join for the Sprint Planning?
Ireton Liu — 01/04/2021

I can't do tomorrow afternoon either
XD

Je-Mé — 01/04/2021

Is tomorrow evening possible?
Is it just @Joshua Wacks(2143116) who can't make it this evening?

Ireton Liu — 01/04/2021

Works for me

James Alence — 01/04/2021

if needed that should be fine

William Hill — 01/04/2021

Only late in the evening

@everyone  we’re doing the Backlog Refinement at 9:00 tomorrow. We should run for quite a few hours. We’ll decide at the end of that when to do the Sprint Planning meeting. Is everyone fine with this?

Joshua Wacks(2143116) — 01/04/2021

Sounds Good

Ireton Liu — 01/04/2021

i still can only do tomorrow late afternoon/evening so have it without me, and i will catch up on the decisions

James Alence — 01/04/2021

me aswell

Ireton Liu — 01/04/2021

so let me give my input on it now

Ireton Liu — 01/04/2021

I see to options that we can potentially go with:

Frontend:

1. Flutter, which can build for android/iOS and web all at once which is pretty nice, but I'm not sure if the web version will look that well on desktops if we build it for mobile devices. Upside to this is that this is a fairly simple implementation, you build once and you are sorted for everything, plus flutter is very fast to make something with. Though with this implementation we probably wouldn't need to go down the Progressive Web App (PWA) route.

2. React/Vue/Angular, I'm not sure if anyone has actually used angular before, so that's probably the last option. So it's between React or Vue, obviously Andrew highly prefers Vue, and honestly I don't mind either so just let me know. 
(Though this is probably highly unlikely but if you guys decided to go with something completely different from these then please also updated me on the reason behind it)


Backend:

1. Firebase. Firebase is super easy to get started with, and with any cloud storage system, we don't have to set up our database structure, which is pretty nice. But firebase has a horrible querying system, Firebase currently does not allow full text search, so you can't query any substring

NOOOOO, i accidentally sent the message

anyways
Also, backing up/exporting data from firebase is a tremendous pain, Firebase doesn't actually have a functionality that lets you download all your data to like a .json file so  if we wanna do that we will have to write our own script to do that.

Ireton Liu — 01/04/2021

On the subject of cloud storage services, we can also look at AWS. I've never used it before so can't say much about it.

2. MySQL. Everyone here should be familiar with mySQL, so it that sense it's alright, but personally I don't like dealing with SQL, tho we can also use frameworks to make noSQL like queries. But if everyone decided that this is what we should use, or if this is the only option we have, then I'm not against it.

3. MongoDB. Mongo is much like firebase in terms of the Collection/document structure, mongo is a noSQL database and has really a well built querying system and console to work with. Though I haven't worked with it too much to really tell you guys about the downside i found.


Those are the database options that I see ourselves using.

Frameworks:

1. Nodejs. Nodejs is a javascript framework, has packages that makes working with mongo very easy. On top of that, I found building a rest api and routing with Express.js which is a node packages quite  intuitive.

2. Django. Haven't worked with django enough to say anything about it. Andrew and William are more familiar with it.

Other than that, the stack consisting of Mongo Express React/Vue/Angular and Node abbreviated to the MERN/MEAN/MEVN stack work together very well and is used very often, and we can find very comprehensive documentations and tutorials on how to work with them so i feel like this is probably the approach we should look at
If I said anything that's inaccurate or incorrect then please correct me.


**2 April 2021**


Joshua Wacks(2143116) — 02/04/2021

We were supposed to meet at 9am today right?

William Hill — 02/04/2021

Architectural Rubric
Attachment file type: acrobat
outline2021_dragged.pdf
125.12 KB
Attachment file type: acrobat
Sprint_1_Rubric.pdf
51.77 KB

Luka Zatezalo — 02/04/2021

Sorry I'm late power in my area been real screwy recently for some reason so just joining on my phone

Je-Mé — 02/04/2021

Summary of system,

Basic functionality
·         Desktop application
·         Just login and one image with a selector to start
·         Login functionality
o   Job posters (submitting of data)
o   Job acceptors (Tabs – available/accepted/completed jobs)
·         Accept job
o   Test labels available and specified by client (including an “other” label if the thing they are looking for is not in the image)
·         Receive points for labelling – only images – not real money right now
·         Ratings (peers and/or system) – to validate
More advanced
·         Good user experience for multiple screen sizes
·         Include other data types (text, audio, video etc) to be labelled
·         Using ratings for other things, like to scale
o   the reward – this might mess up the math
o   the confidence level
o   A threshold for data being sufficiently labelled based on ratings
·         Break tasks into smaller pieces and split the reward between them
o   Possibly break the tasks into small, medium and large tasks and assign a time commitment to each one
·         Some labelled (10%) and some unlabelled data (90%) for verification
·         Time limit on the data labelling
·         Give prize to whoever finishes labelling it first (not sure this is a good idea because I feel like it encourages slopiness)
·         Instructional video for how to label the data on the labeller side of the page
·         ‘velocity’ value for each batch based on difficulty
William Hill — 02/04/2021
https://foodninja-8d63a.web.app/
Luka Zatezalo — 02/04/2021
achievements and medals based on work and "goodness"
level system.
person limit per job.
give ratings based on preformance.
preformance rating.
radio buttons for choices, reduce wrong probability
can assign weights, more credible people are weighed more and less credible people are weighed less.
mark a job only as complete when the job is done to stop people from holding all the jobs.
bonus reward come from like the our server side rather than from the client as other wise the balance of points will not check out at the end.
(label data offline and cache it, and upload it, app functionality.)
Q: lose crediblity from wrong decisions to get rid of trolls and randoms guess.
William Hill — 02/04/2021
A story is often written using a standard format such as "As a <role>, I want <feature> so that <reason>."

William Hill — 02/04/2021

@dev we're meeting at 20:30 tonight to make a start on the Sprint Planning meeting planning. It should run for a couple of hours and then if we need to continue at some other time, we can

Luka Zatezalo — 02/04/2021

im having people over for dinner and we havent started making dinner yet :sweat_smile: , gonna start now so might end up being a little late
or soonish rather

Joshua Wacks(2143116) — 02/04/2021

https://www.jetbrains.com/webstorm/download/download-thanks.html?platform=windows
JetBrains
Thank you for downloading WebStorm!
WebStorm is a powerful IDE for modern JavaScript development, perfectly equipped for building applications with React, Angular, Vue.js and Node.js.


**4 April 2021**


Je-Mé — 04/04/2021

@dev I'd like to schedule a meeting with our supervisor for Friday the 9th at 13h00. Please react with a :thumbsup: if you are happy with that. When I have 7 :thumbsup: s I'll book. I would prefer to do so before the end of the weekend to lock in the time.

Je-Mé — 04/04/2021

Booked and invitation sent out


**5 April 2021**


William Hill — Yesterday at 11:38

Hey everyone, over the weekend, I’ve been learning about express, mongo and rest APIs. And I plan to implement some of the login API today. In terms of problems, I’m finding it a bit difficult juggling the projects requirements with all our other university work

Andrew Boyley — Yesterday at 12:20

Over the weekend I checked to see what the LAMP server is capable of. Today I plan on setting up the skeleton of the repo. I'm struggling with the idea of not being in control of every part of the project

Ireton Liu — Yesterday at 12:41

I looked into writing unit test for frontend and backend. I can't decided on which framework to use. Today I'm looking into containerization on the LAMP server to set up the MEVN stack.

Joshua Wacks(2143116) — Yesterday at 12:46

Over the weekend I researched and installed Vue and Vuetify. Then I set up a basic login page. Today I'm going to look into how all the different UI components of Vuetify work. I'm struggling to make sure I write good code that not only I understand but everyone in the team can understand and then use.

Je-Mé — Yesterday at 18:55

Over the weekend I've been learning about APIs, Express.js and how the MEVN stack fits together. Today I'm going to try to make a interact with an existing API and if there is time try to make a basic API. The problems I've been experiencing is that I'm a bit short on time but I have addressed it and will have more time available going forward.

Luka Zatezalo — Yesterday at 18:58

over the weekend i looked into writing unit test, and have asked people in the industry what is the best way to use scrum and how to write good unit test,
I have also been experiencing shortness on time

William Hill — Yesterday at 19:04

Hey Ireton, do you mind sitting with me and helping me get some backend tests up and running?

Ireton Liu — Yesterday at 19:05

Sounds good, when should we do it?

Luka Zatezalo — Yesterday at 19:08

just want to say, i spoke to a few people who use scrum for work and they said that it is people write test for their own code because they know how it works the best so itll be easier for them to write it
so maybe something we can maybe think about doing in future scrum plannings
like rather pair 2 people to do the login and both of them code both the login and the test for them

Je-Mé — Yesterday at 19:10

Okay :thinking: I definitely think we can try something like that in the future
Do you think we'll be alright to stick with doing things the way we've done so far

Luka Zatezalo — Yesterday at 19:10

for now i dont think it is very complicated so i think it's fine for now but difintely something to consider for the future

Je-Mé — Yesterday at 19:11

I agree. Thank you for mentioning it

Ireton Liu — Yesterday at 19:15

Right now everyone is still learning the ropes, so everyone can get a bit of understanding in all aspects, but in the future we should specialize in a specific domain rather than working with bits and pieces from every part of the project.

Luka Zatezalo — Yesterday at 19:16

i agree

Alex Vogt — Yesterday at 19:23

Over the weekend I checked out and installed vue.js and today I toyed around with it to familiarize myself with it but today I could not get a basic home page set up properly as I was traveling back home most of the day

James Alence — Yesterday at 19:43

Over the weekend I'v briefly looked at mongodb and its basic setup although i am still waiting on the database itself to be created so that i can setup the users within it

William Hill — Yesterday at 20:35

Definitely

William Hill — Yesterday at 20:36

This makes sense. Especially considering that we need to write the tests so we know what functionality to include in our code for that task


**6 April 2021**


Joshua Wacks(2143116) — Today at 09:30

Yesterday I researched more features offered by Vuetify to incorporate into the login UI. Today I will setup the git environment posted by Andrew. I am struggling to find time to work on this everyday and focus on all my other uni work.

Andrew Boyley — Today at 09:34

Yesterday I waited for power to come on it did not. Today I will set up the CI and try figure out how it works at the same time. I'm also struggling to balance everything.

Ireton Liu — 06/04/2021

Yesterday I researched using the mocha framework for backend unit testing. Today I will work with William and integrate some of it into the backend. Also struggling with time management.

Andrew Boyley — 06/04/2021

Speaking of, the FE uses mocha and chai

Ireton Liu — 06/04/2021

Well then that's perfect

William Hill — 06/04/2021

Yesterday, I built a skeleton for the API and today I'm working with Ireton to get the testing in place before I start fleshing out the API. I'm currently struggling with not going down rabbit holes, especially with testing, because my word:weary:

Alex Vogt — 06/04/2021

Yesterday I played around with vue.js and today I am going to start on the home page from the repo, just struggling with balancing uni with the project and other commitments :weary:
James Alence — 06/04/2021

Since we dont know if we are using the lamp server yet I have set up a mongodb database locally for now and will try connect it to the frontend once thats done. I have also looked at a tutorial on connecting to a mongodb database through node.js

Je-Mé — 06/04/2021

I spoke to Rylan about that. He said I need to ask Shun to make a virtual machine for us - not sure how long that will take. My tutor friend says it took a month in their group (which is super long)

I'll ask when I ask if we can have one how long it'll take

Je-Mé — 06/04/2021

Yesterday I tried to understand the MEVN stack and APIs. Today I played around with API calls and spoke to the relevant people about getting our stuff on the LAMP server. My obstacle at the moment is getting the server stuff sorted so we can deliver something end if sprint

James Alence — 06/04/2021

ok I see, well for now I don't think an entirely functional database id necessarily for the first few steps of our product. Even if it takes a month to set up i think there's plenty we can do without it for now

I still need to understand exactly how the api and MEVN works, I've messaged William to see if we could organize a call to talk about it

Je-Mé — 06/04/2021

I'd actually like to join that call to make sure my understanding that I've built up is correct
If you don't mind

James Alence — 06/04/2021

cool, I'll let you know when it happens then

Je-Mé — 06/04/2021

Thank you

William Hill — 06/04/2021

Definitely. We’ll still have all the functionality and can make sure it’s working with tests. We just won’t be able to communicate between front and back end, so we won’t have a live product yet

William Hill — 06/04/2021

Are you happy to do it after our meeting tomorrow morning?

Luka Zatezalo — 06/04/2021

learned basics of mongodb so that using the database will not be new and hard to use, also looked what frameworks could be good for writing unit tests

James Alence — 06/04/2021

@William Hill sure, before or after the meeting with the rest?

William Hill — 06/04/2021

After. I don't think the meeting will take long

James Alence — 06/04/2021

sounds good

@Je-Mé that good with you?

Je-Mé — 06/04/2021

Yeah I'm good with that thanks :blush:

**7 April 2021**

William Hill — Yesterday at 13:33

Yesterday, I worked with Ireton to research API testing methods and implemented some basic tests. Today, I’m working with James to build the user database model and update the user endpoint to use this model. I am still struggling a bit with time management, but I’m starting to get a grip on it

Ireton Liu — Yesterday at 14:01

Yesterday, I worked with William on what he just mentioned. ATM the task assigned to me in the sprint planning can't  be completed due to us not having the right permissions on the Wits lamp server. So I'm currently struggling to find something to do.

Andrew Boyley — Yesterday at 14:35

Yesterday I implemented the FE CI. Today I removed the vuetify boilerplate and showed everybody the basics of Vue. I'm struggling to find time to relax lol

Je-Mé — Yesterday at 15:50

Yesterday I played around with API calls and spoke to the relevant people about getting our stuff on the LAMP server. Today I attended Andrew's Vue crash course, met with William and James to understand how the API and the DB fit together and read up on the axios documentation for API calls that Andrew mentioned. I will also be making sure the local repo is set up properly on my side tonight. Currently my obstacle is the slow response times of the LAMP people coupled with my computer's misbehaviour.

Luka Zatezalo — Yesterday at 20:21

watched a tutorial on node.js and tried to set up mocha and chai

James Alence — Yesterday at 20:29

I met with William this morning to better understand the basics of the API and this afternoon I attended Andrew's vue extravaganza and this evening i met with william again to properly learn the process of setting up object models in node for mongodb databases

Alex Vogt — Yesterday at 20:32

Today I recloned the repo and watched andrews crash course or as put better by James, Andrew's extravaganza. And I also read through alot of the vue.js documentation

Joshua Wacks(2143116) — Yesterday at 20:37

Today I connected to the VCS, watched Andrew's crash course tomorrow I plan to start on the sign up page and I'm struggling to find time to do all this

**8 April 2021**

William Hill — Today at 12:16

Yesterday, I worked with James to build the User model and started writing more robust tests for the user endpoint. Today, I'm going to finish up those tests and hopefully start fleshing out the api to pass the tests. One of my problems was not having time to also research and implement file handling for the profile pictures, but Ireton has kindly agreed to help with that :slight_smile:

Andrew Boyley — Today at 13:00

Yesterday I introduced Vue to everybody. Today I helped set up the login screen and BE CI. I'm struggling to understand testing and CI at the moment

Joshua Wacks(2143116) — 08/04/2021

Yesterday I added some more features to the login screen , today I will start and finish the sign up ui. I am struggling to understand testing.

William Hill — 08/04/2021

I've got a pretty good handle on testing over the past couple of days, so I'd be happy to have a call and run through the principles and how to go about it. Obviously, everything I know is quite backend-oriented, but it should be quite similar to the frontend

Joshua Wacks(2143116) — 08/04/2021

Yes that'll help a lot, can we do sometime this afternoon?

William Hill — 08/04/2021

Could we possibly do later this evening? I'm a bit jam packed this afternoon

Joshua Wacks(2143116) — 08/04/2021

I am jam packed this evening haha , but let's try tonight

William Hill — 08/04/2021

Or we can do the morning?

Joshua Wacks(2143116) — 08/04/2021

That will be much better

Luka Zatezalo — 08/04/2021

for end to end testing i was told that cypress is one of the best

so busy looking into that now

William Hill — 08/04/2021

8:30?

Ireton Liu — 08/04/2021

Yesterday, I did not do anything constructive due to reason mentioned yesterday. Today I will work on file handling and storage on BE. Again struggling to manage the amount of work that needs to be done for uni.

Luka Zatezalo — 08/04/2021

today i looked into end to end testing and spoke to a few people in industry and they recommend that i use cypress, so i looked into some tutorials for that

Je-Mé — 08/04/2021

Yesterday I attended the vue crash course, today I dealt with sprint documentation and started playing around with API calls for the application. My biggest obstacle at the moment is staying focused on one thing

Alex Vogt — 08/04/2021

Today I couldn't get much work done for the project as I would of liked as I had to focus on uni today as I've fallen a bit behind but I completed the home page, I just need to create a test for it and then push it to the repo

James Alence — Yesterday at 01:22

Today ireton taught me more about how to use git, I can't work on connecting the front-end ui and the api yet since they're in separate repositories

Luka Zatezalo — Yesterday at 01:22

Today ireton also taught me how to use git better

i also cant really test my code to see if the tests are working because the front end and back end arent connected

**9 April 2021**

Ireton Liu — Yesterday at 18:38

Today, I added some basic tests to the sign up screen that checks if the UI elements exists in the DOM, I've pushed this update to a new branch called signup_tests. Struggling to understand what makes a test meaningful and what makes it redundant.

James Alence — Yesterday at 19:54

Today I watched a bunch of tutorials on vue and put everything on the signup screen into a JSON object, next i just need to see if i can POST it to a local Mongodb database

Joshua Wacks(2143116) — Yesterday at 20:36

Today I setup the tests for the login screen and finished the ui of the sign up screen. I will continue to make the tests for the login screens more extensive

Je-Mé — Yesterday at 20:59

Yesterday I started playing around with API calls for the application. Today I cloned the server so that I can try and make API calls and test them locally. I also started implementing the functionality for the Login Screen. As before, staying focused on one thing is an obstacle for me but I'm working on it.

Luka Zatezalo — Yesterday at 21:01

also tried to set up cypress on my local machine to try get some e2e working but am having trouble

will continue with it tomorrow

Alex Vogt — Yesterday at 21:38

Today I made the test for the home page but unfortunately I could not push to the repo since I don't have the perms to do that :smiling_face_with_tear:

William Hill — Yesterday at 22:48

Yesterday, I finished the tests for posts to /user. Today, I'm going to write the tests for the other endpoints. I was struggling with a lack of sleep, but a cat nap this afternoon fixed all of that :slight_smile:

Joshua Wacks(2143116) — Yesterday at 23:22

In your experience what's the right amount of time for a good nap? :thinking:

Je-Mé — Today at 09:01

It depends on what you're trying to do.

Quick energy: 10-20 min
Short-term energy: 30-60 min
Longer-term energy: 90 min (which is a full REM cycle so you feel more rested afterward)


***

Link to our meetings: [Sprint 1 Recordings](https://drive.google.com/drive/folders/1emM-mXdWMMs6oBq98GpL9vKkTT5Ev3_J?usp=sharing)