# User's Guide

## This guide provides a basic guide on how to operate the coffee maker system

---
### Manager User

A default and singular manager user exists that is created on the initialization of the coffeemaker system. This manager class, for now, has the username "manager" and the password "manager". The manager has access to the exact same functionality as the staff except they can also delete and manage user accounts.

**Deleting Users**

1. Click "Manage Users" in the manager menu.
2. Locate the user you wish to delete in the displayed list.
3. Press "Delete" next to the username of the user you want to delete.

### Users

**User Creation**

A user can only be created by a staff account that has been authenticated. If this is the first user account being created on the system, please contact the system Admin(see: Admin Creation).

Steps:
1. The staff member selects the “Create User” option from the staff menu.
2. The system displays the user creation form.
3. The staff member fills out the required information(ID, Username, Password, Role) and submits the form.

Once the user has been created, they can log in and access the appropriate menus. If there are any problems, feel free to contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.

**Admin Creation**

All staff accounts essentially act as Admin accounts with the ability to create new accounts and recipes, edit recipes, and change the status of orders. An initial Admin account will be set up during the installation of the software.

We recommend the establishment owner having the initial Admin account or having a corporate headquarters hold all the Admin accounts. If there is an error with the system and an Admin cannot be found, you may contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.

**Update Password**

There is currently no system in place to let users, either staff or customers, update their own passwords. If you need to update a password, please contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.

### Anonymous Users

Anonymous users can also be logged in. This is just a "Continue as Guest" button on the index page, which will generate a random username for the user that creates a guest user in the system. All other functionality is the same as the customer role.


### Recipes

**Recipe Creation**

Recipes can only be created by Staff members who have been authenticated.

Steps:
1. A staff selects the option to add a recipe.
2. The staff enters the name and price of the recipe, and the units of each ingredient that make up the recipe.
3. The staff returns to the main menu.

It should be noted that if there are too many recipes in the system already, any integer value is negative in the recipe, the recipe has no ingredients, or there is already a recipe in the system with the same name, an error message will be printed and the user will be given a blank form to either return to the home page or to fill out with valid values.

After the form is filled out correctly and submitted, the staff will be able to edit the recipe from the appropriate menu. Along with this, customers will be able to order the recipe and they will show up in the order menu for staff to create. If there are any problems, contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.

**Editing Recipes**

Only authenticated staff members can edit a recipe.

Steps:
1. The staff member selects the "Edit Recipe" option from the staff menu.
2. The system displays a list of recipes available for editing.
3. The staff member selects a recipe to edit.
4. The staff member updates the recipe details and saves the changes.

If a value is changed to a negative integer, such as the price or the number of a certain ingredient needed, then an error message will be displayed and the recipe will remain unchanged.

After the recipe is edited, customers can order it where it will show up in the order menu for staff to create. If any issues arise, it is recommended that you contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.

**Deleting Recipes**

Only an authenticated staff member can delete a recipe from the system.

Steps:
1. The user will be shown a list of all recipes in the system.
2. The user may select one or more recipes that they want to delete.
3. The user selects the option to delete the recipes.
4. The selected recipes are deleted and a success message is displayed.
5. The user returns to the main menu.

It should be noted that if two staff members attempt to delete the same recipe at the same time an error message will appear. Also, if there are no recipes in the system, the screen will have a blank list. If any issues other than these arise, please contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.

### Orders

**Order Recipe**

If a customer wishes to order a beverage, they will follow the following steps:
1. Log in to the CoffeeMaker system as a customer.
2. Choose ‘Order Beverage’ from the menu.
3. Select a beverage from the list shown and input the appropriate amount of payment.
4. Wait for the beverage to be made.

If there are no beverages available then the list will be empty. Please notify a staff member and follow their instructions. If you input an amount of payment less than required for the beverage you selected, an error message will appear and you will be allowed to re-input your payment amount. If there are any other issues that occur, please notify a staff member.

**Update Order Status**

Only an authenticated staff member can change the status of an order currently in the system.

Steps:
1. Staff Member selects "View Open Orders".
2. The system displays a list of open orders.
3. Staff member selects an order and selects "Fulfill Order".
4. The system displays a success message and the customer is notified.

If there are no orders currently in the system, an error message will be displayed and the staff will be directed back to the main page. If any other issues occur, contact us at 1-800-TEAM1 where an associate will assist you in fixing the issue.
