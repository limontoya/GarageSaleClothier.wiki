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
    <td>1. Clic on "Sign up" button on UI "Home" page</td>
    <td>2. Get request and Show UI "Sign Up"</td>
  </tr>
  <tr>
    <td>3. Fill the fields `name`, `phone`, `email` and `password`</td>
    <td>4. Validate on UI required fields</td>
  </tr>
  <tr>
    <td>5. Clic on "Sign Up!" button on UI "Sign Up" page</td>
    <td>6. Do (4.) and validate unique email</td>
  </tr>
  <tr>
    <td></td>
    <td>7. Creates a new User and return msg "Please, review your email to confirm sign up". Show "Sign In" page.</td>
  </tr>
  <tr>
    <td></td>
    <td>8. Send email with confirmation msg and Access Key</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 1</b></td>
  </tr>
  <tr>
    <td>3.1. Left one or more required fields on blank or invalid data</td>
    <td>4.1. Show error messages for each invalid field</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 2</b></td>
  </tr>
  <tr>
    <td>5.1. The email sent is already signed up</td>
    <td>6.1. Show error message and provide "Forgot password" link. Keeps on "Sign Up" page.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 3</b></td>
  </tr>
  <tr>
    <td>6.1.1. Clic on "Forgot password" link</td>
    <td>6.1.2. Show UI "Forgot Password"</td>
  </tr>
  <tr>
    <td>6.1.3. Writes email on "Email field" and clic on "Remember me" button </td>
    <td>6.1.4. Validates email and updates "Access Key". Send an email with new Access key. Show msg "Please review email to update Password. Show UI "Reset password"</td>
  </tr>
  <tr>
    <td>6.1.5. Fill required fields `New password`, `Confirm new password`, `Access key` on UI "Reset password". Clic "OK" Button</td>
    <td>6.1.6. Update User's new password. Show UI "Home" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 4</b></td>
  </tr>
  <tr>
    <td>6.1.5.1. Validates Exception 1. Access key is in blank or incorrect.</td>
    <td>6.1.5.2. Show error msgs from Exc1. Show msg "Please, enter the Access key sent to your email. If problem persists, please generate a new Access Key."</td>
  </tr>
</table>