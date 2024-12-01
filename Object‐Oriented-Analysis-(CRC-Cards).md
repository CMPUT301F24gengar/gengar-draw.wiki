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