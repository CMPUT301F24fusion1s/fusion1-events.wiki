
| **User**               |                    |
|------------------------|--------------------|
| **Responsibilities**   | **Collaborators**  |
| - Save profile information           | - System               |
| - Update profile information         |                        |
| - Opt out of notifications           |                        |
| - Update user role                   |                        |
| - Associate user with device ID      |                        |
| - Remove profile image               |                        |

| Entrant ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Join and quit a wait list for event   | - Event |
| - Accept and decline invitation when chosen | - WaitList  |
| - quit an event after accepting an invitation   | - Organizer |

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

| System ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Firebase integration | - Organizer |
| - Determine access privileges according to user roles | - Administrator |
| - Generate a default profile picture | - User |
| - Identify users by device | - Entrants |
| | - Event |
| | - WaitList |

| WaitList| |
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Let entrants join a waitlist | - Entrant |
| - Let entrants leave a waitlist | - System |
| - keep track of list of entrants on the waitlist | - Organizer |
| | - Administrator |  

### CRC Card for `Event` Class

| **Class**           | **Event**                                      |
|---------------------|-----------------------------------------------|
| **Responsibilities** | **Collaborators**                              |
| - Hold information about the event, such as name, date, location, and description |- Administrator   |
| - Keep track of interested, invited, accepted, declined, and cancelled entrants |- Entrant         |
| - Convert event data to/from Firestore documents | - FirebaseManager |
| - Generate QR code for the event | - QRCode          |
| - Run a lottery to determine which waiting entrants get invited | - WaitList        |
| - Re-run the lottery if someone opts out after being selected | - Organizer       |
| - Send notifications to winners of the lottery who haven't opted out | - UtilityMethods  |
| - Allow organizer to view event details | - System         |
| - Store event data, such as the poster and QR code, and convert them to/from Base64 |



|Administrator||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - View and remove facilities |  - Facility |
| - View and remove events |  - Event |
| - View and remove profiles |  - Users |
| - View and remove images |  - System |
| - Remove hashed data |  |

| Facility ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Maintain facility schedule   | - Administrator  |
|| - Organizer  |
|| - Event |
  