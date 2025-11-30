# Sprint 1: October 7 - 14

## Planning Meeting
### CRC Cards: Wren, Alex, and Travis
- Brainstorm a list of classes that we need for the project
- Assign responsibilities to each class
- List collaborators, if applicable, to each class
- Estimated Time: 5 hours as a team
### Product Backlog: Maheen, Aliha, and Sarah
- Assign labels to each user story:
    - Story Points (1-7): indicate how much time, effort, and resources the story needs
    - Risk Level (Low, Medium, High): indicates how important each story is to the overall function of the app
    - Release Checkpoint (Halfway or Final): determine which user story should be release at each respective checkpoint
- Maheen will handle the 01.xx stories, Sarah will do the 02.xx stories, and Aliha will complete the 03.xx ones.
- Estimated Time: 1-2 hours per person

## Sprint Retrospective
### What went well:
- Everyone finished their assigned tasks, and we now have a good idea of how we will move forward in the project and actually begin implementing it in Android Studio. 
- We also have a clear idea of what functionality we'd like to have in the app by the halfway release (project part 3).
### What could be improved:
- Our program has a lot of classes outlined in the CRC (low cohesion), so we might need to go and review those

## Sprint Review
### Work Completed:
- The CRC Cards were created and filled in
- All important labels were assigned to each user story in the product backlog
### Work Not Completed:
- N/A

# Sprint 2: October 14 - 21

## Planning Meeting
### UI Mockups (with estimated time):
- Each member will be responsible for certain fragments:
    - Alex: Invite, Profile (1-2 hours)
    - Sarah: Find Events (1-2 hours)
    - Wren: Joined Events, Administrator, Organize Events, Send Notification (2-3 hours)
    - Maheen: Event Details (1-2 hours)
    - Travis: QR Scanner, Organizer Event Details (2-3 hours)
    - Aliha: Organizer Event Edit Details, QR Generator (1-2 hours)

### Storyboards (with estimated time):
- Each team member will work on certain storyboards:
    - Maheen: Bottom App Bar Navigation, Join Events, Leave Events (3-4 hours)
    - Wren: Create Events and Edit Events (2-3 hours)
    - Travis: View Organizer's Event Details (1-2 hours)
    - Alex: Profile and Event Invitation (2-3 hours)

## Sprint Retrospective
### What went well:
- Once again, everyone completed all their assigned tasks, and we designed very detailed and robust UI Mockups & Storyboards that give us a clear vision of how our app will look like, and how user interactions will work.
### What could be improved:
- Our team and the TA actually missed the portion about the acceptance criteria in the product backlog, so we will have to return to that and implement it
- We need to create a GitHub wiki for our project where all of our deliverables for each project part are clearly organized.

## Sprint Review
### Work Completed:
- UI Mockups for every fragment
- Storyboards for core user interactions, such as using the bottom app navigation bar and creating/editing events
### Work not completed:
- As mentioned above, the acceptance criteria for the stories in the product backlog still needs to be completed.

# Sprint 3: October 21 - 28

## Planning Meeting
### Add Acceptance Criteria to Product Backlog (Maheen, Sarah, Aliha):
- Like before, Maheen will handle the 01.xx stories, Sarah will do the 02.xx stories, and Aliha will do the 03.xx stories.
- Estimated Time: 1-2 hours per member

### Create a GitHub Wiki:
- Maheen and Sarah will create the Wiki, including a home page, and separate pages for the different deliverables of each part so far.
- Estimated Time: 1-2 hours

### Begin Coding:
- Alex will create GitHub actions for testing, building, and javadoc deployment (1-2 hours)
- Alex will also integrate Firebase into the app (1-2 hours)
- Wren will create the bottom navigation bar and implement empty placeholder classes for core functions (2-3 hours)
- Travis will create the Role Enum class, along with a CRC card for it since it's a new addition (1-2 hours)

## Sprint Retrospective
### What went well:
- Everyone finished their assigned tasks, and we now have a consistent navBar and stack that handles our various screens
- We also have roles created, and Firebase ready to use
### What could be improved:
- This week was a bit slower due to team members having several midterms

