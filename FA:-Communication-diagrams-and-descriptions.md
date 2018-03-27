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
    <td style="width:50%">3. Fill the fields `name`, `phone`, `email` and `password` then Click on "Sign Up!" button on UI "Sign Up" page.</td>
    <td style="width:50%">4. Validate on UI required fields and validate unique email</td>
  </tr>
  <tr>
    <td style="width:50%">&nbsp;</td>
    <td style="width:50%">5. Persist data in order to Create an User.<br>6. Insert User, add an ID, fields and the date of creation.<br>7. Return User created and persist It.<br>8. Return User persisted to Send email.</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">9. Prepare email of User created and Send email with confirmation msg and Access Key.</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">10. Return success message of user Created to Persistence. <br>11. Return success message of User created to Control. <br>12. Call UI "Sign In" and show success message of User created.<br>13. Show UI "Sign In".</td>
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
    <td style="width:50%">14. Click on "Forgot password" link on UI "SignUp" page.</td>
    <td style="width:50%">15. Show UI "Forgot Password"</td>
  </tr>
  <tr>
    <td style="width:50%">16. Writes email on "Email field" and click on "Remember me" button on UI "Forgot password" page.</td>
    <td style="width:50%">16.1 Validates UI Fields. <br>17. Validates Users email existence.<br>18. Make Users email persistent. <br>19. Update User's "Access Key" and the date of update.<br>20. Return User persisted to Send email.</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">21. Prepare email of User updated.<br>22. Send email with information msg "Please review email to update Password" and a new Access Key.</td>
  </tr>
<tr>
    <td style="width:50%"></td>
    <td style="width:50%">23. Return success message of user updated to Persistence.<br>24. Return success message of User updated to Control.<br>25. Call UI "Reset Password" and show success message of User updated.</td>
  </tr>
  <tr>
    <td style="width:50%">26. Fill required fields `New password`, `Confirm new password`, `Access key` on UI "Reset password". Click "OK" Button</td>
    <td style="width:50%">27. Update User's password.<br>28. Persist Users new password and validate Access key given.<br>29. Update User's new password and the date of update.</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">30. Return User persisted to Send email.<br>31. Prepare email of User updated.<br>32. Send email with information msg "Your password has been successfully updated!".</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">33. Return success message of user updated to Persistence.<br>34. Return success message of User updated to Control.<br>35. Call UI "Sign In" and show success message of User updated.<br>36. Display UI "Sign In" page.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 4</b></td>
  </tr>
  <tr>
    <td style="width:50%">26.1. Validates Exception 1. Access key is in blank or incorrect.</td>
    <td style="width:50%">26.2. Show error msgs from Exc1. Show msg "Please, enter the Access key sent to your email. If problem persists, please generate a new Access Key."</td>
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
    <td style="width:50%">9. Show UI "Profile" with User data `name`, `phone` and `email`</td>
  </tr>
