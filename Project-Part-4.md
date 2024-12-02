

# Weekly sprints
**November 20 - November 27**

| Member            |   Task          | 
|-------------------|-----------------|
| Ghassan Ebrabish  |Admin functionalities : Browse events (US 03.04.01), Browse profiles (US 03.05.01), Remove images (03.03.01), Browse images (US 03.06.01), Remove facilities (US 03.07.01)| 
| Ahnaful Hoque     |Create and manage facility profile (US 02.01.03)      | 
| Uzair Tariq       |Event functionalities: waitlist class (US 02.02.01), lottery functionality(US 02.05.02)), UI testing (US 02.01.01)           |  
| Abdul Rahman      |UI testing (US 01.02.01, US 01.02.02), GitHub Wiki(Sprint documentation)           | 
| Moath Ghanem      |Admin functionalities : Browse events (US 03.04.01), Browse profiles (US 03.05.01), Remove images (03.03.01), Browse images (US 03.06.01), Remove facilities (US 03.07.01)| 

**November 27 - December 2**

| Member            |   Task          | 
|-------------------|-----------------|
| Ghassan Ebrabish  |View map of entrants on waiting list (US 02.02.02), display geolocation requirement warning (US 01.08.01), UI testing (US 03.04.01, US 03.05.01) | 
| Ahnaful Hoque     |Notification functionality: winning lottery notification (US 01.04.01, US 02.05.01), loosing lottery notification (US 01.04.02), Notifications from Organizer (US 02.07.01, US 02.07.02, US 02.07.03)          | 
| Uzair Tariq       |Event functionalities: Create manage event page, Re-run lottery for cancelled/rejected entrants (US 02.05.03), Update event poster (US 02.04.02), Cancel entrants who did not sign up (US 02.04.06)           |  
| Abdul Rahman      |UI testing (US 02.01.03), GitHub Wiki(CRC cards, Sprint documentation), Notifications from Organizer (US 02.07.01, US 02.07.02, US 02.07.03)| 
| Moath Ghanem      |View map of entrants on waiting list (US 02.02.02), GitHub Wiki(UML Diagrams)         | 

# UML

# CRC Cards

| **Admin**              |                    |
|------------------------|--------------------|
| **Responsibilities**   | **Collaborators**  |
| - Browse and Remove events from the system              | - Event               |
| - Browse and Remove users from the system               | - User                |
| - Browse and Remove profile images of entrants          | - Entrant             |

| **Entrant**            |                    |
|------------------------|--------------------|
| **Responsibilities**   | **Collaborators**  |
| - Join the waitlist of an event              | - Event               |
| - Quit the waitlist of an event              | - UtilityMethods      |
| - Accept invitation from event organizer     | - MainActivity        |
| - Reject invitation from event organizer     | - User                |
| - Enable or disable notifications            |                      |

| **Event**           |                                       |
|---------------------|-----------------------------------------------|
| **Responsibilities** | **Collaborators**                              |
| - Hold information about the event, such as name, date, location, and description |- Administrator   |
| - Keep track of interested, invited, accepted, declined, and cancelled entrants |- Entrant         |
| - Generate QR code for the event | - QRCode          |
| - Run a lottery to determine which waiting entrants get invited | - WaitList        |
| - Re-run the lottery if someone opts out after being selected | - Organizer       |
| - Send notifications to winners of the lottery who haven't opted out | - UtilityMethods  |
| - Allow organizer to view event details | - FirebaseManager |
| - Store event data, such as the poster and QR code, and convert them to/from Base64 | |

| **Facility**           |                    |
|------------------------|--------------------|
| **Responsibilities**   | **Collaborators**  |
| - Store facility name and location           | - FirebaseManager             |
| - Update facility details (name, location) | - Event          |
| - Track facility schedule| |

| **FirebaseManager**                        |                           |
|--------------------------------------------|---------------------------|
| **Responsibilities**                       | **Collaborators**         |
| - Add, update, and retrieve users in Firestore | - Entrant               |
| - Manage events (add, update, retrieve, delete) | - Event                |
| - Manage facilities (add, delete, retrieve)  | - Facility               |
| - Handle notifications for users (get, update, check messages) | - Notification |
| - Create user based on role (Admin, Entrant, Organizer) | - Admin               |
| - Manage profile images for users           | - UtilityMethods         |
| |  - Organizer |
| | - User |

| **Notification**                            |                           |
|---------------------------------------------|---------------------------|
| **Responsibilities**                        | **Collaborators**         |
| - Allow organizers and admins to send notification  | - FirebaseManager    |
| - Allow entrants to receive notification  | - Admin                        |
| - Set the delivery status of the notification | - Organizer                |
| | - Entrant |

| Organizer ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Create event   | - System  |
| - Upload and update poster for an event  | - Event  |
| - Determine the time and duration   | - WaitList  |
| - Create a QR code | - Facility|
| - Determine the number of entrants | - Entrant |
| - Monitor entrants list and access the final list | |
| - cancel entrants who quite or didn't accept invitation | |
| - Create and manage facility | |
| - Store hash data of the generated QR code| |

| **QRCode**                                 |                           |
|--------------------------------------------|---------------------------|
| **Responsibilities**                       | **Collaborators**         |
| - Generate QR code for an event            | - Event                   |
| - Provide QR code bitmap and hash          | - FirebaseManager        |
| - Generate hash for QR code based on event ID |                         |

| **User**               |                    |
|------------------------|--------------------|
| **Responsibilities**   | **Collaborators**  |
| - Save profile information           | - FirebaseManager               |
| - Update profile information         |                        |
| - Opt out of notifications           |                        |
| - Update user role                   |                        |
| - Associate user with device ID      |                        |
| - Remove profile image               |                        |

| **UtilityMethods**                         |                           |
|--------------------------------------------|---------------------------|
| **Responsibilities**                       | **Collaborators**         |
| - Encode a Bitmap image to a Base64 string | - Event                  |
| - Decode a Base64 string to a Bitmap image | - FirebaseManager                  |
| - Convert a list of UUIDs to a list of strings | -                   |
| - Convert a list of strings to a list of UUIDs | -                   |

# UML Diagram

# UI mockups

