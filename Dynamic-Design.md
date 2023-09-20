# **Login Sequence Diagram**

![Image of user login dynamic design](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/blob/backend-team/jmdoming/SequenceDiagram/images/userloginflow.png)

### **Sequence Diagram Scenario for logging in a user to the Coffeemaker System**<br>
***

The Coffeemaker system has already preformed its initial setup and created a default admin user
If the user attempting to login is not an existing user in the system, an error is thrown
If the user attempting to login exists, but the password is incorrect an error is thrown, otherwise they are logged in successfully

### **Sequence Diagram Condition**<br>
***

This sequence Diagram is a call to PUT/Users/{user} and the flow of control would transfer to the APIUserController.login(User) method and the attached JSON would become the login parameter to the method call. Then the flow of control for successfully logging in would be:

In the sequence we check if a user with a matching username exists in the system, the way this is done is:
* Check the username parameter with User.getUsername()
  * Go to UserService.FindByName() to check if the user already exists in the user database
  * Go to UserRepository.findOne() to interact with the database
* Check if the user does not exist:
  * If the user does not exist, a response is given: unable to login
  * If the user exists, then the user returned from the database’s password is compared to the password the login function passed in
    * If the passwords don’t match the user is given an error: Invalid password
    * If the passwords match, the user is logged in successfully

This proposed Sequence Diagram is likely to result in a successful implementation do to its clear flow of control for logging in a user and through process checking for every parameter.

User not found HTTP code: 404<br>
Incorrect password HTTP code: 401<br>
Successful login HTTP code: 200<be>

<br/>
<br/>
<br/>

# **Create a User Account Sequence Diagram**
![Image of user creation dynamic design](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/blob/5f1ba2546c6e73b9a082c8f25d9778407ad0a980/images/createUser_Sequence.png)

### **Sequence Diagram Scenario for creating a user to the Coffeemaker System**<br>
***

The CoffeeMaker system has created a new user of the role either staff or customer. If the user attempts to create a user that already exists in the system, an error is thrown. If the user attempts to create a new user that doesnt exist in the system, the user is successfully created.

### **Sequence Diagram Condition**<br>
***

This sequence diagram uses an API endpoint and the flow of control transfers to the APIUserController.createUser(User) method. The attached JSON becomes the user information parameter to the method call. This JSON would have the new user’s username, password and role. Then the flow of control for successfully creating a user would be:

In the sequence we check if a user being created already exists in the system with this following flow:

* Check the username parameter with the User.getUsername() method:
  * Go to the UserService.FindByName() to check if the user already exists in the user database
    * If the user does not exist, the new user is created successfully
    * If the user exists, a response is given: unable to create user
  * Go to the UserRepository.findOne() to interact with the database

This proposed Sequence Diagram is likely to result in a successful implementation do to its clear flow of control for creating a user and through process checking for every parameter.  

User already created error HTTP code: 409
Successful User Creation HTTP code: 200

 