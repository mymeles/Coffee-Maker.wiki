### CustomerOrder POJO Desgin update
 
For the Order functionality, we defined a  CustomerOrder class that represents a customer's order for a recipe. The class has four instance variables: id, recipe, orderStatus, and orderOwner.
The recipe variable represents the name of the recipe that was ordered, while the orderStatus variable represents the status of the order (e.g., Order_Placed, Order_Made, Order_Complete). The orderOwner variable represents the owner of the order.
The CustomerOrder class has two constructors, one with no parameters and one with three parameters (recipe, orderStatus, and orderOwner). The class also provides setter and getter methods for each instance variable. The CustomerOrder class also provides hashCode() and equals() methods, which override the default implementations provided by the Object class. These methods are used to compare CustomerOrder objects for equality and to ensure that objects are stored correctly in collections.
Overall, this code defines a JPA entity class that represents a customer's order for a recipe, and provides methods for setting and retrieving the properties of the order. The use of JPA annotations allows this class to be easily stored in a database and manipulated using CRUD operations. The hashCode() and equals() methods ensure that objects can be compared for equality and stored correctly in collections.

### **REST API Controller for Order functionality**
For the APIOrderController Spring REST controller handles CRUD operations for orders. It is annotated with @RestController and contains several methods annotated with @GetMapping, @PostMapping, and @PutMapping. The methods include GET requests to retrieve orders by their status, GET request to retrieve a specific order by its id, PUT requests to update the status of an order to fulfilled or completed, and a POST request to place a new order.
The controller returns ResponseEntity objects, which are automatically converted to JSON by Spring. The controller also contains a helper method to complete an order by checking the inventory and using ingredients to make a recipe. Overall, this controller handles order management in a coffee shop system.

**getOrders():** returns a list of all customer orders in the system<br><br>
**getPlacedOrders():** returns a list of all customer orders in the system that have the status of "Order_Placed"<br><br>
**getFulfilledOrders():** returns a list of all customer orders in the system that have the status of "Order_Fulfilled"<br><br>
**getCompleteOrders():** returns a list of all customer orders in the system that have the status of "Order_Completed"<br><br>
**fulfillOrder():** updates the status of a customer order with the given id to "Order_Fulfilled" and checks if there are enough ingredients in the inventory to make the recipe associated with the order<br><br>
**getOrder():** returns the customer order with the given id<br><br>
**placeOrder():** creates a new customer order with the given recipe name, order status "Order_Placed", and order owner, provided that the given user and recipe exist and the payment amount is sufficient<br><br>
**fulfillOrderHelper():** a helper method that updates the inventory by reducing the quantities of ingredients needed to make the recipe associated with the given order, returns true if there are enough ingredients to make the recipe, and false otherwise<br><br>
**pickUpOrder():** updates the status of a customer order with the given id to "Order_Completed" if it has the status of "Order_Fulfilled", and returns an error message otherwise<br><br>





