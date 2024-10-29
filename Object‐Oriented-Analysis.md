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
| Recieves user input for editing the event. | EventEditActivity | 

### EventController 
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the event list and updates EventDB & EventActivity to reflect the changes. | Event |
| Sorts the list of events by event name and calendar date (daily, weekly, and monthly views) based on data retrieved from EventDB. | EventDB | 
| Adds and Deletes people to the event and updates EventDB and EventActivity to reflect the changes. | EventActivity |

### EventEditActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Display the details of the event and its current status. | EventDB |
| Regenerates QR Data by reimplementation. | QRController |
| Validates any edits made to the edit details. | Event |
| Receives user input for editing or deletion of event details. | EventController |
| Receives user input for confirming the edits. | EventController | 
| Receives user input for adding event details to the event. | EventController | 

### EventDB 
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the Firebase Firestore database. | EventController | 
| Edits and Deletes the event in the Firebase Firestore database. | EventDBConnector | 
| Retrieves event data from the Firebase Firestore database to support sorting by EventController. | EventController | 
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

## WaitingSystem

### WaitingActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Adds a user to the waiting list. | Profile | 
| Receives user input if they want to leave the waiting list. | WaitingController |
| Provides a list of entrants to organizers. | LotterySelectionProcessController |

### WaitingController 
| Responsibilities | Collaborators |
| --- | --- |
| Stores basic user information. | Profile |
| Views and manages waiting lists for events. | EventController |
| Cancel entrants who do not want to wait anymore. | EventController |

### WaitingDB 
| Responsibilities | Collaborators |
| --- | --- |
| Manages the waiting list data. | WaitingController | 
| Retrieves waiting list information for specific events. | WaitingController | 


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
| Receives user input for editing profile information. | ProfileController|
| Receives user input for confirming the edited information. | ProfileController | 

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| Updates the details of one's profile. | Profile | 
| Provides access to profile information. | Profile |
| Validates profile information before storing | Profile | 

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
| Handles error cases for invalid QR scans. | QRScannerDB |
| Validates QR scan authenticity. | QRScannerDB |

### QRScannerDB
| Responsibilities | Collaborators |
| --- | --- |
| Stores and retrieves QR data within EventDB. | Event |
| Updates QR code information in the database. | QRScanner | 

### QRImageDB
| Responsibilities | Collaborators |
| --- | --- |
| Generate a QR code if it dosen't exist yet then store it  | None |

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
| Retrieves people from the waiting list. | WaitingController |
| Proceed with a random selection process for events. | EventController |
| Manage a pool of entrants and draw selected participants. | EventController |
| Replace entrants if previous entrants cancel. | EventController |
| Updates event status that the signup deadline has passed. | EventController |  
| Informs entrants about the selection process or waiting list placement. | NotificationController | 
| Ensures the selection process is fair. | LotteryDB | 
| Manages selection preferences (some groups have priority). | LotteryDB |

### LotteryDB
| Responsibilities | Collaborators |
| --- | --- |
| Stores and retrieves lottery system data. | LotterySelectionProcessController | 
| Updates the lottery selection results in the database. | |  
| Stores lottery selection analytics. | |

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
| View QR Code analytics. | QRScannerDB |

*** 

## EntrantRole 

### EntrantCapabilities
| Responsibilities | Collaborators |
| --- | --- |
| Join and leave event waiting lists. | EventController |
| View event details. | QRScanner | 
| Register for events by scanning QR codes. | QRController | 
| Accept or decline event invitations | WaitingController | 
| Receive notifications about lottery outcomes or event changes. | NotificationSystem |

*** 

## AdminRole

### AdminCapabilities
| Responsibilities | Collaborators |
| --- | --- |
| Manage user accounts. | UserDB |
| Remove inappropriate events or profiles. | EventController | 
| Monitor system activities. | EventLogActivity | 

***

## UserRole

### UserActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Authenticate user login credentials by comparing data stored and verified in the database. | UserDB |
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

### UserDB
| Responsibilities | Collaborators |
| --- | --- |
| Stores and retrieves user data (userName, emailAddress, contactNumber, and profilePicture). | Profile | 
| Stores notification preferences. | NotificationSystem | 
| Updates user information in the database. | | 