<tr>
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
    <td style="width:50%">7. Delete User's data including: Catalog, Sales. When finish, show msg "User has drop out Garage sale clothier" and show UI "Home" page</td>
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
    <td style="width:50%">7. Update fields `Name`, `Phone` and the date of update. Show msg "Changes saved". Show UI "Profile" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 7</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Click on "Save" button and didn't make any changes.</td>
    <td style="width:50%">7.1. Show msg "No changes were made". Show UI "Profile"</td>
  </tr>
  <tr>
    <th colspan="2"><b>Use case 2: Product management</b></th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 2.1. Add Product</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">&nbsp;</td>
    <td style="width:50%">1. User is signed in and has landed on UI "Welcome" page.</td>
  </tr>
  <tr>
    <td style="width:50%">2. Click on "New product" button</td>
    <td style="width:50%">3. Get request and Show UI "Add Product" page. </td>
  </tr>
  <tr>
    <td style="width:50%">4. Fill form with required fields: `Name`, `Price`, `Supplier` and the required Dropdown menus: `Brand`, `Gender` and `Size`. The not required fields are: `Color`, `Type`, `Tag price`, `Web price` and is allowed to upload maximum three (3) pictures.</td>
    <td style="width:50%">5. If Tag price is empty, provide `Web price`, `Web link`. <br>6. Validate on UI required fields.</td>
  </tr>
  <tr>
    <td style="width:50%">7. Click on "Add product" button on UI "Add Product" page</td>
    <td style="width:50%">8. Creates a new Product, add an ID, updates product `Status` to "Available", add the date of creation and return msg "Product added to `User.name`'s Garage Sale". Update Product list. Show "Add product" page. <i>Status options are: "Available", "Sold" and "Gift".</i></td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 1</b></td>
  </tr>
  <tr>
    <td style="width:50%">3.1. Left one or more required fields on blank or invalid data</td>
    <td style="width:50%">4.1. Show error messages for each invalid field</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 8</b></td>
  </tr>
  <tr>
    <td style="width:50%">4.1. If Dropdown menu `Brand` is empty, Click on "New brand" button.</td>
    <td style="width:50%">5.1. Get request and prompt UI Form "New Brand" page</td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Fill the required fields `Name` and `Model` and click on "Add brand" button.</td>
    <td style="width:50%">6.2. Catch Exception 1, if Form is filled up then Create new Brand, add an ID and the date of creation.<br>6.3. Update Brand's List.</td>
  </tr>
  <tr>
    <td style="width:50%">6.4. Close UI "New Brand". Click on `Brand` dropdown Menu and select a Brand</td>
    <td style="width:50%">&nbsp;</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 9</b></td>
  </tr>
  <tr>
    <td style="width:50%">4.1. If Dropdown menu `Gender` is empty, Click on "New gender" button.</td>
    <td style="width:50%">5.1. Get request and prompt UI Form "New Gender" page</td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Fill the required field `Name` and click on "Add gender" button.</td>
    <td style="width:50%">6.2. Catch Exception 1, if Form is filled up then Create new Gender, add an ID and the date of creation.<br>6.3. Update Gender's List.</td>
  </tr>
  <tr>
    <td style="width:50%">6.4. Close UI "New Gender". Click on `Gender` dropdown Menu and select a Gender</td>
    <td style="width:50%">&nbsp;</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 10</b></td>
  </tr>
  <tr>
    <td style="width:50%">4.1. If Dropdown menu `Size` is empty, Click on "New size" button.</td>
    <td style="width:50%">5.1. Get request and prompt UI Form "New Size" page</td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Fill the required fields `Name` and click on "Add size" button.</td>
    <td style="width:50%">6.2. Catch Exception 1, if Form is filled up then Create new Size, add an ID and the date of creation.<br>6.3. Update Size's List.</td>
  </tr>
  <tr>
    <td style="width:50%">6.4. Close UI "New Size". Click on `Size` dropdown Menu and select a Size</td>
    <td style="width:50%">&nbsp;</td>
  </tr><tr>
    <td colspan="2"><b>Exception 11</b></td>
  </tr>
  <tr>
    <td style="width:50%">4.1. If Dropdown menu `Color` is empty, Click on "New color" button.</td>
    <td style="width:50%">5.1. Get request and prompt UI Form "New Color" page</td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Fill the required fields `Name` and click on "Add color" button.</td>
    <td style="width:50%">6.2. Catch Exception 1, if Form is filled up then Create new Color, add an ID and the date of creation.<br>6.3. Update Color's List.</td>
  </tr>
  <tr>
    <td style="width:50%">6.4. Close UI "New Color". Click on `Color` dropdown Menu and select a color</td>
    <td style="width:50%">&nbsp;</td>
  </tr><tr>
    <td colspan="2"><b>Exception 12</b></td>
  </tr>
  <tr>
    <td style="width:50%">4.1. If Dropdown menu `Type` is empty, Click on "New type" button.</td>
    <td style="width:50%">5.1. Get request and prompt UI Form "New Type" page</td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Fill the required fields `Name` and click on "Add type" button.</td>
    <td style="width:50%">6.2. Catch Exception 1, if Form is filled up then Create new Type, add an ID and the date of creation.<br>6.3. Update Type's List.</td>
  </tr>
  <tr>
    <td style="width:50%">6.4. Close UI "New Type". Click on `Type` dropdown Menu and select a type</td>
    <td style="width:50%">&nbsp;</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 13</b></td>
  </tr>
  <tr>
    <td style="width:50%">5.1. With an empty "Tag price", you are allowed to fill the new fields: `Web price` and `Web link`, they are not required to submit the new Product.</td>
    <td style="width:50%">6.1. Saves data.</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 2.2. Show Product</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">&nbsp;</td>
    <td style="width:50%">1. User is signed in and has landed on UI "Welcome" page.</td>
  </tr>
  <tr>
    <td style="width:50%">2. Click on "Catalog" button</td>
    <td style="width:50%">3. Get request and Show UI "Show Product" page. </td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">4. Find all Products sorted by date created on descending order as a table. The products list has a second sort by Status "Available", "Sold" and "Gift". User is allowed to sort by any field and search by ID, name, brand, color and size.</td>
  </tr>
  <tr>
    <td style="width:50%">5. Click on "PDF"</td>
    <td style="width:50%">6. Find all products and print them on a PDF file. Show msg "Download is in process. Please wait, PDF file is going to download automatically to your device."</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 14</b></td>
  </tr>
  <tr>
    <td style="width:50%">No data is available.</td>
    <td style="width:50%">4.1. Show msg "Your catalog is empty. Please add a product.</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 2.3. Delete Product</td>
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
    <td style="width:50%">2. Click on "Catalog" button on UI "Welcome" page</td>
    <td style="width:50%">3. Get request and Show UI "Catalog"</td>
  </tr>
  <tr>
    <td style="width:50%">4. Click on "Drop products" on "Catalog" page</td>
    <td style="width:50%">5. Show a column next to ID, with checkboxes. Show msg "If box is checked, that product is going to be deleted."</td>
  </tr>
  <tr>
    <td style="width:50%">6. Click on one or more products checkbox(es)</td>
    <td style="width:50%">7. Show a confirm msg "Are you sure? This cannot be undone."</td>
  </tr>
  <tr>
    <td style="width:50%">8. Click on "OK" button on Confirm msg</td>
    <td style="width:50%">9. Delete Product data by ID. When finish, show msg "`User.name` has deleted [quantity] product(s) from Garage sale clothier." and show UI "Catalog" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 15</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Click on "Cancel" on Confirm msg</td>
    <td style="width:50%">7.1. Show UI "Catalog" and hide the column next to ID, with checkboxes.</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 2.4. Update Product</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">&nbsp;</td>
    <td style="width:50%">1. User is signed in and has landed on UI "Welcome" page.</td>
  </tr>
  <tr>
    <td style="width:50%">2. Click on "Update product" button</td>
    <td style="width:50%">3. Get request and Show UI "Catalog" page. Show the Products list.</td>
  </tr>
  <tr>
    <td style="width:50%">4. Double click on the Product to update. Fill form with required fields: `Name`, `Price`, `Supplier` and the required Dropdown menus: `Brand`, `Gender` and `Size`. The not required fields are: `Status`, `Color`, `Type`, `Tag price`, `Web price` and is allowed to upload maximum three (3) pictures.</td>
    <td style="width:50%">5. If Tag price is empty, provide `Web price`, `Web link`. Validate on UI required fields.</td>
  </tr>
  <tr>
    <td style="width:50%">6. Click on "Update product" button on UI "Catalog" page</td>
    <td style="width:50%">7. Updates a Product by ID, the date of update and return msg "Product updated to `User.name`'s Garage Sale". Update Product list. Show "Catalog" page.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 16</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Click on "Cancel" button</td>
    <td style="width:50%">7.1. Show msg "No changes were made."</td>
  </tr>
  <tr>
    <th colspan="2"><b>Use case 3: Sale</b></th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 3.1. Calculate profit</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">&nbsp;</td>
    <td style="width:50%">1. User is signed in and has landed on UI "Welcome" page.</td>
  </tr>
  <tr>
    <td style="width:50%">2. Click on UI "Catalog". Select the product to be sale. Click on the "See product" icon.</td>
    <td style="width:50%">3. Show Product, pictures on the top, bottom: name, brand, color, price. "See more" link. "Sale" button</td>
  </tr>
  <tr>
    <td style="width:50%">4. Click on "Sale" button.</td>
    <td style="width:50%">5. Prompt UI "Garage Sale" with the product selected information.</td>
  </tr>
  <tr>
    <td style="width:50%">6. Select the Customer who's buying the product.<br>7. Enter the Sales price.<br>8. Click on "OK" button.</td>
    <td style="width:50%">9. Catch Exception(1). Update product status from "`Available`" to "`Sold`" while the System calculates the profit of the sale. Create new Sale, add an ID, date of Sale [dd.mm.yyyy], Sales price, Sales Profit, Customer ID, Product ID, date of Creation and date of Update.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 17</b></td>
  </tr>
  <tr>
    <td style="width:50%">7.1. Left one or more required fields on blank or invalid data</td>
    <td style="width:50%">8.1. Show error messages for each invalid field</td>
  </tr>

  <tr>
    <td colspan="2"><b>Exception 18</b></td>
  </tr>
  <tr>
    <td style="width:50%">8.1. Click in "Cancel" button</td>
    <td style="width:50%">9.1. Show message "No changes were made."</td>
  </tr>
