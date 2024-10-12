# User

<b>UserActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the values stored in User gotten from UserList (from UserStorageController)</td>
    <td>UserStorageController</td>
  </tr>
  <tr>
    <td>Display a button that lets the user edit the user's values in UserEditActivity</td>
    <td>UserEditActivity</td>
  </tr>
  <tr>
    <td>Display a button that lets the user edit the user's values in User</td>
    <td>User</td>
  </tr>
</table>

<b>UserEditActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the values stored in User gotten from UserList (from UserStorageController)</td>
    <td>UserStorageController</td>
  </tr>
  <tr>
    <td>Allow editing or deletion of the values displayed</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Validate any edits made to a user's values</td>
    <td></td>
  </tr>
  <tr>
    <td>If the user confirms these changes, the changes should be sent to the UserStorageController</td>
    <td></td>
  </tr>
</table>

<b>UserStorageActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Display each user's name, email, phone number (optional), and profile picture</td>
    <td>UserStorageController</td>
  </tr>
  <tr>
    <td>Allow the user to create a new User</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Allow the admin user to select a user and go to UserActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the UserList (from UserStorageController)</td>
    <td></td>
  </tr>
</table>

<b>UserStorageController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Store a UserList which is composed of all Users contained in the UserDB</td>
    <td>UserStorageActivity</td>
  </tr>
  <tr>
    <td>Get and keeps the most current values of every User in UserList</td>
    <td>UserDB</td>
  </tr>
  <tr>
    <td>Get the most current name for every User in UserList from UserDB</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Get the most current email for every User in UserList from UserDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current password for every User in UserList from UserDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current phone number for every User in UserList from UserDB (optional)</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current profile picture for every User in UserList from UserDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell UserDB to remove a user</td>
    <td></td>
  </tr>
  <tr>
    <td>Send the UserList to UserStorageActivity to be displayed</td>
    <td></td>
  </tr>
  <tr>
    <td>Send a User in UserList to UserActivity to be displayed</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the UserDB about changes made in UserActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the UserDB about changes made in UserStorageActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the User class to update its values</td>
    <td></td>
  </tr>
</table>

<b>UserDB</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates a new user with a name, email, password, phone number (optional), and profile picture in the Firebase Firestore database</td>
    <td>UserDBConnector</td>
  </tr>
  <tr>
    <td>Update the values of a user in the Firebase Firestore database</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Read the values of a User in the Firebase Firestore database</td>
    <td></td>
  </tr>
  <tr>
    <td>Delete a user in the Firebase Firestore database</td>
    <td></td>
  </tr>
</table>

<b>UserDBConnector</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Connects to the Firebase Firestore database</td>
    <td>UserDB</td>
  </tr>
</table>

<b>User</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the name of the user</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the email of the user</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the password of the user</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the phone number of the user (optional)</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the profile picture of the user</td>
    <td></td>
  </tr>
</table>

<b>UserManagementController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manage user-related functions like authentication, profile management, and participation in events</td>
    <td>UserStorageController</td>
  </tr>
  <tr>
    <td>Coordinate user interactions with events (registration, cancellation)</td>
    <td>EventFlowManager</td>
  </tr>
  <tr>
    <td>Facilitate user data updates and management</td>
    <td>EntrantFlowController</td>
  </tr>
</table>

# Admin

<b>AdminDB</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates a new admin with an email and a password in the Firebase Firestore database</td>
    <td>AdminDBConnector</td>
  </tr>
  <tr>
    <td>Update the value of the admin stored in Firebase Firestore database</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Read the value of the Admin from the Firebase Firestore database</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes an Admin from the Firebase Firestore database</td>
    <td></td>
  </tr>
</table>

<b>AdminDBConnector</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Connects to the Firebase Firestore database</td>
    <td>AdminDB</td>
  </tr>
</table>

<b>Admin</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the email of the admin</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Keeps the password of the admin</td>
    <td></td>
  </tr>
</table>

<b>AdminProfileManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Allow administrators to browse and remove profiles that violate app policies</td>
    <td>UserStorageController</td>
  </tr>
  <tr>
    <td>Remove user profiles and related data (e.g., event participations, profile picture) if necessary</td>
    <td>UserDB</td>
  </tr>
  <tr>
    <td>Provide administrators with access to view profile details, including contact information</td>
    <td>AdminDB</td>
  </tr>
</table>

