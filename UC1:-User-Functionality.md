# UC1: User Functionality

## 1.1 Preconditions

CoffeeMaker is running and the User is on the home page.

## 1.2 Main Flow

The User selects the 'Create an Account' button on the home page. The User is then brought to a page and chooses either 'Create Staff Account'[S1][E1][E2] or 'Create Customer Account'[C1][E1][E2]. A success message is displayed and the action is logged.
## 1.3 Sub-Flows

[S1]: The User inputs all of the required information and clicks 'Create User'. A new Staff account is created.

[C1]: The User inputs all of the required information and clicks 'Create User'. A new Customer account is created.

## 1.4 Alternative Flows

- [E1] The system prompts the manager to correct the format of a required data field because the input of that data field does not match that specified in Section 1.6.
- [E2] The password and repeated password must match or an error is displayed.

## 1.5 Logging
Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Create New User | Create
2 | View Users | View
3 | Delete User | Delete
4 | Edit User | Edit


## 1.6 Data Format

Field | Format
------|-------
User Name | Between 6 and 20 alpha characters and symbols - or _
Password | Between 6 and 20 Characters
Password Confirmation | Between 6 and 20 Characters, matches initial password input

## 1.7 Acceptance Criteria

**Criterion 1::User creation with valid input**
  * The manager enters a valid username, password, and password confirmation that matches the specified format.
  * The manager selects a role (Staff or Customer) for the new user.
  * The system successfully creates the user, displaying a success message.

**Criterion 2::User creation with invalid input**
  * The manager enters a username, password, or password confirmation that does not match the specified format.
  * The system displays an error message [E1] and prompts the manager to correct the input.

**Criterion 3::User creation with mismatched password and password confirmation**
  * The manager enters a valid username but provides mismatched password and password confirmation.
  * The system displays an error message [E2] and prompts the manager to correct the input.

**Criterion 4::User deletion**
  * The manager selects a user from the list of possible users and confirms the deletion.
  * The system successfully deletes the user, displaying a success message.
