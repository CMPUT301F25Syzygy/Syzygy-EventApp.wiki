# CRC Cards

# Admin (inherits User) (model)
## responsibility
- A subclass of User, with extra permissions in the app
## collaborators
- User
- AdminFragment

# AdminFragment
## responsibility
- Display a dashboard that allows admins to administrate the app
- Navigate to AdminProfileListFragment
- Navigate to AdminEventListFragment
- Navigate to AdminImageListFragment
- Navigate to AdminNotificationListFragment
## collaborators
- MainActivity
- Administrator
- AdminProfileListFragment
- AdminEventListFragment
- AdminImageListFragment
- AdminNotificationListFragment

# AdminProfileListFragment
## responsibility
- Display a list of all user profiles in the app
- Allow admins to delete, promote, and demote users
## collaborators
- UserListView
- UserController
- AdminFragment

# AdminEventListFragment
## responsibility
- Display a list of all events in the app
- Allow admins to delete events, and their poster images
## collaborators
- EventSummaryListView
- EventController
- AdminFragment

# AdminImageListFragment
## responsibility
- Display a list of all images in the app
- Allow admins to delete images
## collaborators
- ImageListView
- UserController
- EventController
- AdminFragment

# AdminNotificationListFragment
## responsibility
- Display a list of all notifications in the app
- Allow admins to delete notifications
## collaborators
- NotificationListView
- NotificationController
- AdminFragment

# AppInstallationId
## responsibility
- Generates a unique ID based on the user device
## collaborators
- N/A

# CsvGenerator
## responsibility
- Generate csv data from a set of columns (list of lists)
## collaborators
- N/A


# Event (model)
## responsibility
- Store name/description
- Store waiting list entrants
- Store invitations
- Store location
- Store an event poster
- Store max number of entrants
## collaborators
- Entrant
- Invitation


# EventController
## responsibility
- Get event name/description from the database
- Get event poster/image
- Get how many entrants are on the waiting list
- Get the event location from the database
- Create a new event and add it to an organizer’s owned events
- Update and event information
- Validate event information when created or updated
- Update event information in database
## collaborator
- Event
- EventSummaryView
- EventOrganizerSummaryView
- EventDetailsView
- EventOrganizerDetailsView
- EventOrganizerEditDetailsView


