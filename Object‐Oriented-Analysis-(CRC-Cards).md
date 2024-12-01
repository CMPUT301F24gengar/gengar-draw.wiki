<b>UserProfile</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the deviceID of the user.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the name of the user.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the email of the user.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the phone number of the user.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the pictureURL of the user.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the facilityURL of the user.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps track of user’s events through joinedEvents.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps track of user’s notifications through notificationsArray.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keep track of the user’s role: isAdmin and isOrganizer.</td>
    <td></td>
  </tr>
  <tr>
    <td>Access and edit information through the getters and setters.</td>
    <td></td>
  </tr>
  <tr>
    <td>Generate initials from the user’s name.</td>
    <td></td>
  </tr>
</table>

<b>UserProfileManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates, adds, updates and fetches UserProfile objects in and using Firebase Storage.</td>
    <td>UserProfile</td>
  </tr>
  <tr>
    <td>Deletes profile of a user from Firebase Storage.</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Verifies if a user profile exists based on the deviceID.</td>
    <td></td>
  </tr>
</table>

<b>Event</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the organizer’s ID for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the title of the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the registration open date for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the registration deadline for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the number of maximum winners for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the number of maximum entrants for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the details for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the eventPictureURL for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the permission for geolocation for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the ListReference for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the LocationReference for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the QRcode for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the ID for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Accesses and edits information via getters and setters.</td>
    <td></td>
  </tr>
</table>

<b>EventManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates an event from a Firestore document.</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Adds an event to Firestore Storage.</td>
    <td>QRcodeManager, EventListsManager</td>
  </tr>
  <tr>
    <td>Generates a QR code for an event.</td>
    <td>QRcode</td>
  </tr>
  <tr>
    <td>Gets an event using the ID of the event from the Firestore Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Uploads an event picture to Firebase Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates an event picture in Firebase Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes event picture in Firebase Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes an event using the event’s ID.</td>
    <td></td>
  </tr>
</table>

<b>EventLists</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps eventID.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the number of maximum winners.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the number of maximum entrants.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the permission to enable geolocation.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the waiting list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the cancelled list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the chosen list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the winners’ list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the location list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Accesses and edits information through getters and setters.</td>
    <td></td>
  </tr>
</table>

<b>EventListsManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates an EventLists object from Firestore DocumentSnapshot.</td>
    <td>EventLists</td>
  </tr>
  <tr>
    <td>Adds an EventLists object to Firestore Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates an EventLists object in Firestore Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes an EventLists object from Firestore Storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Gets an EventLists object using ID.</td>
    <td></td>
  </tr>
  <tr>
    <td>Adds a user to the waiting list for an event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes a user from the waiting list for an event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Adds a user to the cancelled list of an event and remove them from the chosen list.</td>
    <td></td>
  </tr>
  <tr>
    <td>???</td>
    <td></td>
  </tr>
  <tr>
    <td>Adds a user to the winners list of an event and remove the user from the list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes a user from the chosen list of an event.</td>
    <td></td>
  </tr>
</table>

<b>Facility</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Stores name of the facility.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the latitude of the facility.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the longitude of the facility.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the location of the facility.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the description of the facility.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the pictureURL of the facility.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the events.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the deviceID.</td>
    <td></td>
  </tr>
  <tr>
    <td>Accesses and edits information through the getters and the setters.</td>
    <td></td>
  </tr>
</table>

<b>FacilityManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Verifies the existence of a facility using the deviceID.</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Adds a new facility to Firestore storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates the details of a given facility in the Firestore storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes a given facility from the Firestore storage.</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Gets a specific facility from the Firestore storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Uploads a facility picture to the Firestore storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates a facility picture URL in the Firestore storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes a facility picture URL from the Firestore storage.</td>
    <td></td>
  </tr>
</table>

<b>QRcode</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the QRcode.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the eventID.</td>
    <td></td>
  </tr>
  <tr>
    <td>Accesses and edits information via getters and setters.</td>
    <td></td>
  </tr>
</table>

<b>QRcodeManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates a QRcode object from a Firestore document snapshot.</td>
    <td>QRcode</td>
  </tr>
  <tr>
    <td>Adds a new QRcode to the Firestore storage.</td>
    <td></td>
  </tr>
  <tr>
    <td>Fetches a QRcode by its ID.</td>
    <td></td>
  </tr>
  <tr>
    <td>Retrieves the QRcode given the eventID of the specific event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes a QRcode object from the Firestore storage.</td>
    <td></td>
  </tr>
</table>

<b>Notification</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the notified status of the user for the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the title of the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the starting day of the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the starting month of the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the starting time of the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the ID of the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the message of the user for an event.</td>
    <td></td>
  </tr>
  <tr>
    <td>Accesses and edits information through getters and setters.</td>
    <td></td>
  </tr>
</table>

<b>NotificationManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Parses and returns a Notification object</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Unparses Notification to its previous form</td>
    <td></td>
  </tr>
  <tr>
    <td>Adds a notification to the Firestore storage</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates a notification in the Firestore storage</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes a notification in the Firestore storage</td>
    <td></td>
  </tr>
</table>



