There are many different ways in which you might want to incorporate user authentication into Concerto-related projects. In some cases this might involve communicating with an external system, but in the guide below we will just show you the built-in feature where you can either directly enter user accounts or use a data table to determine who can access your test.

h2. Aim

We want to limit access to our test to only users that have a login of some kind. This guide shows you how to add a login page to your test with only 2 use accounts.

h2. Walkthrough

1. Add *form* node
Right click anywhere in the flowchart area and select the *form* node from the dropdown. The menu for this node will automatically appear.
!!

2. Add login and password fields to node
The default template used by this node is the in-built form template. You can also choose a different template using the dropdown if you want the login page to look different. 

3. Click the edit icon to edit the form fields.
!!

4. Click the Add new element button twice to add two rows to this table. We want to add two fields to the form in this case, which will be login and password. Enter the example data as shown below. For the password field, select 'Password' as the Type so that the user input is hidden on the front-end.
!!

5. Add validation
You can also validate each field if the user input needs to be in a particular format. To do this click on the edit icon in the Validation column for a given field, for example the password field. This will bring up a dialogue.
!!
Click Add new element to add a new row and select 'Required' from the dropdown in the Type column. You can also enter a validation message here, which will be shown if the user's input for that field fails the validation test.
!!
Click Save on the Validation dialogue, Fields dialogue and the Form dialogue to get back to the flowchart.



h2. Use the form for authentication
6. Add *authorizeUser* node
Right click anywhere in the flowchart area and select the *authorizeUser* node from the dropdown. The menu for this node will automatically appear.
!!
7. Choose authorisation type
You can either directly input the data to be used for authentication logic, or select an existing Concerto data table containing the same. First of all let's try the Direct method.
!!
8. Choose encryption type
It is best practice in information security to store passwords and other sensitive data in encrypted format. You can choose from a selection of standard hashing (one-way encryption) algorithms from the drop-down. If you choose plain then the passwords will be saved in plain text, which means they can be read by anyone with access to the database.
**Przemek add some info here please**
!!
9. Edit the User list
Click on the edit icon under User list. A menu will appear where you can enter data to be used for authentication. This is where you create users and passwords. 
!!
10. Click on Add new element.
This will add a row to the table. Click it again to add a second row for this example. If you have already prepared a table with this structure (e.g. in excel) then you can click on the Upload CSV button to fill this window with uploaded data.
!!
11. Input user list data
Every row must have a unique value in the Id column. Enter some data for login (username) and password for the two users as in the example below. These are the values that will need to be entered in order to pass the authentication step of this node. The 'Enabled' column is a boolean value which determines whether this account should be active or not. If it is unchecked then it will not be possible to pass the authentication with that user. In our example both are checked because we want both user1 and user2 to be able to access the test. 
!!

Click 'Save' on the user list dialogue and again on the authorizeUser dialogue when you're done.

12. Connect authentication in flow
Now you need to connect the authorizeUser node we just made to your flowchart so that it is executed at the relevant point. Our node has two execution **out** ports - wherever you connect the 'authorized' port is where the execution path will go if the authentication is successful. Wherever you connect the 'unauthorized' port is where the execution path will go if the authentication is unsuccessful. Connect the ports to the relevant positions by dragging the yellow box next to each port to the relevant 'in' port of another node. The example below shows an application where users have to log in before they can begin a linear test, otherwise they are shown an error page and taken to the end of the test.
!!

But you could also use this authorizeUser node at any point in the flowchart, for example if you require users to authenticate after they have completed a test but before they can see their results, or if your test is split into a 'free' part and a 'members only' part.


h2. Improved authentication error handling
You could connect the 'unauthorised' execution out port of the authorizeUser node to a more specialised error handling set of nodes, for example which show informational Pages to the user or directs them to somewhere they can register for an account.