<b>AdminFacilitiesManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Allow administrators to browse and remove facilities that violate app policies</td>
    <td>FacilityStorageController</td>
  </tr>
  <tr>
    <td>Remove facilities and related data (e.g., events organized by the facility) if necessary</td>
    <td>FacilityDB</td>
  </tr>
  <tr>
    <td>Provide an interface for the admin to manage facility information</td>
    <td>AdminDB</td>
  </tr>
</table>

<b>AdminManagementController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Oversee admin functions like removing inappropriate users, events, and facilities</td>
    <td>UserManagementController</td>
  </tr>
  <tr>
    <td>Allow admins to manage facilities, users, and events at a higher level</td>
    <td>FacilityStorageController</td>
  </tr>
  <tr>
    <td>Provide administrative control over system components for moderation and compliance with policies</td>
    <td>EventFlowManager</td>
  </tr>
</table>

# Facility

<b>FacilityActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the values stored in Facility gotten from FacilityList (from FacilityStorageController)</td>
    <td>FacilityStorage Controller</td>
  </tr>
  <tr>
    <td>Display a button that lets the user edit this facility in FacilityEditActivity</td>
    <td>FacilityEditActivity</td>
  </tr>
  <tr>
    <td>Display a button that lets the user edit this facility in FacilityEditActivity</td>
    <td>Facility</td>
  </tr>
</table>

<b>FacilityEditActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the values stored in Facility gotten from FacilityList (from FacilityStorageController) </td>
    <td>FacilityStorageController</td>
  </tr>
  <tr>
    <td>Allow editing or deletion of the values displayed</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Validates any edits made to facility's values</td>
    <td></td>
  </tr>
  <tr>
    <td>If the user confirms these changes, the changes should be sent to the FacilityStorageController</td>
    <td></td>
  </tr>
</table>

<b>FacilityStorageActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Display each organizer's email, facility name, facility location, and facility picture</td>
    <td>FacilityStorageController</td>
  </tr>
  <tr>
    <td>Allow the organizer user to create a new Facility</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Allow the admin user to select a Facility and go to FacilityActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the FacilityList (from FacilityStorageController)</td>
    <td></td>
  </tr>
</table>

<b>FacilityStorageController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Store a FacilityList which is composed of all Facilities contained in the FacilityDB</td>
    <td>FacilityStorageActivity</td>
  </tr>
  <tr>
    <td>Get and keeps the most current values of every Facility in FacilityList</td>
    <td>FacilityDB</td>
  </tr>
  <tr>
    <td>Get the most current organizer email for every Facility in FacilityList from FacilityDB</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Get the most current facility name for every Facility in FacilityList from FacilityDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current facility location for every Facility in FacilityList from FacilityDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current facility picture for every Facility in FacilityList from FacilityDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell FacilityDB to remove a Facility</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Send the FacilityList to FacilityStorageActivity to be displayed</td>
    <td></td>
  </tr>
  <tr>
    <td>Send a Facility in FacilityList to FacilityActivity to be displayed</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the FacilityDB about changes made in FacilityActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the FacilityDB about changes made in FacilityStorageActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the Facility class to update its values</td>
    <td></td>
  </tr>
</table>

<b>FacilityDB</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Create a new facility with an organizer email, facility name, facility location, and facility picture in the Firebase Firestore database</td>
    <td>FacilityDBConnector</td>
  </tr>
  <tr>
    <td>Updates the values of a facility in the Firebase Firestore database</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Read the values of a facility in the Firebase Firestore database</td>
    <td></td>
  </tr>
  <tr>
    <td>Delete a facility in the Firebase Firestore database</td>
    <td></td>
  </tr>
</table>

<b>FacilityDBConnector</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Connects to the Firebase Firestore database</td>
    <td>FacilityDB</td>
  </tr>
</table>

<b>Facility</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps email of organizer</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Keeps the facility name</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the facility location</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the facility picture</td>
    <td></td>
  </tr>
</table>

<b>FacilityManagementController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manage facilities, including their creation, modification, and removal</td>
    <td>FacilityStorageController</td>
  </tr>
  <tr>
    <td>Coordinate the relationship between facilities and events hosted within them</td>
    <td>EventFlowManager</td>
  </tr>
  <tr>
    <td>Handle facility-related data storage and retrieval</td>
    <td>AdminManagementController</td>
  </tr>
</table>


# Event

<b>EventActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the values stored in Events gotten from EventList (from EventStorageController)</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Display a button that lets the user edit this event in EventEditActivity</td>
    <td>EventEditActivity</td>
  </tr>
  <tr>
    <td>Display a button that lets the user edit this event in Event</td>
    <td>Event</td>
  </tr>
