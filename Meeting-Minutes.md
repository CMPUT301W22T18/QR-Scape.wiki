# Jan 29 12:00
## Items for Discussion
* Scrum practices
## Minutes
* decided next meeting for 4 pm Feb 2
* started meeting minutes template
* Harsh was designated scrum master
	Responsible for scrum practices, enforcement of scrum 
* Ty was designated Product owner
	Liaison between TA’s and team, managing product backlog, quality assurance
* Dallin was designated Developer lead
	Leading development team, deliver product
* Selwyn was designated Business Analyst
	interfacing with customer/client, ensure development targets are met
* Kash designated Developer
	develop software, implementing features
* Kiran designated Product tester
* assemble test cases, ensure product functionality
* Assigned user stories
* Harsh
US 01.01.01
US 01.07.01
03.01.01
US 06.01.01
US 08.02.01
* Selwyn
US 01.02.01
US 02.0X.01
US 03.02.01
US 07.01.01
US 09.01.01 
* Ty
US 01.03.01
US 02.02.01
US 04.01.01
US 07.02.01
US 09.02.01 
* Dallin
US 01.04.01
US 02.03.01
US 04.02.01 
US 07.03.01
US 09.03.01 
* Kash
US 01.05.01
US 02.04.01
US 05.01.01
US 07.04.01
* Kiran
US 01.06.01
US 02.05.01
US 05.02.01
US 08.01.01

* User story format
problem description:
risk: low , med high
difficulty: 0-5
created by:

# Feb 2 16:30
## Items for Discussion
* Review Backlog
* Lab Exercise 
* User interface mockups
* StoryBoarding

## Minutes
* reviewed backlog, all present missing some details for Harsh and Kash
* Proposed color schemes 
* Decided necessary screens for storyboarding
* delegated UX design 

# Feb 5 12:00
## Items for Discussion
* Review ui design
* Assemble storyboard

## Minutes
* Introduced Scrum Meeting Template
* Discussed ui design mockups
* Picked Selwyn color scheme, dallin icons, Kiran purple accent, Home bar with 5 icons
* Assigning features
* Player Profile: Harsh, Kash
* Game QR Codes: Dallin Selwyn
* Player QR Codes: Kiran

* To ask TA about viewing other players profile, do you need player QR code to view player stats


* Classes For CRC:
* Player
* Home 
* Profile
* Location
* Collection -> detailed QR view(optional)
* Score
* Owner 
* Search
* Scanned Code
* Comment
* Camera
* Navigation Bar
* OtherPlayer Profile
* Filter

# Feb 9 16:00
## Items for Discussion
* Finish Backlog items in the project tab, then convert these to issues
* Finish any unfinished storyboarding and upload this document to GitHub
* Make CRC cards and upload these to GitHub
* Brainstorm & record questions about the user stories that the product owner can take to the client(the prof)
* Discuss doing review sessions as a portion of our meeting 

## Minutes
* Finished CRC
* Exported Mockups and StoryBoards
* Finished converting project to issues

* Classes For CRC:
* Player
* Home 
* Profile
* Location
* Collection -> detailed QR view(optional)
* Score
* Owner 
* Search
* Scanned Code
* Comment
* Camera
* Navigation Bar
* OtherPlayer Profile
* Filter


# Feb 12 12:00
## Items for Discussion
* Finish any unfinished storyboarding and upload this document to GitHub
* Make CRC cards and upload these to GitHub
* Choosing which user stories will be handled before the halfway point
* Discuss doing 3-5 minutes review session after completion of a user story as a portion of our meeting 

## Minutes
When implementing, put toasts for non implemented features
Always take out branch with feature name, pull request for code review

