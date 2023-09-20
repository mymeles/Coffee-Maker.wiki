# UML Class Diagram
![UML Iteration 2A](https://media.github.ncsu.edu/user/22239/files/c7853e2f-7c7f-410e-b175-78d4b71b5a66)


## Design Explanation

The updated design for the CoffeeMaker project now includes functionality for managing orders within the application. Several new classes have been added to the UML class diagram to support this feature, specifically focusing on order management and maintaining a list of all orders in the system.

In the edu.ncsu.csc.CoffeeMaker.models package, two new classes have been introduced: Order and Orders. The Order class is responsible for representing individual orders placed by users. Each order has an id field for database identification, an ownerName field to associate the order with a specific user, a recipeOrdered field to store the chosen recipe, an amountPaid field to indicate the cost of the order, and a status field to track the progress of the order. The Order class provides various getter and setter methods for accessing and modifying these fields, as well as toString, hashCode, and equals methods for object representation and comparison.

The Orders class represents a collection of orders in the system and is implemented as a singleton to ensure there is only one instance of this class in the application. This class contains an id field for database identification and a list of Order objects to store all the orders in the system. It provides methods for accessing and modifying the list of orders, including adding single orders or multiple orders at once, retrieving orders by user, and standard getter and setter methods for its fields. Additionally, it includes toString, hashCode, and equals methods similar to the Order class.

To manage the data and interactions with these new classes, two new repositories have been created in the edu.ncsu.csc.CoffeeMaker.repositories package: OrderRepository and OrdersRepository. Both interfaces extend JpaRepository, providing standard CRUD operations for their respective classes.

In the edu.ncsu.csc.CoffeeMaker.controllers package, two new classes have been added to handle API requests related to orders: APIOrdersController and APIOrderController. The APIOrdersController class is responsible for managing the list of all orders in the system, offering methods for retrieving and updating the Orders object, as well as fetching orders by username. The APIOrderController class, on the other hand, deals with individual orders, providing methods for adding, updating, deleting, and completing orders, as well as fetching a single order by its ID or retrieving a list of all orders.