</table>

<b>EventEditActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the values stored in Events gotten from EventList (from EventStorageController)</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Allow editing or deletion of the values displayed</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Validate any edits made to an event's values</td>
    <td></td>
  </tr>
  <tr>
    <td>If the user confirms these changes, the changes should be sent to the EventStorageController</td>
    <td></td>
  </tr>
</table>

<b>EventStorageActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Display each event's organizer email, event title, registration opens date, registration deadline date, starting date, starting time, maximum winners, maximum entrants (optional), event details, poster picture, and QR code (from EventStorageController)</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Allow the user to create an Event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Allow the user to select an Event and go to EventActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the EventList (from EventStorageController)</td>
    <td></td>
  </tr>
</table>

<b>EventStorageController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Store an EventList which is composed of all Events contained in the EventDB</td>
    <td>EventStorageActivity</td>
  </tr>
  <tr>
    <td>Gets and keeps the most current values of every Event in EventList</td>
    <td>EventDB</td>
  </tr>
  <tr>
    <td>Get the most current organizer email for every Event in EventList from EventDB</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Get the most current event title for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current registration opens date for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current registration deadline date for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current starting date for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current starting time for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current maximum winners for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current maximum entrants for every Event in EventList from EventDB (optional)</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current event details for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current poster picture for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the most current QR code for every Event in EventList from EventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell EventDB to remove an event</td>
    <td></td>
  </tr>
  <tr>
    <td>Send the EventList to EventStorageActivity to be displayed</td>
    <td></td>
  </tr>
  <tr>
    <td>Send an Event in EventList to EventActivity to be displayed</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the EventDB about changes made in EventActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the EventDB about changes made in EventStorageActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Tell the Event class to update its values</td>
    <td></td>
  </tr>
</table

<b>EventDB</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Creates a new event with organizer email, an event title, registration opens date, registration deadline date, starting date, starting time, maximum winners, maximum entrants (optional), event details, poster picture, and QR code in the Firebase Firestore database</td>
    <td>EventDBConnector</td>
  </tr>
  <tr>
    <td>Updates the values of an event in the Firebase Firestore database </td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Reads the values of an event in the Firebase Firestore database</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes an event in the Firebase Firestore database</td>
    <td></td>
  </tr>
</table>

<b>EventDBConnector</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Connects to the Firebase Firestore database</td>
    <td>EventDB</td>
  </tr>
</table>

<b>Event</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps email of the organizer of the event</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Keeps the event title of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the date that registration opens of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the registration deadline date of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the starting date of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the starting time of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the maximum number of winners of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the maximum number of entrants of the event (optional)</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the details of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the poster picture of the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the QR code of the event</td>
    <td></td>
  </tr>
</table>

<b>EventPosterManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Allow organizers to upload, update, and remove event posters for events</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Display the event poster when entrants view event details</td>
    <td>EventActivity</td>
  </tr>
  <tr>
    <td>Ensure that the poster image is stored and updated in the database</td>
    <td>EventDB</td>
  </tr>
</table>

<b>CapacityManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Enforce capacity limits for events and manage overflow via the waiting list</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Block new entrants from joining once the event is full and reopen the waiting list if spaces become available</td>
    <td>EntrantFlowController</td>
  </tr>
  <tr>
    <td>Track and update the current number of participants</td>
    <td>EventFlowManager</td>
  </tr>
</table>

<b>EventFlowManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manage the event lifecycle, from creation to participant selection</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Enforce event capacity limits and registration deadlines</td>
    <td>CapacityManager</td>
  </tr>
  <tr>
    <td>Handle participant cancellations and resampling of waiting list entrants</td>
    <td>EntrantFlowController</td>
  </tr>
</table>

# EntrantJoinEvent

<b>EntrantJoinEventActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays EntrantJoinEvent's information obtained from EntrantJoinEventController</td>
    <td>EntrantJoinEventController</td>
  </tr>
  <tr>
    <td>Displays buttons that let the user edit the status values in EntrantJoinEvent</td>
    <td>EntrantJoinEvent</td>
  </tr>
  <tr>
    <td>Upon user confirmation, sends new EntrantJoinEvent information to EntrantJoinEventController</td>
    <td></td>
  </tr>
</table>

