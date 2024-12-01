<b>UserProfile</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Keeps the deviceID of the user</td> <td></td> </tr> <tr> <td>Keeps the name of the user</td> <td></td> </tr> <tr> <td>Keeps the email of the user</td> <td></td> </tr> <tr> <td>Keeps the phone number of the user</td> <td></td> </tr> <tr> <td>Keeps the pictureURL of the user</td> <td></td> </tr> <tr> <td>Keeps the facilityURL of the user</td> <td></td> </tr> <tr> <td>Keeps track of user’s events through joinedEvents</td> <td></td> </tr> <tr> <td>Keeps track of user’s notifications through notificationsArray</td> <td></td> </tr> <tr> <td>Keeps the user’s role (isAdmin, isOrganizer)</td> <td></td> </tr> <tr> <td>Accesses and edits information via getters and setters</td> <td></td> </tr> <tr> <td>Generates initials from the user’s name</td> <td></td> </tr> </table>
<b>UserProfileManager</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Creates, adds, updates, and fetches UserProfile objects using Firebase Storage</td> <td>UserProfile</td> </tr> <tr> <td>Deletes the profile of a user from Firebase Storage</td> <td>FacilityManager</td> </tr> <tr> <td>Verifies if a user profile exists based on the deviceID</td> <td></td> </tr> </table>

<b>Facility</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Stores name, latitude, longitude, and description of the facility</td> <td></td> </tr> <tr> <td>Keeps the facility’s picture URL and events</td> <td></td> </tr> <tr> <td>Keeps the facility’s deviceID</td> <td></td> </tr> <tr> <td>Accesses and edits facility details via getters and setters</td> <td></td> </tr> </table>
<b>FacilityManager</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Verifies existence of a facility using deviceID</td> <td>Facility</td> </tr> <tr> <td>Adds, updates, and deletes facility details in Firestore</td> <td>EventManager</td> </tr> <tr> <td>Manages facility pictures in Firebase Storage</td> <td></td> </tr> </table>

<b>Notification</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Keeps track of the title and content of the notification</td> <td></td> </tr> <tr> <td>Keeps the timestamp for when the notification was created</td> <td></td> </tr> <tr> <td>Stores the type of notification (e.g., reminder, event update)</td> <td></td> </tr> <tr> <td>Accesses and edits notification details via getters and setters</td> <td></td> </tr> </table>
<b>NotificationManager</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Creates and stores notifications for users in Firestore</td> <td>UserProfile</td> </tr> <tr> <td>Fetches notifications for a user from Firestore</td> <td>UserProfile</td> </tr> <tr> <td>Deletes notifications for a user in Firestore</td> <td></td> </tr> <tr> <td>Marks a notification as read</td> <td></td> </tr> </table>

<b>QRcode</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Generates a scannable QR code for event registration</td> <td>Event</td> </tr> <tr> <td>Encodes event ID, location, and timestamp into the QR code</td> <td></td> </tr> </table>
<b>QRcodeManager</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Generates QR codes for events</td> <td>Event</td> </tr> <tr> <td>Validates QR codes during event check-in</td> <td>EventListsManager</td> </tr> <tr> <td>Stores and retrieves QR codes for events in Firestore</td> <td></td> </tr> </table>

<b>EventLists</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Maintains a list of registered entrants for an event</td> <td>Event</td> </tr> <tr> <td>Keeps track of event winners</td> <td></td> </tr> <tr> <td>Updates lists of entrants and winners dynamically</td> <td></td> </tr> </table>
<b>EventListsManager</b>

<table> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td>Creates and updates entrant and winner lists for events</td> <td>Event</td> </tr> <tr> <td>Stores and retrieves these lists in Firestore</td> <td>QRcodeManager</td> </tr> <tr> <td>Validates user check-ins using QR codes</td> <td>QRcode</td> </tr> </table>