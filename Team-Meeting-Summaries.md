# Team Mbappe – Meeting Minutes 
**Course:** CMPUT 301

### **Date:** October 7, 2026: 

### 1. Discussion with TA
- Reviewed the requirements and deliverables for Project Part 2.
- Discussed organizing user stories using GitHub Issues, including acceptance criteria, risk levels, and story points.
- Went over the expectations for UI mockups, storyboard sequences, and CRC cards.
- Discussed using GitHub Wiki to document meetings and project deliverables.
- TA clarified that weekly meeting summaries should track team progress and individual contributions.

### 2. Team Plan Until Next Meeting
- Organize user stories into GitHub Issues and create a Kanban board.
- Identify features for the Half-way Checkpoint milestone.
- Work on UI mockups and storyboard diagrams.
- Identify important classes and prepare CRC cards.
- Keep GitHub documentation updated.

### 3. Additional Notes
- Project Part 2 is be due on October 20, 2026.

## Date: October 14, 2026

* Attendance: missing lab affects participation grade for group.
* GitHub feature: can make an issue dependent on another issue so that you cannot remove the base issue without first dealing with the issue dependent on it.
* Can decompose user stories into components for halfway point.
* UI mockups and storyboards are closely related; should converse together.
* Documentation is not super strict for now; full documentation expected for the final part.
* Can add a “wow factor” to the project to gain a 2% bonus. Consider the suggestions provided.
* Part 3 demo: may have deducted marks if halfway point is not reached and problems appear throughout the demo.

### Group comments:
- Ritesh: Worked on CRC cards throughout the past week. Planning on finishing CRC cards over the next week and talking with other group members. Using own interpretation to make CRC cards. 
- Kavin: Finished user stories and admin stories over the past week.
- Robin: Also worked on user stories and admin stories over the past week.
- Abhishek: Worked on UI mockups throughout the past week. Also explored what kinds of campsites would be relevant for our app. Will continue to work on the UI mockups in the next week.
- Hasan: Did not have a chance to work throughout the past week. Will work on storyboards throughout the following week.

## Date: October 21, 2026

* One way to organize which issues should be done by who (for the halfway checkpoint) is to look at the storyboard sequences.
* Might approach organization of issues with FCFS for initial division, but afterward, division should be done by which issues are related to issues each person has already addressed.
* Link issues with PRs so that closing a PR will close all issues linked with it at once
* Do regular commits; avoid a monolithic commit towards the end of the deadline
* Issues can be assigned to an assignee directly on GitHub
* Make sure to use GitHub tools
* One person may be a scheduler for group meetings; many approaches can be taken for this (e.g. one constant scheduler, rotating schedulers per week, etc.)
* 25 issues is sufficient for the halfway checkpoint given 50 or 51 total issues (we have 60 currently, so may need to add a few more to the halfway checkpoint)
* Issue delegation should take into account the priority of issues
* Communicate between group members regarding how busy each person is in a given time period to plan accordingly
* Add kdoc comments to files describing what the file does
* Add kdoc comments for classes/methods used often as well
* Add test cases for files and frequently used classes and methods
* UML diagrams must be submitted for part 3
* Current diagrams must be updated to keep track of what the implementation actually look like (specifically the CRC cards and storyboard sequences; UI mockups likely do not need changing)
* Customers may make changes to the problem description; must update issues to match changes
* The project manager (Connor) will let us know if any changes are made to the problem description
* Organization would be helpful, such as weekly PRs which get merged into main by the end of the week
* Demo requires basic implementation; bugs are alright
* Infrastructure changes (i.e. new methods) should be documented in the CRC cards; the lack of use of a specific class may not need to be documented
* Current issues marked for the halfway checkpoint are those that are necessary for a rudimentary app


## Date: October 28, 2026

