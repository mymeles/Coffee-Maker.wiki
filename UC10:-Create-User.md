# UC10: Create User
## 10.1 Preconditions
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has the appropriate permissions to create users.

## 10.2 Main Flow
1. The staff member selects the "Create User" option from the staff menu.
2. The system displays the user creation form.
3. The staff member fills out the required information and submits the form.

## 10.3 Sub-Flows
None.

## 10.4 Alternative Flows
None.

## 10.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Create User | Create User
2 | User Created Successfully | Create
3 | Failed to Create User | Failed Create

## 10.6 Data Format

Field | Format
------|-------
User Name | Between 6 and 20 alpha characters and symbols - or _
Password | Between 6 and 20 Characters
Password Confirmation | Between 6 and 20 Characters
Role | Staff or Customer

## 10.7 Acceptance Criteria
- The staff member can create a new user with the required information.
- The system displays appropriate error messages for invalid actions.
- The new user is added to the list of users.
