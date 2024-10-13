
| User ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Save profile information   | - System  |
| - Update profile information   | -   |

| Entrant ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Join and quit a wait list for event   | - Event |
| - Accept and decline invitation when chosen | - WaitList  |
| - quit an event after accepting an invitation   | - Organizer |
| - Responsibility 4   ||

| Organizer ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Create event   | - System  |
| - Upload and update poster for an event  | - Event  |
| - Determine the time and duration   | - WaitList  |
| - Create a QR code | - Facility|
| - Determine the number of entrants | | Entrant |
| - Monitor entrants list and access the final list | | - |
| - cancel entrants who quite or didn't accept invitation | | - |
| - Create and manage facility | | - |

| System ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Run lottery | - WaitList  |
| - Notify lottery participation who didn't opt-out   | - Event |
| - Rerun lottery for quit seats | - Entrants  |
| - Firebase integration | - Organizer |
| - Distinguish the privilege's of user | - Administrator |
| - Generate a default profile picture | - User |
| - Allow entrants to opt-out of notification | |
| - Identify users by device | |
| - Store events hashed QR code in an organizer database| |

| WaitList| |
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Let entrants join a waitlist | - Entrant |
| - Let entrants leave a waitlist | - System |
| - keep track of the waitlist | | - Organizer |
| | | - Administrator |  

| Event | |
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Hold information about the event |  - Administrator |
| - Keep track of interested, invited, accepted, declined, and cancelled entrants | - Entrant |
| - Allow organizer to view his event details | - System |


|Administrator||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Administer and run the facilities |  - Facility |
| - View and remove events |  - Event |
| - View and remove profiles |  - Users |
| - View and remove images |  - System |
| - Remove hashed data |  -  |

| Facility ||
|------------|--------------|
| **Responsibilities** | **Collaborators** |
| - Host events   | - Organizer  |
| - Maintain facility schedule   | - Administrator  |
|| - Event |
  