* README and LICENSE is currently in the wrong repository
* What was done in lab 8 (CI file, TDD testing) has to be set up for the group project
* Need to work on converting basic CRC cards to UML to gain a basic start
* Need to create an empty project and push it onto the repository
* UML should be used as an organizational guide; if anything changes from there, this can be communicated with the group
* For important issues, focus on getting documentation done early. For less important issues, some missing documentation may be okay, as long as it is completed by part 4
* Connor will send a checklist with the deliverable requirements a week before the deadline

## Date: November 4, 2026
* Discussion today will focus on what the plan is for the next three days (Project Part 3 due on Friday)
* Write documentation for the work you complete
* Most of the work was organized based on how busy each person was.
* All potential blockers (for Project Part 3) should be taken care of.
* Changing UI colouration helps set our group apart
* Met on Friday (October 30, 2026) to distribute tasks/issues to each group member; this should be included somewhere in the wiki (such as pages mentioning what was completed by the end of each sprint)
* Try to avoid completing requirements in bulk towards the end, as clients may expect fast development as a result
* Project mark is largely dependent on consistency. One instance of inconsistency is alright, but being consistently inconsistent can affect the grade.
* Should include general plan for a sprint somewhere, probably on the wiki, which can show that the team has scheduled work ahead of time
* Don’t make a last minute push! If something breaks as a result, that will be taken into account for grading for Project Part 3
* Project demonstration for Project Part 3 will occur sometime between Friday and next lab (Wednesday after reading week); will most likely happen during next lab
* Issues can be moved from halfway checkpoint if necessary; leave a comment stating this was done in this case
* GitHub usage has been good; be consistent with this in the future
* Do frequent commits
* Relative quality will be more focused on code after halfway checkpoint
* Minor implementation issues can be overlooked if we have met the relative quality benchmark
* Ensure anonymous signup is implemented; can extend with Google/email signup
* The demo will be based on what is in the repository at demo time as opposed to what is submitted for Project Part 3
* Labs 9 - 11 are just lab meetings; no participation exercises

### Group comments:
* Robin: worked on lottery setup, specifically opening a lottery. Tests were being run while issues were being addressed. Also developed a program that automatically runs draws from lotteries; disabled for now
* Kavin: Took an issue from Hasan due to time constraints, did other early issues (campsite reservations)
* Abhishek: Firebase setup, UI colouration
* Ritesh: Worked on entrant browsing; plans to complete by tomorrow night
* Siddh: Was busy throughout the week due to a midterm, will work on the lottery engine in the next few days
* Hasan: Was busy throughout the week due to a midterm, will work on campsite reservation issues

## Date: November 18, 2026
* API key is currently visible publicly in GitHub, which is problematic
* Add all test cases into the same workflow so all tests run together at the same time
* Need to make decisions regarding message UI; in particular, should a user see all DMs in one section, or should it be separated based on the campsite the owner corresponds to
* Move all team meetings into one wiki page
* Due date for Project Part 4 is November 30th

## Date: November 25, 2026
* UI for wow factor may be a bad idea because it would have to be very innovative (AI can be very good at making UI, so we would have to make something more unique)
* Can introduce replies/threads to specific messages for message wow factor
* Map wow factor would require showing some radius (which the user can change) around where the user is and which campsites are available within that radius
* For radius, use a built-in map instead of using Google maps
* Need to be able to set up within 90 seconds for demo
* May want to write some sort of script going through the most important user stories to show
* Everyone should have a general idea of the app and its implementation for the questioning period of the demo
* Update the UML, mockups, and sequence diagrams in case some new classes/functions have been introduced since part 3; updates are only necessary for major changes, but minor changes (such as text) do not need to be accounted for
* Include tests/kdocs
* Demo should be focused on trying to sell the app to potential customers; backend implementation (such as Firebase) does not need to be discussed
* Everyone needs to have some sort of role in the demo; not everyone needs to talk, as long as everyone is doing something meaningful to the demo
* Speaker should be centred in the stage
* Do some testing to ensure all functionalities are implemented correctly

