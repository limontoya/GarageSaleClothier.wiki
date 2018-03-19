<table style="width:100%;border:1px solid lightgrey;" border="1">
  <tr>
    <th colspan="2"><b>Use case 1: User management</b></th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 1.1. Create User</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Unregistered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">1. Click on "Sign up" button on UI "Home" page</td>
    <td style="width:50%">2. Get request and Show UI "Sign Up"</td>
  </tr>
  <tr>
    <td style="width:50%">3. Fill the fields `name`, `phone`, `email` and `password`</td>
    <td style="width:50%">4. Validate on UI required fields</td>
  </tr>
  <tr>
    <td style="width:50%">5. Click on "Sign Up!" button on UI "Sign Up" page</td>
    <td style="width:50%">6. Do (4.) and validate unique email</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">7. Creates a new User and return msg "Please, review your email to confirm sign up". Show "Sign In" page.</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">8. Send email with confirmation msg and Access Key</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 1</b></td>
  </tr>
  <tr>
    <td style="width:50%">3.1. Left one or more required fields on blank or invalid data</td>
    <td style="width:50%">4.1. Show error messages for each invalid field</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 2</b></td>
  </tr>
  <tr>
    <td style="width:50%">5.1. The email sent is already signed up</td>
    <td style="width:50%">6.1. Show error message and provide "Forgot password" link. Keeps on "Sign Up" page.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 3</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1.1. Click on "Forgot password" link</td>
    <td style="width:50%">6.1.2. Show UI "Forgot Password"</td>
  </tr>
  <tr>
    <td style="width:50%">6.1.3. Writes email on "Email field" and click on "Remember me" button </td>
    <td style="width:50%">6.1.4. Validates email and updates "Access Key". Send an email with new Access key. Show msg "Please review email to update Password". Show UI "Reset password"</td>
  </tr>
  <tr>
    <td style="width:50%">6.1.5. Fill required fields `New password`, `Confirm new password`, `Access key` on UI "Reset password". Click "OK" Button</td>
    <td style="width:50%">6.1.6. Update User's new password. Show UI "Home" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 4</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1.5.1. Validates Exception 1. Access key is in blank or incorrect.</td>
    <td style="width:50%">6.1.5.2. Show error msgs from Exc1. Show msg "Please, enter the Access key sent to your email. If problem persists, please generate a new Access Key."</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 1.2. Show User</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">1. Click on "Sign in" button on UI "Home" page</td>
    <td style="width:50%">2. Get request and show UI "Sign In"</td>
  </tr>
  <tr>
    <td style="width:50%">3. Fill fields `email`, `password`</td>
    <td style="width:50%">4. Validate on UI required fields</td>
  </tr>
  <tr>
    <td>5. Click on "Sign in" button on UI "Sign In" page</td>
    <td>6. (Do 4.) Validate email and password</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">7. Find User with email and password and return msg "Welcome `User.name`" Show UI "Welcome" keep User's session</td>
  </tr>
  <tr>
    <td style="width:50%">8. Click on "Profile" on UI "Welcome" page</td>
    <td style="width:50%">9. Show UI "Profile" with User data `name`, `phone` and `email```</td>
  </tr><tr>
    <td colspan="2"><b>Exception 1</b></td>
  </tr>
  <tr>
    <td style="width:50%">3.1. Left one or more required fields on blank or invalid data</td>
    <td style="width:50%">4.1. Show error messages for each invalid field</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 5</b></td>
  </tr>
  <tr>
    <td style="width:50%">5.1. The email doesn't exist on DB</td>
    <td style="width:50%">6.1. Show error msg "The email is not valid, Please Sign Up first" provide "Sign Up" link. Keeps on "Home" page</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 1.3. Delete User</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">1. User is signed in, is on UI "Welcome" page</td>
  </tr>
  <tr>
    <td style="width:50%">2. Click on "Profile" button on UI "Welcome" page</td>
    <td style="width:50%">3. Get request and Show UI "Profile"</td>
  </tr>
  <tr>
    <td style="width:50%">4. Click on "Drop out" on "Profile" page</td>
    <td style="width:50%">5. Show Confirm msg "Are you sure? This cannot be undone."</td>
  </tr>
  <tr>
    <td style="width:50%">6. Click on "OK" button on Confirm msg</td>
    <td style="width:50%">7. Delete User's data including: Catalog, Sales. When finish, show msg "User has drop out Garage sale clothier" and and show UI "Home" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 6</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Click on "Cancel" on Confirm msg</td>
    <td style="width:50%">7.1. Show UI "Profile"</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 1.4. Update User</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">1. User is signed in, is on UI "Welcome" page</td>
  </tr>
  <tr>
    <td style="width:50%">2. Click on "Profile" on UI "Welcome" page</td>
    <td style="width:50%">3. Get request and show UI "Profile" page</td>
  </tr>
  <tr>
    <td style="width:50%">4. Click on "Edit" button on UI "Profile" page</td>
    <td style="width:50%">5. Show UI "Edit Profile" page. Fields `Name`, `Phone` are available to edit</td>
  </tr>
  <tr>
    <td style="width:50%">6. Edit fields `Name`, `Phone` and click "Save" button</td>
    <td style="width:50%">7. Update fields `Name`, `Phone`. Show msg "Changes saved". Show UI "Profile" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 7</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Click on "Save" button and didn't make any changes.</td>
    <td style="width:50%">7.1. Show msg "No changes were made". Show UI "Profile"</td>
  </tr>
</table>