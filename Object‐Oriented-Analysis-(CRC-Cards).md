# User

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

# Event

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

# EventLists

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
    <td>Adds a user to the winners list of an event and remove the user from the list.</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes a user from the chosen list of an event.</td>
    <td></td>
  </tr>
</table>

# Facility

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

# QRcode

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

# Notification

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

# Adapters

<b>EventAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays event details</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Shows or hides delete button</td>
    <td></td>
  </tr>
  <tr>
    <td>Shows or hides update button</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles event deletion</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Fetchs facility details</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Binds event data to views</td>
    <td></td>
  </tr>
  <tr>
    <td>Loads event images</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates to event details on click</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates to update event screen on click</td>
    <td></td>
  </tr>
</table>

<b>EventImageAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays event image</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Shows or hides delete button</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles event image deletion</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Loads event image</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates to event image deletion confirmation</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes event image from the list after deletion</td>
    <td></td>
  </tr>
  <tr>
    <td>Notifies adapter about item removal</td>
    <td></td>
  </tr>
</table>

<b>FacilityAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays facility profile picture</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Shows or hides delete button</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles facility deletion</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Loads facility profile picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates to facility deletion confirmation</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes facility from the list after deletion</td>
    <td></td>
  </tr>
  <tr>
    <td>Notifies adapter about item removal</td>
    <td></td>
  </tr>
</table>

<b>FacilityImageAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays facility profile picture</td>
    <td>Facility</td>
  </tr>
  <tr>
    <td>Shows or hides the delete button</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles facility image deletion</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Loads facility profile picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Sets default image when no picture is available</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates to facility image deletion confirmation</td>
    <td></td>
  </tr>
  <tr>
    <td>Removes facility image from the list after deletion</td>
    <td></td>
  </tr>
  <tr>
    <td>Notifies adapter about item removal</td>
    <td></td>
  </tr>
</table>

<b>NotificationAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays notification data</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Displays notification details</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles delete button action</td>
    <td>NotificationManager</td>
  </tr>
  <tr>
    <td>Deletes notification</td>
    <td></td>
  </tr>
  <tr>
    <td>Notifies adapter about item removal after deletion</td>
    <td></td>
  </tr>
  <tr>
    <td>Shows or hides delete button based on condition</td>
    <td></td>
  </tr>
</table>

<b>QRcodeAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays event data (title)</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Displays event QR code</td>
    <td>QRcode</td>
  </tr>
  <tr>
    <td>Handles delete button action</td>
    <td>QRcodeManager</td>
  </tr>
  <tr>
    <td>Deletes QR code of event</td>
    <td></td>
  </tr>
  <tr>
    <td>Notifies adapter about item removal after deletion</td>
    <td></td>
  </tr>
  <tr>
    <td>Generates and displays QR code from String</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles UI components</td>
    <td></td>
  </tr>
</table>

<b>UserProfileAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays user profile information</td>
    <td>UserProfile</td>
  </tr>
  <tr>
    <td>Handles delete button action</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Checks if the current device is the user being deleted</td>
    <td></td>
  </tr>
  <tr>
    <td>Deletes user profile if not current device</td>
    <td></td>
  </tr>
  <tr>
    <td>Shows or hides delete button based on ‘showDelete’ flag</td>
    <td></td>
  </tr>
  <tr>
    <td>Sets default profile initials when no picture exists</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles UI components for user profile</td>
    <td></td>
  </tr>
</table>

<b>UserProfileImageAdapter</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays user’s profile picture</td>
    <td>UserProfile</td>
  </tr>
  <tr>
    <td>Displays default image when no picture exists</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles delete button action for profile pictures</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Deletes user profile picture upon confirmation</td>
    <td></td>
  </tr>
  <tr>
    <td>Shows confirmation dialog before deleting the picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles error if deletion fails</td>
    <td></td>
  </tr>
</table>

# Fragments

<b>admin_events</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays and manage a list of events for admins.</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Searches events based on a query input by the admin.</td>
    <td>EventAdapter</td>
  </tr>
  <tr>
    <td>Handles navigation to the event details screen.</td>
    <td>event_details</td>
  </tr>
  <tr>
    <td>Fetches event data from Firestore.</td>
    <td></td>
  </tr>
  <tr>
    <td>Updates the list of events dynamically based on search queries.</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles UI interaction, such as button clicks and search bar input.</td>
    <td></td>
  </tr>