# EventFragment
## responsibility
- Display button to join/leave the waitlist
- Display button to open the `QRGenerateView`
- Display `Event` title
- Display `Event` location
- Display `Event` lottery time
- Display `Event` start time
- Display `Event` end time
- Display `Event` poster
- Display `Event` description
- Display `Organizer`'s name
- Display `Organizer`'s contact info (if enabled by them)
- Open location in map software (google maps or whatever is the OS default is)
- Display Disable Poster button (if on an admin's device)
- Display Remove button (if on an admin's device)
## collaborators
- Event
- Organizer
- EventOrganizerController
- QRGenerateView
- Maps

# EventOrganizerDetailsView
## responsibility
- Display the details of an event for organizers
- Display controls to send and cancel notifications
- Display controls to start the lottery draw
- Display the list of users who are waiting, pending, and accepted
## collaborators
- Event
- Organizer
- EventController
- UserController
- NotificationController
- UserListView
- Maps

# EventSummaryListView
## responsibility
- Display the title of the list
- Display the number of events in the list
- Display a list of `EventSummaryView`s for each event
## collaborators
- Event
- EventSummaryView

# EventSummaryView
## responsibility
- Display the name of an `Event`
- Display the status of an `Event` (Open/Lottery Done/Finshed/Waitlist/Not Selected/Pending/Accepted/Rejected)
- Display the start date and time of an `Event`
- Display the location of an `Event`
- Display a "Disable Banner" button if on an admin's device
- Display a "Remove" button if on an admin's device
## collaborators
- Event
- EventSummaryListView

# FindEventsFragment
## responsibility
- Date selector to filter events by a date range
- Range selector to filter events by distance
- Search bar to search for events by name/description
- Display a list of events
- Give button to open QRScanFragment
## collaborators
- Event
- EventSummaryListView
- QRScanFragment
- MainActivity

# EventListView
## Responsibility
- Displays a list of EventViewHolders to show information about Events
## Collaborators
- Event
- EventViewHolder

# EventViewHolder
## Responsibility
- Displays information about an event (time, location, etc., see Event)
## Collaborators
- Event

# ImageListView
## responsibility
- Display a list of all images in the database
- Allow administrators to browse and delete images from the database
## collaborators
- ImageListAdapter
- ImageWrapper

# ImageListViewAdapter
## responsibility
- Display images and populate a view
- Allow the deletion of images
## collaborators
- ImageListView

# ImageWrapper
## responsibility
- Store a base64 encoded image
- Provide metadata about the User or Event the image is associated with
## collaborators
- ImageListAdapter
- User
- Event

# Invitation (model)
## responsibility
- Store an event the invitation is for
- Store the organizer it was sent by
- Store the user who is the recipient
- Store whether the invitation has been accepted or not
- Store the timestamp of when the invitation was sent
- Store the timestamp of when the invitation was accepted or rejected
## collaborators
- Event
- User
- Organizer


# InvitationController
## responsibility
- Gets the invitation info from the database
- Set the invitation accepted/rejected status in the database
## collaborators
- User
- Invitation
- InvitationView


# InviteFragment
## responsibility
- Display the event title you were invited to
- Display the location
- Display the start time/date
- Display a more details button
- Display an accept and reject button
## collaborators
- InvitationController
- Invitation
- User
- Event
- MainActivity


# JoinedEventsFragment
## responsibility
- Display a list of upcoming events the user has joined
- Display a list of past events the user joined
## collaborators
- EventController
- EventSummaryListView
- MainActivity


# LotteryManager (server-side)
## responsibility
- Tracks the time until an event’s signup period is over
- Randomly selects entrants when a signup period ends
- Generate notifications with the `NotificationManager` entrants are invited/rejected
## collaborators
- NotificationManager
- Notification


# MainActivity
## responsibility
- Display a `NavigationStackFragment` with the many 3/4/5 menus depending on user role
- Allow switching between different fragments
- Interrupt current fragment with an `InviteFragment` when an invite comes from the server, or when the app is opened to a pending invite
- If it is the first time opening the app on a device, create a user for the device
## collaborators
- NavigationStackFragment
- InviteFragment
- UserController

# Maps
## responsibility
- Opens a given location in an external Maps app
## collaborators
- EventFragment
- EventOrganizerDetailsView

# MessagingService
## responsibility
- Connects the Firebase messaging service to the app
## collaborators
- NotificationManager

# NavigationStackFragment
## responsibilities
- Allow switching between different fragments
- Provide a navbar to choose fragments
- By default show a navbar button to open `ProfileFragment`
- By default show a navbar button to open `FindEventsFragment`
- By default show a navbar button to open `JoinedEventsFragment`
- By default show a navbar button to open `OrganizerFragment`
- By default show a navbar button to open `AdministatorFragment`
- Allow fragments to open subfragments
- Allow subfragments to exit to their parent fragment
- Allow fragments to customize the navbar with different items suited to their
  needs
## collaborators
- ProfileFragment
- FindEventsFragment
- JoinedEventsFragment
- OrganizerFragment
- AdministatorFragment


# Notification (model)
## responsibility
- Store title and description
- Store which event it is related to
- Store which organizer sent it (if any)
- Store which users it was sent to
## collaborators
- NotificationController
- Event
- Organizer
- EntrantController


# NotificationController
## responsibility
- Retrieve notifications from the database
- Delete a notification from the database, and cancel it for users
- Post organizer notifications to the server and add it to the database
## collaborators
- Notification
- NotificationListView


# NotificationListView
## responsibility
- Display the title of the list
- Display a count of how many notifications
- Allow user to minimize list (like an accordion menu)
- Display a list of `NotificationView`s for each notification
## collaborators
- Notification
- NotificationListViewAdapter

# NotificationListViewAdapter
## responsibility
- Display the details of a notification as a list entry
- Manage the list of notifications
- Allow addition and deletion of notifications from the list
## collaborators
- Notification
- NotificationView

# NotificationManager (server-side)
## responsibility
- Dispatch notifications to users from the server
- Allow notifications to be canceled if removed by admins
## collaborators
- Notification
- LotteryManager

# Organizer (inherits User) (model)
## responsibility
- Aggregate owned events
## collaborators
- Event

# OrganizerEventDetailsFragment
## responsibility
- Display `Event` title
- Display `Event` location
- Display `Event` lottery time
- Display `Event` start time
- Display `Event` end time
- Display `Event` poster
- Display `Event` discription
- Display button to send invites early or again
- Display button to cancel pending invites
- Display button to send notifications to users (in a pop-up)
- Display button to open the `QRGenerateView`
- Display button to export users with accepted invites to CSV
- Display 'UserListView' of users on the waitlist
- Display 'UserListView' of users with pending invites
- Display 'UserListView' of users with accepted invites
## collaborators
- Event
- Organizer
- EventController
- QRGenerateView
- CSVGenerator
- SendNotificationsView

# OrganizerEventEditDetailsFragment
## responsibility
- Display Cancel and Create buttons when making a new event
- Display Delete, Update, and Revert buttons when editing existing event
- Display input to set `Event` title
- Display input to select `Event` location
- Display input to select `Event` lottery time
- Display input to select `Event` start time
- Display input to select `Event` end time
- Display input to set `Event` entrant limit
- Display input to import `Event` poster
- Display input to set `Event` discription
- Display toggle to show/hide contact info to entrants
## collaborators
- Event
- EventController
- Organizer


# OrganizerEventSummaryListView
## responsibility
- Display the title of the list
- Display the number of events in the list
- Display a list of `OrganizerEventSummaryView`s for each event
## collaborators
- Event
- OrganizerEventSummaryFragment


# OrganizerEventSummaryFragment
## responsibility
- Display the name of an `Event`
- Display the status of an `Event` (Full/Invites Sent/Waitlist Open/Finished)
- Display how many people have accepted invites 
- Display max number of attendents
- Display how many are intrested (waitlisted or pending invite)
- Display the start date and time of an `Event`
- Display the location of an `Event`
## collaborators
- Event
- EventController
- EventSummaryListView


# OrganizerFragment
## responsibility
- Display a button to create a new event
- Display a list of owned events
- Tap an event to open its EventOrganizerView
## collaborators
- Organizer
- OrganizerController
- OrganizerEventSummaryListView
- MainActivity


# ProfileFragment
## responsibility
- Display role Entrant/Organizer/Admin
- Display editable name
- Display editable email/phone number
- Display toggle to opt out of organizer notifications
- Display toggle to opt out of lottery notifications
- Display button to start organizing (of if never demoted)
## collaborators
- User
- UserController
- MainActivity


# QRGenerateFragment
## responsibility
- Generate QR codes
- Display a view of the QR code
- Export button
## collaborators
- EventDetailsView
- EventOrganizerDetailsView


# QRScanFragment
## responsibility
- Get permission to use the camera
- Scan for QR codes
- Open an EventView for any valid QR codes scanned
## collaborators
- EventView


# Role
## responsibility
- Represents the type of authorization a user has
## collaborators
- User
- UserController
- NavigationStackFragment


# SendNotificationView
## responsibility
- Input for a notification title
- Input for a notification description
- Check box to send to waitlist entrants
- Check box to send to entrants with pending invites
- Check box to send to entrants with accepted invites
- A send button
- A cancel button
## collaborators
- Notification
- OrganizerEventDetailsFragment
- NotificationController


# User (model)
## responsibility
- Store name, email and contact info
- Store random user ID
- Store the user's profile picture
- Store if the user's profile picture has been disable/hidden
- Store if the user has ever been demoted (and thus can't make themself an organizer again)
## collaborators
- Events (must be navigable both ways)


# UserController
## responsibility
- Create/update profile
- Delete profile
- Receive/opt out of notifications
- Accept/decline invitations
- Transform users into different types (Entrant/Organizer/Administrator)
- Retrieve all users from the database
## collaborators
- User
- UserView
- EventView
- EventListView
- Notification
- EventOrganizerView


# UserListView
## responsibility
- Display a list title
- Display the number of `User`s are in the list
- Allow user to minimize list (like an accordion menu)
- Display a list of users and their info for each `User` in the list
## collaborators
- User
- UserListViewAdapter

# UserListViewAdapter
## responsibility
- Take a list of users and display their information
- Display user profile images
- Display user names
- Display user roles
## collaborators
- User
- UserListView

# UserViewHolder
## responsibility
- Display role Entrant/Organizer/Admin
- Display name
- Display email/phone number
- Display promote button (if on a admin device demoted)
- Display demote button (if on a admin device demoted)
- Display disable banner button (if on a admin device demoted)
- Display ban button (if on a admin device demoted)
## collaborators
- User
- UserController

# UserNotification
## responsibility
- Maps a Notification to a User
- Enables one Notification to be associated with many Users
## collaborators
- User
- Notification

# WaitlistEntry
## responsibility
- Represent an entry in a waitlist or event participant list
- Contain user information along with the relevant timestamps
## collaborators
- User

# WaitlistEntryAdapter
## responsibility
- Allows WaitlistEntry's to be displayed in a list
- Populates WaitlistEntry details into a layout for rendering
## collaborators
- WaitlistEntry

# WaitlistMapFragment
## responsibility
- Displays entrant locations for an event on an OSMdroid map
## collaborators
- Event
- EventController

# WelcomeActivity
## responsibility
- Displays a welcome screen when a User opens the App
- Sends the user to MainActivity after they tap to continue
## collaborators
- MainActivity