<b>EntrantJoinEventAddActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Takes input from a user that indicates a new EntrantJoinEvent</td>
    <td>EntrantJoinEventController</td>
  </tr>
  <tr>
    <td>Displays buttons that let the user set the status values in EntrantJoinEvent </td>
    <td>EntrantJoinEvent</td>
  </tr>
  <tr>
    <td>Upon user confirmation, sends new EntrantJoinEvent information to EntrantJoinEventController</td>
    <td></td>
  </tr>
</table>

<b>EntrantJoinEventStorageActivity</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Display each EntrantJoinEvent's entrant email, event title, entrant's waitList status, entrant's chosen status, and entrant's acceptance status (from EntrantJoinEventStorageController)</td>
    <td>EntrantJoinEventStorageController</td>
  </tr>
  <tr>
    <td>Allow the user to select an EntrantJoinEvent and go to EntrantJoinEventActivity</td>
    <td></td>
  </tr>
  <tr>
    <td>Get the EntrantJoinEvent list (from EntrantJoinEventStorageController)</td>
    <td></td>
  </tr>
</table>

<b>EntrantJoinEventStorageController</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Gets any user-made confirmed changes from EntrantJoinEventActivity</td>
    <td>EntrantJoinEventDB</td>
  </tr>
  <tr>
    <td>Gets any user-made new EntrantJoinEvents from EntrantJoinEventAddActivity</td>
    <td>EntrantJoinEventActivity</td>
  </tr>
  <tr>
    <td>Updates EntrantJoinEventDB by adding an EntrantJoinEvent</td>
    <td>EntrantJoinEventAddActivity</td>
  </tr>
  <tr>
    <td>Updates EntrantJoinEventDB by editing an EntrantJoinEvent</td>
    <td>EntrantJoinEvent</td>
  </tr>
  <tr>
    <td>Provides EntrantJoinEventActivity with a List of EntrantJoinEvents (EntrantJoinEventList), queried from EntrantJoinEventDB (e.g., queried by entrant email, event title and waitList status, event title and chosen status, or event title and acceptance status)</td>
    <td></td>
  </tr>
  <tr>
    <td>Provides EntrantJoinEventActivity with one EntrantJoinEvent object to display, queried from EntrantJoinEventDB</td>
    <td></td>
  </tr>
  <tr>
    <td>Send the EntrantJoinEventList, queried from EntrantJoinEventDB to EntrantJoinEventStorageActivity to be displayed</td>
    <td></td>
  </tr>
</table>

<b>EntrantJoinEventDB</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Create a new EntrantJoinEvent with a joining entrant's email, an event title, the entrant's waitList status, the entrant's chosen status, and the entrant's acceptance status in the Firebase Firestore database</td>
    <td>EntrantJoinEventDBConnector</td>
  </tr>
  <tr>
    <td>Update the values of an EntrantJoinEvent in the Firebase Firestore database </td>
    <td>EntrantJoinEvent</td>
  </tr>
  <tr>
    <td>Read the values of an EntrantJoinEvent in the Firebase Firestore database</td>
    <td></td>
  </tr>
  <tr>
    <td>Delete an EntrantJoinEvent in the Firebase Firestore database</td>
    <td></td>
  </tr>
</table>

<b>EntrantJoinEventDBConnector</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Connects to the Firebase Firestore database</td>
    <td>EntrantJoinEventDB</td>
  </tr>
</table>

<b>EntrantJoinEvent</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Keeps the entrant's email who is signing up for the event</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Keeps the event title of the event sign up</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Keeps the entrant's waitList status (joined, unjoined, event canceled)</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the entrant's chosen status (chosen, unchosen, waiting)</td>
    <td></td>
  </tr>
  <tr>
    <td>Keeps the entrant's acceptance status (accepted, declined, canceled, not chosen)</td>
    <td></td>
  </tr>
</table>

<b>WaitingListManager</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manage the event's waiting list by adding entrants when they join the waiting list</td>
    <td>EntrantJoinEventController</td>
  </tr>
  <tr>
    <td>Remove entrants when they leave or are selected for the event</td>
    <td>EventStorageController</td>
  </tr>
  <tr>
    <td>Handle updates to the waiting list based on the event’s resampling process</td>
    <td>EntrantJoinEventDB</td>
  </tr>
</table>

<b>EntrantFlowController<b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manage entrant registration and participation in events</td>
    <td>EventFlowManager</td>
  </tr>
  <tr>
    <td>Handle waiting list management and re-sampling when participants decline</td>
    <td>CapacityManager</td>
  </tr>
  <tr>
    <td>Track entrant status throughout the event lifecycle</td>
    <td>UserManagementController</td>
  </tr>
</table>