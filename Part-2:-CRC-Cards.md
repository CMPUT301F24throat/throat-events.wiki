# PickMe 

## Events 

### EventLogActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays all events. | EventController | 
| Receives QRCode input to search for an event. | EventActivity |
| Displays a layout that handles input for adding new events to the list | | 
| Receives user input for deleting an event. | | 
| Receives user input for initiating EventActivity. | |

### EventActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays the event and its details | Event | 
| Start an activity to edit event details. | EventController |
| Recieve user input for editing the event | EventEditActivity | 

### EventController 
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the event list and updates EventDB & EventActivity to reflect the changes. | Event |
| Sorts the list of events by event name and the calendar date in a daily, weekly, and monthly view date. | EventDB | 
| Adds and Deletes people to the event and updates EventDB and EventActivity to reflect the changes. | EventActivity |

### EventEditActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Display the details of the event in its current status | EventDB |
| Receives input for editing or deletion of event details | EventController |
| Validates any edits made to the edit details | Event |
| Receives user input for confirming the edits | EventDetailsStorageActivity | 
| Receives user input for adding event details to the event | | 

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
| Stores the event name. | | 
| Stores the event date. | | 
| Stores the event location. | |
| Stores the event capacity. | | 
| Stores the event waiting list status. | 

***

## Profile 

| Responsibilities | Collaborators |
| --- | --- |
| Store and manage entrant information including their userName, emailAddress, contactNumber, and profilePicture | ProfileController |
| Handle profile updates and generate default profile pictures if none are uploaded | ProfileEditActivity |
| Provide access to profile information for the notification and event system | Profile |

## QRSystem
| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to view event details and register by scanning a QR Code | Hi |
| Generate QR codes for organizers to share their event details  | HI | 
| Store QR code data for the organizer’s database | Hi |


## LotterySystem
| Responsibilities | Collaborators |
| --- | --- |
| Proceed with a random selection process for events | |
| Manage a pool of entrants and draw selected participants | |
| Replace entrants if previous entrants cancelled | |

## NotificationSystem
| Responsibilities | Collaborators |
| --- | --- |
| Notify entrants of the lottery outcome (if they won or lost) | | 
| Send alerts for registration opportunities or event/guest cancellations  | |
| Mark if notifications have been read | |
| Manage entrants’ notification preferences  | |

## Organizer 
| Responsibilities | Collaborators |
| --- | --- |
| Create and manage events | |
| Cancel entrants who do not sign up | |
| Set entrant limits | | 
| Upload and update events posters | |
| Send notifications to selected, cancelled, or waiting list entrants | |
