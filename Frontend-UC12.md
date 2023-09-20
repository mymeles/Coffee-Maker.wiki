# Task Flows 
### Scenario 1
A Staff tries to complete an order with out selecting one. 
| User | 1. Gather all information for logging into a staff account and fulfilling a beverage.| 2. On the Homepage click on the login button  | 3. Input the staff account information and hit the login button. | 4. Click on the “Manage beverages” link page | 5. Don’t select any order | 6. Hit the “Complete Order” button. | 
|-|-|-|-|-|-|-|
| System | | | | In the Staff menu, there is a link called “Manage Beverages” which takes the staff to a page where they can view and complete the order.  | A list of customer orders consisting of customer name, beverage recipe name, and amount paid as a check box option | There is a button called “Complete Order” When clicked on An error message will be shown saying “No order Selected” No values should change when the error occurs.  | 
| Consideration | | | | This option should be located as the first option in the staff menu.  | A table showing all the information | The message should be clear to see in red color.  | 

### Scenario 2
A staff completes an order successfully. 
| User | 1. Gather all information for logging into a staff account and fulfilling a beverage.| 2. On the Homepage click on the login button  | 3. Input the staff account information and hit the login button. | 4. Click on the “Manage beverages” link page | 5. Don’t select any order | 6. Hit the “Complete Order” button. | 
|-|-|-|-|-|-|-|
| System | | | | In the Staff menu, there is a link called “Manage Beverages” which takes the staff to a page where they can view and complete the order. | A list of customer orders consisting of customer name, beverage recipe name, and amount paid as a check box option | A clickable button called “Complete Order ” will complete the selected order.  |
| Consideration| | | | This option should be located as the first option in the staff menu. | A table showing all the information  | There is a button called “Complete Order” When clicked on a message will be shown saying “Order Completed”  and the  Completed Order section reflects the change that was made. The message should be clear to see.  |

# WireFrame
![](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/blob/main/images/FufillOrder.png)

# Design Explanation
Scenario #2:<br>
This is the successful scenario of a staff member completing an order. They are displayed a list of active orders and a list of completed orders. When an order is completed by the staff, it is moved to the list of completed orders.
<br><br>
Scenario #1:<br>
These scenarios show the errors associated with the "Fufill Order" page for the staff user. An error alert is shown for each scenario. The alert with the message "No Orders Currently" is displayed for scenario #1 and the message "An order must be selected before completing an order" for scenario #3.
# Requirements Assumption
In designing wireframes for these scenarios, we made the usual assumptions a team makes, such as the user understanding English, has the use of a mouse and keyboard to click and type, and that they are a regular or a staff at the shop who wouldn't mind making an account instead of someone passing through who would rather just go through as a guest. <br>

Along with the usual assumption a team like ours would make when designing a frontend for something like this, we also made on large one that may have to change in the future, depending on how our whole group's vision of the project evolves over time. That assumption is that staff and customers need the same information to create an account. For how we have it now is fine for a small coffee shop, but a large one may want more cybersecurity for their accounts which would necessitate more information on the creation of an account. For what it's worth, our team stands behind our decision of having customers and staff the same information when creating a new account.