* Stories to add:
* US 01.01.01
* As a player, I want to add new QR codes to my account.
* US 01.02.01
* As a player, I want to see what QR codes I have added to my account.
* US 01.03.01
* As a player, I want to remove QR codes from my account.
* US 01.04.01
* As a player, I want to see my highest and lowest scoring QR codes.
* US 02.01.01
* As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object.
* US 03.01.01
* As a player, I want to be able to generate QR codes so that other players can scan my QR code to see my game status.
* US 04.01.01
* As a player, I want a profile with a unique username and my contact information.
* US 04.02.01 
* As a player, I do not want to log into my application using a username and password as my device can identify me.
* US 05.01.01
* As a player, I want to search for other players by username.
* US 06.01.01
* As a player, I want to see a map of geo-locations of nearby QR codes.
* US 07.01.01
* As a player, I want to see game-wide high scores of all players.
* US 07.03.01
* As a player, I want an estimate of my ranking for the total number of QR codes scanned.
* US 07.04.01
* As a player, I want an estimate of my ranking for a total sum of scores of QR codes scanned.
* US 08.01.01
* As a player, I don’t want the actual code recorded. E.g., so I can scan and score my vaccine passport.
* US 08.02.01
* As a player, I want to be able to decline recording geolocation for privacy reasons.

# Feb 15 19:00
## Items for Discussion
* Assign stories
## Minutes
* Dallin: US 04.01.01 as a player, I want a profile with a unique username and my contact information.

* Harsh: 
* US 01.01.01 
* As a player, I want to add new QR codes to my account.
* US 02.01.01
* As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object.
* US 03.01.01
* As a player, I want to be able to generate QR codes so that other players can scan my QR code to see my game status.
*  
*  
* Kash
* Selwyn: US 05.01.01 As a player, I want to search for other players by username.
* Ty: US 01.03.01

* Kiran:
* US 07.03.01 As a player, I want an estimate of my ranking for the total number of QR codes scanned.


# Feb 19 20:00
## Items for Discussion
* Set up database
* Discuss progress
## Minutes
* Present work done so far

* 	Each user story can be placed under right place ( create class and just name it)

* 	Set up database
* Storage
> * Users -> login info ->(username,contact info) { password: private token to recognize the device}
> * QR codes collection-> rad char for QR code
> > * Collection of codes, 
> > * Access someone’s gamestatus - same QR code for everyone
> * Location ….. Continue 

# Feb 25 16:00
## Items for Discussion
*  Catch up on progress
## Minutes
* Dallin - Worked on login
* Ty - Opened Pull request for branch
* Harsh finished templates for visual design
* Harsh started scanning QR code functionality


# Feb 27 16:00
## Items for Discussion
## Minutes
* Discussed progress on tasks
* Filled in Kiran on last meeting
* Clarified layout branch in repo
* Dallin will start profile
* Dallin needs someone to confirm pull request later
* Need clarification on how QR codes store associated image
* Kiran to look into orderby on firestore
* To ask TA about social code specifics, should you have permanent privileged view
* Single implementation is fine 
* To ask TA about qr code scanning, should everyone scanning a code have the same score, and can a qr code have multiple geotags
* Can have multiple GEOTAGS per code
* Can’t assume uniqueness
* Should be same score for same code
* Only can receive points once for a code

# March 10 16:00
## Items for Discussion
* plan next meeting
* roundtable 
## Minutes
* fixed many merge conflicts
* need to merge harsh project into main
* need final documentation
* picked next meeting for saturday 10:30

# March 12 11:00
## Items for discussion
* Integrate branches
* Finish documentation
* finish javadocs
## Minutes
* verified Integrated branch
* Added licensing information
* updated aesthetics
* updated UML
* Worked on QRClass
* Worked on score activities

# March 15
## Items for discussion
* assign new user stories
* new practices
* organize next meeting
## Minutes
* Weekly integrations
* Designated reviewers for each pull request
* Encourage smaller feature pushes
* Uses tasks on issues
* More frequent and smaller meetings
* Meetings for individual tasks

# April 1
## Items for discussion 
* decide on color schemes
* update progress on tasks
* merge pull requests
## Meeting minutes
* merged all pull requests
* had conflict errors, had to revert change
* picked new blue color scheme
* distributed remaining tasks

# April 2
## Items for discussion
* script presentation
* demo to TA
## Meeting minutes
* decided script for presentation
* delegate speaking roles
* got advice from TA
* delegated finishing touches

# April 3
## Items for discussion
* record demo video
* merge tests
* delegate remaining tasks
## Meeting minutes
* record video
* fixed two bugs
* delegated UML, Storyboarding, generate javadocs