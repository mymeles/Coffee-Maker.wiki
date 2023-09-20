# Task Flows 
### Scenario 1
The customer places an order Successfully 
| User | 1. Gather all information for logging into a customer account and ordering a beverage.  | 2. On the Homepage click on the login button  | 3. Input the customer account information and hit the login button. | 4. Click on the “Place an Order” link  | 5. select any recipe on display and also put the price you want to pay.  | 6. Hit the “Place Order” button.  |
| - | - | - | - | - | - | - | 
| System | | | | In the customer menu, there is a link called “Place an Order” which takes the customer to a page where palace an order. | There is a selectable option for the recipes displayed. And a filed for into the amount paid for the beverage.| A clickable button called “Place Order ” to place an order.  |
| Consideration | | | | This option should be located as the first option in the staff menu. | A list of recipes is listed with their cost beside them. | There is a button called “Place order” When clicked on a message will be shown saying “Order Placed”. The message should be clear to see.  |

### Scenario 2
The customer places an order with an insufficient amount of money. 
| User | 1. Gather all information for logging into a customer account and ordering a beverage. | 2. On the Homepage click on the login button | 3. Input the customer account information and hit the login button.  | 4. Click on the “Place an Order” link  | 5. select any recipe on display  and also put not sufficient price. | 6. Hit the “Place Order” button.|
| - | - | - | - | - | - | - | 
| System | | | | In the customer  menu, there is a link called “Place an Order” which takes the customer to a page where palace an order.  | There is a selectable option for the recipes displayed. And a filed for into the amount paid for the beverage.| A clickable button called “Place Order ”. This will produce an error message tell the customer that they need to input enough money before proceeding with placing an order |
| Consideration | | | | This option should be located as the first option in the customer menu. | A list of recipes is listed with their cost beside them. | There is a button called “Place order” When clicked on a message will be shown saying “Insufficient funds”. The message should be clear to see. |

### Scenario 3
Customer picks up their order successfully 
| User | 1. Gather all information for logging into a customer account and ordering a beverage. | 2. On the Homepage click on the login button | 3. Input the customer account information and hit the login button.  | 4. Click on the “Pickup Order” link  | 5. select the orders that are ready to be picked up. | 6. Hit the “Pickup Order” button.  |
| - | - | - | - | - | - | - | 
| System | | | | In the customer menu, there is a link called “Pickup Order” which takes the customer to a page where they can pick up their order. | There is a selectable option for the orders that are ready to be picked up.  | A clickable button called “pickup Order ”. Once clicked the page will assert the changes and the order will disappear.  |
| Consideration | | | | This option should be located as the second option in the customer menu. | A list of ready orders to be picked is displayed. | There is a button called “Place order” When clicked on a message will be shown saying “Order Pickedup”. The message should be clear to see.  |
### Scenario 4
The customer tries to pickup an order that has not yet been completed
| User | 1. Gather all information for logging into a customer account and ordering a beverage. | 2. On the Homepage click on the login button  | 3. Input the customer account information and hit the login button. | 4. Click on the “Pickup Order” link  | 5. There are no orders to be picked up. | 6. Hit the “Pickup Order” button. |
| - | - | - | - | - | - | - | 
| System  | | | | In the customer menu, there is a link called “Pickup Order” which takes the customer to a page where they can pick up their order.  | There is a message to tell the customer that there are no orders to be picked up. | A clickable button called “pickup Order ”. Once clicked the page will assert no changes and an error message is displayed.  |
| Consideration | | | | This option should be located as the second option in the customer menu.  | A list of ready orders to be picked is displayed. | There is a button called “Place order” When clicked on a message will be shown saying “There are no orders to be pickedup”. The message should be clear to see. |

# WireFrame
![](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/blob/main/images/CustomerOrder_PickUp.png)
# Design Explanation
Scenario #1 & #3:<br>
We split the functionality of placing your order and picking it up into two different pages. The user is shown the available recipes to choose from and the price associated with that recipe. They enter their payment and can order a combination of beverages. The user then remains on the order page and can place new orders. They must return to the Customer menu to access their orders. They can pick up their order from the Pick-Up order page.
<br><br>
Scenario #2 and #4:<br>
These scenarios show the potential errors associated with the customer's functionality. The #2 scenario is when the customer doesn't enter enough funds, so they are shown an alert message and brought back to a cleared "Order Beverage" page. The #4 scenario is when the customer tries to pick up an order before placing an order. This will bring them to the "Pick-up Order" page and display an alert message "No order is ready to pick up".


# Requirements Assumption
In designing wireframes for these scenarios, we made the usual assumptions a team makes, such as a user understanding English, has the use of a mouse and keyboard to click and type, and they are a regular or staff at the shop who wouldn't mind making an account instead of someone passing through who would rather just go through as a guest. <br>

Along with the usual assumption a team like ours would make when designing a frontend for something like this, we also made on large one that may have to change in the future, depending on how our whole group's vision of the project evolves over time. That assumption is that staff and customers need the same information to create an account. For how we have it now is fine for a small coffee shop, but a large one may want more cybersecurity for their accounts which would necessitate more information on the creation of an account. For what it's worth, our team stands behind our decision of having customers and staff the same information when creating a new account.
