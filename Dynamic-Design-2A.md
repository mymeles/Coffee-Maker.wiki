# **Customer Order Pickup**

![Image](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/blob/b2c257c645165ba9d8c463847055c982ed1a0dc0/images/Customer%20Order%20Pickup.png)

### **Sequence Diagram Condition**<br>
***
The Coffeemaker system has already performed its initial setup and created a default admin user and customer user. The order must exist for the customer and the customer must place an order before. 


### **Sequence Diagram Scenario for Customer Pickup**<br>
***
This sequence diagram is a call to GET/Users/{user}/{id} and the flow of control would transfer to the APIOrderController.getOrder(id) method and the attached JSON would become the id parameter to the getOrder method call. The flow of control for successfully retrieving order status would be: <br>

This sequence diagram is a call to GET/Users/{user}/{id} and the flow of control would transfer to the APIOrderController.getOrder(id) method and the attached JSON would become the id parameter to the getOrder method call. The flow of control for successfully retrieving order status would be:<br>

In the sequence we check if an order with a matching order id exists in the system, the way this is done is:<br>
* Use OrderService.getOrder(id) to check the database of orders<br>
  * Use OrderRepository.FindOne() to get return the database value with that id<br>
If the returned domain object is null then an error saying no order with matching id was found will be thrown<br>

If the returned domain object is not null then we can check the status of the order, the way this is done is:<br>
* Use Order.getStatus() to get the string status of the order<br>
  * If the string is complete, display the message that the order is ready for pickup<br>
  * Otherwise display the return the current status of the order<br>

This proposed sequence diagram is likely to result in a successful implementation due to its clear flow of control for a user checking their order status, and through process checking for every parameter<br>

User order not found HTTP code: 400<br>
User order incomplete: 200<br>
User order complete: 200<br>

<br/>
<br/>

# **View and Fulfill Orders**
![coffeeMaker_sequence](https://media.github.ncsu.edu/user/22208/files/f8496682-ec47-42d8-b434-49acdceb68b7)

### **Sequence Diagram Condition**<br>
***
The Coffeemaker system has already performed its initial setup and created a default admin user and customer user. The staff member must be authenticated and logged into the Coffeemaker Website.

### **Sequence Diagram Scenario for Fullfilling an Order**<br>
***
This sequence diagram represents a call to the GET/Order/{order}/{id} to demonstrate the UC 12 View and Fulfill Beverages. The flow of control transfers to the API OrderController.completeOrder(id) method and the attached JSOn would become the id parameter to the completeOrder method call. The flow of control for successfully retrieving order status would be: 

In the sequence, we use the API call completeOrder(id) and use the method OrderService.findById to find the order in from the list of open orders. Then using the findOne() method we will locate the order from the database and return an Order object back to the API controller. Once this order object is retrieved, the setStatus method will be modified as intended (for example set order to complete) and the method returns void.

In the sequence we check if an order with the ID does not exist in the system, the way this is done is:

* Use OrderService.getOrder(id) to check the database of orders
 * If the returned domain object is null then an error saying no order with a matching id was found will be thrown

If the returned domain object is not null then we can change the status of the order, the way this is done is:

* Use Order.Service.findById() to find the order 
 * The staff then changes the order status to complete after clicking the Fulfill Order. The system will return a success message and the customer is notified.

This proposed sequence diagram is likely to result in a successful implementation due to its clear flow of control for a user checking their order status, and through process checking for every parameter

User order not found HTTP code: 400
User order updated: 200



 