<tr>
    <th colspan="2"><b>Use case 4: Customer management</b></th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 4.1. Create Customer</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">1. Click on "Create Customer" button on UI "Welcome" page</td>
    <td style="width:50%">2. Get request and Show UI "New Customer"</td>
  </tr>
  <tr>
    <td style="width:50%">3. Fill the fields `name` and `phone`.</td>
    <td style="width:50%">4. Validate on UI required fields</td>
  </tr>
  <tr>
    <td style="width:50%">5. Click on "Add customer" button on UI "New Customer" page</td>
    <td style="width:50%">6. Do (4.) and validate unique phone</td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">7. Catch Exception (1). Create a new Customer, add an ID, Status "Available" and the date of creation. Return msg "Customer [Customer.name] has been created.". Show "Customer" page.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 19</b></td>
  </tr>
  <tr>
    <td style="width:50%"></td>
    <td style="width:50%">6.1. Show error message "Phone [Customer.phone] is being used by Customer [Customer.name] It cannot belong to another person. Please try to give a new phone number."</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 4.2. Show Customer</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">1. Click on "Customers" button on UI "Welcome" page</td>
    <td style="width:50%">2. Find all Customers show UI "Customer list" as a table order by 'name' and 'phone'.</td>
  </tr>
  <tr>
    <td style="width:50%">3. Double click on a Customer row.</td>
    <td style="width:50%">9. Show UI "Customer profile" with Customer data `name` and `phone`.</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 4.3. Update Customer</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">1. Click on "Customers" button on UI "Welcome" page</td>
    <td style="width:50%">2. Find all Customers show UI "Customer list" as a table order by 'name' and 'phone'.</td>
  </tr>
  <tr>
    <td style="width:50%">3. Click on "Edit" button of a selected row.</td>
    <td style="width:50%">4. Fill the Customer's form with 'name' and 'phone'.</td>
  </tr>
  <tr>
    <td style="width:50%">5. Click on "Save" button.</td>
    <td style="width:50%">4. Update the Customer ID with new data on fields: 'name' and 'phone'.</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 20</b></td>
  </tr>
  <tr>
    <td style="width:50%">5.1. Click on "Cancel" on Confirm msg</td>
    <td style="width:50%">6.1. Show UI "Customers" and show msg "No changes were made."</td>
  </tr>
  <tr>
    <th colspan="2">-</th>
  </tr>
  <tr>
    <td colspan="2"><b>Name: </b>UC 4.4. Delete Customer</td>
  </tr>
  <tr>
    <td colspan="2"><b>Actor: </b>Registered User</td>
  </tr>
  <tr align="center">
    <td style="width:50%"><b>USER</b></td>
    <td style="width:50%"><b>SYSTEM</b></td>
  </tr>
  <tr>
    <td style="width:50%">1. Click on "Customers" button on UI "Welcome" page</td>
    <td style="width:50%">2. Find all Customers show UI "Customer list" as a table order by 'name' and 'phone'.</td>
  </tr>
  <tr>
    <td style="width:50%">3. Click on "Delete" button.</td>
    <td style="width:50%">4. Show a column next to ID, with checkboxes. Show msg "If box is checked, that customer is going to be deleted."</td>
  </tr>
  <tr>
    <td style="width:50%">6. Click on one or more customer checkbox(es)</td>
    <td style="width:50%">7. Show a confirm msg "Are you sure? This cannot be undone."</td>
  </tr>
  <tr>
    <td style="width:50%">8. Click on "OK" button on Confirm msg</td>
    <td style="width:50%">9. Update Customer data by ID, change Status from "Available" to "Deleted". When finish, show msg "`User.name` has deleted [quantity] customer(s) from Garage sale clothier." and show UI "Customers" page</td>
  </tr>
  <tr>
    <td colspan="2"><b>Exception 21</b></td>
  </tr>
  <tr>
    <td style="width:50%">6.1. Click on "Cancel" on Confirm msg</td>
    <td style="width:50%">7.1. Show UI "Customers" and hide the column next to ID, with checkboxes.</td>
  </tr>
</table>