</table>

<b>admin_facility_profiles</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the list of facility profiles for admins to browse.</td>
    <td></td>
  </tr>
  <tr>
    <td>Allows admin to search facilities by name.</td>
    <td>FacilityAdapter</td>
  </tr>
  <tr>
    <td>Fetches facility data from Firebase Firestore and populates the list.</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Implements search functionality to filter facilities based on user input.</td>
    <td></td>
  </tr>
  <tr>
    <td>Switches between all facilities and search results using the RecyclerView adapter.</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles asynchronous facility data loading using a custom interface.</td>
    <td></td>
  </tr>
</table>

<b>admin_images</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays images of user profiles, facilities, and events.</td>
    <td>UserProfileImageAdapter</td>
  </tr>
  <tr>
    <td>Fetches and displays user profile images by default.</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Switches between displaying user profile images, facility images, and event images.</td>
    <td>FacilityImageAdapter</td>
  </tr>
  <tr>
    <td>Handles user interactions with buttons to load different categories of images.</td>
    <td>EventImageAdapter</td>
  </tr>
  <tr>
    <td>Fetches facilities and events data and update the UI with images from these categories.</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Manages the RecyclerView layout depending on the type of images being displayed (grid for images, linear for events).</td>
    <td></td>
  </tr>
  <tr>
    <td>Highlights the button of the currently selected category (User profiles, Facilities, Events).</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles Firebase fetch for images from Firestore (user profiles, facilities, events).</td>
    <td></td>
  </tr>
  <tr>
    <td>Ensures images are displayed once the data is fully loaded.</td>
    <td></td>
  </tr>
</table>

<b>admin_qrcodes</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays a list of QR codes fetched from Firebase</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Allows admin to search for events by event title</td>
    <td>QRcodeAdapter</td>
  </tr>
  <tr>
    <td>Updates the displayed QR codes based on search input</td>
    <td></td>
  </tr>
  <tr>
    <td>Manages fetching of events from Firebase and passing them to adapter</td>
    <td></td>
  </tr>
  <tr>
    <td>Displays the QR codes in a RecyclerView</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles search input to filter QR codes based on event title</td>
    <td></td>
  </tr>
</table>

<b>admin_user_profiles</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays a list of user profiles fetched from Firebase</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Allows admin to search for user profiles by user name</td>
    <td>UserProfileAdapter</td>
  </tr>
  <tr>
    <td>Updates the displayed user profiles based on search input</td>
    <td></td>
  </tr>
  <tr>
    <td>Manages fetching of user profiles from Firebase and passing them to adapter</td>
    <td></td>
  </tr>
  <tr>
    <td>Displays the user profiles in a RecyclerView</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles search input to filter user profiles based on name</td>
    <td></td>
  </tr>
</table>

<b>create_event</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manages the event creation UI</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Collects event data from the UI (title, dates, max winners, etc.)</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Handles user input validation for event creation</td>
    <td>EventLists</td>
  </tr>
  <tr>
    <td>Opens the facility fragment if the facility does not exist</td>
    <td>facility_profile</td>
  </tr>
  <tr>
    <td>Opens date and time pickers for event dates</td>
    <td></td>
  </tr>
  <tr>
    <td>Displays a selected image as event image</td>
    <td></td>
  </tr>
  <tr>
    <td>Creates event and uploads data to Firebase</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles event creation success/failure</td>
    <td></td>
  </tr>
  <tr>
    <td>Returns to the home screen or displays an error</td>
    <td></td>
  </tr>
  <tr>
    <td>Allows the user to cancel event creation</td>
    <td></td>
  </tr>
</table>

<b>event_details</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Fetches and updates event lists</td>
    <td>EventListsManager</td>
  </tr>
  <tr>
    <td>Provides details about the event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Fetches and manages user profiles for event participants</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Handles creating and sending notifications to users</td>
    <td>NotificationManager</td>
  </tr>
  <tr>
    <td>Accesses user’s current geolocation if required by the event</td>
    <td></td>
  </tr>
  <tr>
    <td>Manages and requests location permissions for accessing user’s geolocation</td>
    <td></td>
  </tr>
  <tr>
    <td>Generates the QR code for the event using event data</td>
    <td></td>
  </tr>
  <tr>
    <td>Displays the generated QR code image</td>
    <td></td>
  </tr>
  <tr>
    <td>Saves the generated QR code</td>
    <td></td>
  </tr>
  <tr>
    <td>Formats event dates for display in a new format</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles navigation to the home fragment when needed</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles user interactions with buttons like joining, leaving, and accepting invites</td>
    <td></td>
  </tr>
  <tr>
    <td>Displays messages to the user for actions like joining, leaving, or notification sending.</td>
    <td></td>
  </tr>
