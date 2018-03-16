**USE CASE DIAGRAM**
***
![GarageSaleClothier Use case diagram](https://raw.githubusercontent.com/limontoya/GarageSaleClothier/master/docs/wiki/GSC_UseCaseDiagram.png)

**USE CASE DESCRIPTIONS**
***

<table style="width:100%;border:1px solid lightgrey;" border="1">
  <tr>
    <th colspan="2"><b>Use case 1: User management</b></th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">1.1. Create User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Unregistered user</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Allow an user to sign up</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">The unregistered User can sign up on the platform so that she/he can create her/his own catalog of products. The system must validate the user's email is unique. An email is sent to the user to confirm she/he has signed up successfully including a key to sign in for the first time.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R6;<b> Use Cases: </b>UC1, UC1.1.1.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">1.2. Show User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Show the User's profile.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">After signing in, the Registered User is allowed to review her/his profile and verify her/his data is correct.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R6;<b> Use Cases: </b>UC1</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">1.3. Delete User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Delete account</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User is allowed to delete her/his own account. Once the account is deleted, the System sends an email to remind the deletion.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R6;<b> Use Cases: </b>UC1, UC1.3.1.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">1.4. Update User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Update User info</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User is allowed to update her/his Name, Phone and Password.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R6;<b> Use Cases: </b>UC1</td>
  </tr>
  <tr>
    <th colspan="2"><b>Use case 2: Product management</b></th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">2.1. Add Product</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered user</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Add a product to be sold.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User is allowed to add a product available to be sold. A brand, color, type, size, status, tag and pictures are needed.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R9, R10, R11, R12, R13, R14, R15, R16, R17, R18;<br><b>Use Cases: </b>UC2, UC2.1., UC2.2., UC2.3., UC2.4., UC2.1.1., UC2.1.2., UC2.1.3., UC2.1.4., UC2.1.5., UC2.1.6., UC2.1.7.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">2.2. Show Product</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered user</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Show the list of products as a catalog.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">The catalog of products is shown to the Customer and it should be available to find easily a product by name or reference.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R1, R3, R4, R9;<b> Use Cases: </b>UC2., UC2.1.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">2.3. Delete product</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered user</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Delete a product</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">Allow the Registered User to delete a product from her/his own catalog.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R9;<b> Use Cases: </b>UC2.</td>
  </tr>
<tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">2.4. Update product</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Update Product data</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User is allowed to update name, price, supplier, gender, type, brand, model, size, color, Pictures, Tag info, status, price from Web and url from Web for each product.
    </td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R9;<b> Use Cases: </b>UC2.</td>
  </tr>
  <tr>
    <th colspan="2"><b>Use case 3: Sale Products</b></th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">3.1. Calculate profit</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Sale a product and calculate profit</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">When the Registered User as a Salesperson, sells a product to a Customer, She/He has to Show the product and Update its nameStatus from "`Available`" to "`Sold`" while the System calculates the profit of the sale.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R2, R3, R4, R5, R7, R8, R9, R16, R19;<br><b> Use Cases: </b>UC3., UC2.2., UC2.4., UC3.3., UC4.2.</td>
  </tr>
  <tr>
    <th colspan="2"><b>Use case 4: Customer Management</b></th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">4.1. Add Customer</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Create a new Customer</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User is allowed to create a new Customer to sell her/his the products.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R5, R7;<b> Use Cases: </b>UC4.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">4.2. Show Customer</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Show Customer list</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User should find customers when selling products. Also the list must be available in order to find the best shopper as a Customer report.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R5, R7, R8;<b> Use Cases: </b>UC4., UC3.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">4.3. Update Customer</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Update customer data</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User can update name and phone number of an specific customer.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R7;<b> Use Cases: </b>UC4.</td>
  </tr>
  <tr>
    <th colspan="2">&nbsp;</th>
  </tr>
  <tr>
    <td style="width:20%"><b>Name:</b></td>
    <td style="width:80%">4.4. Delete Customer</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Actor:</b></td>
    <td style="width:80%">Registered User</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Mission:</b></td>
    <td style="width:80%">Delete a customer</td>
  </tr>
  <tr>
    <td style="width:20%"><b>Description:</b></td>
    <td style="width:80%">A Registered User is allowed to delete a Customer, the System will show it like a deletion, but It won't delete the record, It will just update the Customer's status to "`Deleted`" so the Customer report won't be affected.</td>
  </tr>
  <tr>
    <td style="width:20%"><b>References:</b></td>
    <td style="width:80%"><b>Requirements: </b>R5, R7;<b> Use Cases: </b>UC4., UC4.3.</td>
  </tr>
</table>