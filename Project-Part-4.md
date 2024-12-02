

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

![image](https://github.com/user-attachments/assets/685b7b7e-e800-48d6-bac0-4e6173e3be1a)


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

# UI mockups

Welcome screen when app launches

![image](https://github.com/user-attachments/assets/554b52c3-bb8f-411d-9056-11e39be68228)

Home Screen of the App

![image](https://github.com/user-attachments/assets/8d19bdd4-86c6-4620-b52a-a8dfc19014fc)

View Profile screen

![image](https://github.com/user-attachments/assets/da6743c5-f2c9-476f-a535-3ce77c3f7ca1)

Edit profile Screen

![image](https://github.com/user-attachments/assets/1ba6174d-4f38-4e08-9a92-ba2b431ff65d)

Notification Screen

![image](https://github.com/user-attachments/assets/0a1f1557-9b92-4acd-8b9f-e6fc95426c63)

Notification pop up

![image](https://github.com/user-attachments/assets/83b2c19c-2519-4f30-9531-45e3d0c28b95)

QR code Scanner

![image](https://github.com/user-attachments/assets/483058d4-3b98-4539-97b5-2c1e94016009)

Events home page

![image](https://github.com/user-attachments/assets/965e2cc5-f619-433e-b24e-95ecdf7f5761)

Create event page

![image](https://github.com/user-attachments/assets/c577ed24-c6c6-4de2-b9fc-930ac039d3f2)

Manage events you are the organizer of

![image](https://github.com/user-attachments/assets/c9a51fa7-d944-489b-baa2-413510d543c2)

Manage event options

![image](https://github.com/user-attachments/assets/ef0d2e5f-022a-49f4-b37b-02388b22b515)

View entrants screen

![image](https://github.com/user-attachments/assets/9ac455f6-b39d-4b99-9dc3-9a44d48837e1)

Update event page

![image](https://github.com/user-attachments/assets/bc33c469-1ced-4051-ac1f-29b61a94d926)

View QR Code

![image](https://github.com/user-attachments/assets/e46ecab6-0270-44e1-b50a-ea6fe48dea86)

After Scanning the event qr code

![image](https://github.com/user-attachments/assets/65e5e632-8037-44ff-8db6-268d40c3f435)

After joining the waitlist

![image](https://github.com/user-attachments/assets/adc91d12-5f0d-4bae-9248-9ea60cad076f)

After winning the lottery screen

![image](https://github.com/user-attachments/assets/cda58811-f927-4f99-8822-31600c90f913)

Reply to invite after winning the lottery screen

![image](https://github.com/user-attachments/assets/d180958c-2c1d-4fb0-8998-842300cd93bd)


After accepting the event invite

![image](https://github.com/user-attachments/assets/62661383-4226-494f-82bb-c55b526d5376)

Confirmation before cancelling accepted event

![image](https://github.com/user-attachments/assets/68c70b05-cf5d-4853-b5e9-6818237cad59)

Facility home screen

![image](https://github.com/user-attachments/assets/463df1d7-ede9-4811-883b-065898fae9a7)

Add a facility

![image](https://github.com/user-attachments/assets/9dfb1493-8466-4cdd-a409-42fd91980536)

Edit a facility

![image](https://github.com/user-attachments/assets/3f791d47-fbde-4b44-8a76-c7c2af0a44a0)

Admin main menu

![image](https://github.com/user-attachments/assets/198b367a-dea6-4c94-803f-f4da85b114ba)

Admin view and delete user profiles

![image](https://github.com/user-attachments/assets/73e7ee78-9bb5-46f6-b877-5ae7cdd98928)

Admin browse events

![image](https://github.com/user-attachments/assets/d08760f9-9e8e-45f1-9b95-0b4b77f70424)

Admin event details

![image](https://github.com/user-attachments/assets/919748d2-cead-43ed-be2d-637f7cd10966)




















