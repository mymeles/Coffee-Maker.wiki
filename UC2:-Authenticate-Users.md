# UC2: Authenticate Users

## 2.1 Preconditions

A user has been created in CoffeeMaker [[UC1]](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/wiki/UC1:-User-Functionality)

## 2.2 Main Flow

A user enters their user name and password to gain role-based entry into the CoffeeMaker system[E1]. A session that has been inactive for more than five minutes is terminated [S1]. Upon successful authentication, the user will be directed to a personalized home page based on their role. An authenticate session ends with the user logs out or closes the CoffeeMaker application.

## 2.3 Sub-Flows

[S1]: Electronic sessions must terminate after five minutes of inactivity.

## 2.4 Alternative Flows

- [E1] The user may try to login three times. After three failed attempts with a given user id, that username shall be locked out for 60 minutes.

## 2.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | User Login Attempt | Login
2 | User Logout | Logout
3 | Failed Login Attempt | Failed Login
4 | User Locked Out | Lockout

## 2.6 Data Format

Field | Format
------|-------
User Name | A valid user name for the user
Password | A valid password for the user

## 2.7 Acceptance Scenarios

**Scenario 1 :: Staff User logs in successfully**

The User with role staff attempts to authenticate into the coffeemaker system, and logs in successfully. Then appropriate functionalities for the staff role are displayed. 
 
**Scenario 2 :: customer User logs in successfully**

The User with role customer attempts to authenticate into the coffeemaker system, and logs in successfully. Then appropriate functionalities for the customer role are displayed. 

**Scenario 3 :: User locked out after 3 attempts**

The user attempts to authenticate into the coffeemaker system,  but uses an incorrect password. A message informs them of their mistake. They try again 2 more times, after which a message informs them they are locked out of the system. An hour later, they attempt to login with the correct credentials and successfully log in.
