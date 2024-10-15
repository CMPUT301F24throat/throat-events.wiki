# PickMe 

## EventSystem

### EventLogActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays all events. | EventController | 
| Receives QRCode input to search for an event. | EventActivity |
| Receives user input for initiating EventActivity. | EventActivity |

### EventActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays the event and its details | Event | 
| Start an activity to edit event details. | EventController |
| Recieve user input for editing the event. | EventEditActivity | 

### EventController 
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the event list and updates EventDB & EventActivity to reflect the changes. | Event |
| Sorts the list of events by event name and the calendar date in a daily, weekly, and monthly view date. | EventDB | 
| Adds and Deletes people to the event and updates EventDB and EventActivity to reflect the changes. | EventActivity |

### EventEditActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Display the details of the event in its current status. | EventDB |
| Regenerates QR Data by reimplementation. | EventController |
| Validates any edits made to the edit details. | Event |
| Receives user input for editing or deletion of event details. | EventController |
| Receives user input for confirming the edits. | EventController | 
| Receives user input for adding event details to the event. | EventController | 

### EventDB 
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the Firebase Firestore database. | EventController | 
| Edits and Deletes the event in the Firebase Firestore database. | EventDBConnector | 
| Get event data from the Firebase Firestore database. | Event | 
| Get the sorted data from the Firebase Firestore database. | |

### EventDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database. | EventDB | 

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Stores the event name. | EventController | 
| Stores the event date. | EventController | 
| Stores the event location. | EventController |
| Stores the event capacity. | EventController | 
| Stores the event waiting list status. | EventController |
| Stores the event QR data. | EventController |
| Stores the event's limited capacity. | EventController |

***

## ProfileSystem

### ProfileActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays all profile information. | Profile |
| Receives user input for wanting to edit profile information. | ProfileEditActivity |

### ProfileEditActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Displays the details of one's profile and its current status. | Profile | 
| Receives user input for editing profile information. | ProfileControlelr |
| Receives user input for confirming the edited information. | ProfileController | 

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| Updates the details of one's profile. | Profile | 
| Provides access to profile information. | Profile |


### Profile
| Responsibilities | Collaborators |
| --- | --- |
| Stores userName. | ProfileController | 
| Stores emailAddress. | ProfileController | 
| Stores contactNumber. | ProfileController |
| Stores profilePicture. | ProfileController | 

***

## QRSystem

### QRActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays QR Scanner. | QRController |
| Grabs information of the QRScanned. | QRController |
| Notifies user of invalidated QR Codes. | QRController |

### QRController
| Responsibilities | Collaborators |
| --- | --- |
| Processes the QR scan. | Event |
| Finds the QR scan's associated event. | EventDB | 
| Locates event based on QR Scanned. | EventActivity | 

### QRScannerDB
| Responsibilities | Collaborators |
| --- | --- |
| Stores and retrieves QR data. | Event |
| Updates QR code information in the database. | QRScanner | 

*** 

## NotificationSystem

### NotificationActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Display all user's notifications based on notification preferences. | NotificationController | 
| Receives user input if the notification has been read. | NotificationController | 
| Receives user input on if the user wants to change their notification preferences. | NotificationController | 

### NotificationController 
| Responsibilities | Collaborators |
| --- | --- |
| Manages all user notification preferences | NotificationActivity |
| Notify entrants of the lottery outcome (if they won or lost). | NotificationActivity | 
| Send alerts for registration opportunities or event/guest cancellations. | NotificationActivity |
| Updates notifications read or not read status | Notifications | 

### Notifications
| Responsibilities | Collaborators |
| --- | --- |
| Stores notification preferences. | NotificationController |
| Stores if notification was read or not. | NotificationController | 

*** 

## LotterySystem

### LotterySelectionProcessController
| Responsibilities | Collaborators |
| --- | --- |
| Proceed with a random selection process for events. | EventController |
| Manage a pool of entrants and draw selected participants. | EventController |
| Replace entrants if previous entrants cancel. | EventController |
| Updates event status and informs entrants about selection or waitlist placement. | NotificationController |

*** 

## OrganizerRole

### OrganizerCapabilities
| Responsibilities | Collaborators |
| --- | --- |
| Create and manage events. | EventController |
| Cancel entrants who do not sign up. | EventController |
| Set entrant limits | EventActivity | 
| Upload and update events posters. | EventActivity |
| Send notifications to selected, cancelled, or waiting list entrants | NotificationController |

*** 



## UserRole

### UserActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Users can search and filter events. | EventLogActivity | 
| Users can view specific event details. | EventActivity |
| Users can register for an event. | EventActivity |
| Views and interacts with personal notifications. | NotificationActivity |
| Interacts with QR scanner to confirm event attendance. | QRActivity | 
| Views personal profile information. | ProfileActivity |
| Edits personal profile information. | ProfileEditActivity |
| The ability to cancel an event registration. | EventController | 

### UserController
| Responsibilities | Collaborators |
| --- | --- |
| Manage user access to event registration. | EventController |
| Manage QR scanning for event registration. | QRController | 
| Manage profile-based information. | ProfileController | 
| Send confirmation and feedback for actions like event dates, registration, and cancellations. | NotificationController | 
| Validates user's registration to ensure they adhere to event rules. | EventActivity |

## UserDB
| Responsibilities | Collaborators |
| --- | --- |
| Stores and retrieve user data (userName, emailAddress, contactNumber, and profilePicture). | Profile | 
| Updates user information in the database. | | 