</table>

<b>facility_profile</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Manages UI for facility profile creation and update</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Handles location permissions and fetching location</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Opens User Profile fragment</td>
    <td></td>
  </tr>
  <tr>
    <td>Saves or updates facility information</td>
    <td></td>
  </tr>
  <tr>
    <td>Uploads facility pictures to Firebase</td>
    <td></td>
  </tr>
</table>

<b>my_events</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays and manages the user interface.</td>
    <td>EventAdapter</td>
  </tr>
  <tr>
    <td>Handles user interactions for viewing hosted/joined events and facility creation.</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles event fetching and event display in RecyclerView.</td>
    <td>FacilityManager</td>
  </tr>
  <tr>
    <td>Manages event list switching (hosted events, joined events)</td>
    <td></td>
  </tr>
  <tr>
    <td>Communicates with other fragments and activity (e.g., FacilityFragment, update_event).</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles facility check and related events.</td>
    <td></td>
  </tr>
</table>

<b>notifications</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the notifications UI</td>
    <td>NotificationAdapter</td>
  </tr>
  <tr>
    <td>Handles user interaction with the notification bell</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Manages the notification channel</td>
    <td>NotificationManager</td>
  </tr>
  <tr>
    <td>Sends notifications to the system</td>
    <td></td>
  </tr>
  <tr>
    <td>Fetches notifications from Firestore</td>
    <td></td>
  </tr>
  <tr>
    <td>Displays notifications in a RecyclerView</td>
    <td>NotificationAdapter</td>
  </tr>
</table>

<b>qr_scanner</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the QR scanner UI.</td>
    <td></td>
  </tr>
  <tr>
    <td>Initiates QR code scanning.</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles the QR code scanning result.</td>
    <td>QRcodeManager</td>
  </tr>
  <tr>
    <td>Fetches event details based on QRcode</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Navigates to the event details fragment</td>
    <td>event_details</td>
  </tr>
  <tr>
    <td>Handles errors during the QR code scan process.</td>
    <td></td>
  </tr>
  <tr>
    <td>Validates and processes QR code scanning results.</td>
    <td></td>
  </tr>
</table>

<b>register</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Displays the register UI</td>
    <td></td>
  </tr>
  <tr>
    <td>Allows the user to select a profile picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Validates user input</td>
    <td></td>
  </tr>
  <tr>
    <td>Creates and register a new user profile</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Uploads the profile picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates after successful registration</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles the result of the image selection</td>
    <td></td>
  </tr>
  <tr>
    <td>Manages the interaction with the parent activity</td>
    <td></td>
  </tr>
</table>

<b>update_event</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Fetches event and facility data from Firestore</td>
    <td></td>
  </tr>
  <tr>
    <td>Saves updated event details to Firestore</td>
    <td></td>
  </tr>
  <tr>
    <td>Handles event-related actions like uploading event pictures</td>
    <td>EventManager</td>
  </tr>
  <tr>
    <td>Loads event and facility images</td>
    <td></td>
  </tr>
  <tr>
    <td>Navigates back to the “my_events” fragment after the update is completed</td>
    <td></td>
  </tr>
  <tr>
    <td>Represents the event data and its properties</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Represents the facility data and its properties</td>
    <td>Facility</td>
  </tr>
</table>

<b>user_profile</b>
<table>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Fetches user profile data</td>
    <td>UserProfileManager</td>
  </tr>
  <tr>
    <td>Updates user profile data</td>
    <td></td>
  </tr>
  <tr>
    <td>Uploads and deletes profile pictures</td>
    <td></td>
  </tr>
  <tr>
    <td>Stores and retrieves profile pictures in Firebase Storage</td>
    <td></td>
  </tr>
  <tr>
    <td>Loads the user’s profile picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Manages fragment transactions, including navigating back to the homepage and opening the facility page</td>
    <td></td>
  </tr>
  <tr>
    <td>Represents user profile data, including name, email, phone number, and profile picture URL</td>
    <td></td>
  </tr>
