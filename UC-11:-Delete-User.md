# UC11: Delete User
## 11.1 Preconditions
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has the appropriate permissions to delete users.

## 11.2 Main Flow
1. The staff member selects the "Delete User" option from the staff menu.
2. The system displays the users in the system.
3. The staff member selects a user to delete.

## 11.3 Sub-Flows
None.

## 11.4 Alternative Flows
[Cannot Delete Admin] If the user tries to delete an admin account or its own account, the user is prompted with an error message and remains on the page. 

## 11.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | View Users | View
2 | Delete | User Deleted
3 | Failed to Delete User | Failed Delete

## 11.6 Data Format

None. User is being deleted.

## 11.7 Acceptance Criteria
- The staff member can delete a user.
- The system displays appropriate error messages for invalid actions (like trying to delete an admin).
- The user is removed from the list of users.