## Sprint Review
### Work Completed:
- Product Backlog is complete
- GitHub Wiki was created and is up to date
- GitHub actions / CI development
- NavBar (basic implementation for entrants), Roles, and Firebase
### Work Not Completed:
- N/A

# Sprint 4: October 28 - November 4

## Planning Meeting

### Backend Classes:
- Maheen: Organizer, ~~Organizer Controller~~ (deprecated), and relevant tests (2-3 hours)
- Travis: Invitation, InvitationController, User, UserController, and relevant tests (3-4 hours)
- Wren: User, UserController, and a Development environment (separate firebase) (3-4 hours)
- Aliha: Event, EventController, and relevant tests (2-3 hours)
- Alex: Device-based id generation (1-2 hours)
    - Closes [US 01.07.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/20)

### Frontend Classes:
- Sarah: xml files for find events, join events, invite events and event summary (2-3 hours)
- Alex: xml and java files for profile fragment (1-2 hours)
    - Closes [US 01.02.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/6), [US 01.02.02](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/7)

## Sprint Retrospective
### What went well:
- We were able to complete a lot of the backend models and controllers, allowing us to move on to the next step (making layouts and adding functionality)
### What could be improved:
- We had some issues with the Controllers lacking encapsulation, which Wren was able to work on and resolve. Moving forward, we will all try to follow better programming practices, especially encapsulation, so this doesn't happen again.

## Sprint Review
### Work completed:
- User, Invitation, Event, and Organizer models, controllers, and tests
- Basic Profile implementation (can edit fields).
- xml for finding events
- xml for the user's joined events
### Work not completed:
- N/A
### Current system state:
- We currently have basic navigation from fragment-to-fragment using the NavStack on the user (entrant) side. Some fragments, such as the QR Scanner, as blank with placeholder text since their xml isn't implemented yet, but joinEvents, eventHistory, and profile fragments all have layouts, with the last one having functionality as well.

# Sprint 5: November 4 - 18

## Planning Meeting:

### Complete User Stories Marked for the Halfway Checkpoint Release:
- Implement Find Events and Event Details to enable sign up:
    - Handles: [US 01.01.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/2), [US 01.01.03](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/4), [US 01.06.02](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/19)
    - Estimated Time: 10 hours
    - Assignees: Maheen, Travis, Sarah
- Implement User Event Summary to allow the user to see the events they've signed up for, and let them choose to leave the waiting list:
    - Handles: [US 01.01.02](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/3)
    - Estimated Time: 10 hours
    - Assignees: Sarah, Travis, Alex
- Implement QRScanner Fragment to allow the user to scan QR Codes and view event details from there:
    - Handles: [US 01.06.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/18)
    - Estimated Time: 6 hours
    - Assignees: Maheen
- Implement the fragment to let Organizers create/edit events and view the event's details:
    - Handles: [US 02.01.04](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/22), [US 02.02.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/23), [US 02.03.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/26), [US 02.06.01](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/32), [US 02.06.02](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/33), [US 02.06.03](https://github.com/CMPUT301F25Syzygy/Syzygy-EventApp/issues/34)
     - Estimated Time: 15 hours
     - Assignees: Maheen, Wren, Sarah
- Update NavBar to allow different functionality and access to fragments based on role, and update app UI:
    - Estimated Time: 6 hours
    - Assignees: Wren
- Create the UML Diagram for our current project
    - Estimated Time: 7 hours
    - Assignees: Aliha, Alex
- Update the Wiki with each week's Scrum Sprint Meeting
    - Estimated Time: 3 hours
    - Assignees: Maheen
## Sprint Retrospective
### What went well:
- We were able to complete a lot of the user stories and bring the frontend and backend implementations together.
### What could be improved:
- We are still missing core lottery functionality, which the TA brought up as well.

## Sprint Review
### Work completed:
- Full implementations for: find events; joined events; QR Scanner; NavBar
### Work not completed:
- N/A
### Current system state:
- We currently have basic entrant functionality. Users are able to join/leave events that are upcoming, and can also view their event histories.
- Organizers also have basic functionality, and should be able to create/edit events (some features are missing, such as image upload and geolocation)