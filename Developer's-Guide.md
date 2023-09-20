# **Developer Guide**
## The following is a developer guide listing the main packages, their classes, and their primary functions. Additionally the webpages used will be included
***
## **Coffeemaker Application**<br>
* The main method to run when launching the program<br>
***
## **CoffeeMaker Controllers**<br>
### The following is a list of API controllers and a brief description of their api calls<br>
**API Coffee Controller**<br>
* This controller is responsible for making coffee when called by the program<br>
* POST call to make a coffee whose recipe matches the name of a recipe stored in the database<br><br>

**API Controller**<br>
* This controller serves as the base class for all API controllers manipulating domain objects<br>
* This class contains the logic for converting strings into JSON files<br>
* This class class contains the logic to return response strings for API messages<br><br>

**API Ingredient Controller**<br>
* This controller is responsible for managing the endpoints related to ingredient objects<br>
* Ingredient objects are stored in the database, are used as components in recipes, and used to simulate a physical inventory<br>
* POST call to allow storing ingredient objects into the database<br>
* GET call to allow access to a list of all ingredient objects in the system<br>
* GET call to allow access to specific ingredient objects by id<br>
* DELETE call to allow removing ingredients by id<br>
* PUT call to update ingredient units by id<br><br>

**API Inventory Controller**<br>
* This controller is responsible for managing the endpoints related to the inventory<br>
* GET to provide access to coffeemaker's singleton inventory<br>
* PUT to provide update access to coffeemaker's singleton inventory<br><br>

**API Recipe Controller**<br>
* This controller is responsible for managing the endpoints related to CRUD operations for recipes<br>
* GET to provide access to all recipes stored in database<br>
* GET to provide access to specific recipes stored in database by name<br>
* POST to provide access to the recipe model, and converts a JSON object into a recipe object<br>
* PUT to provide access to the recipe model<br>
* DELETE to allow deleting recipes from the inventory<br><br>

**API User Controller**<br>
* This controller is responsible for the endpoints that handle operations related to users<br>
* GET to return all users in database<br>
* GET to return specific users in database by username<br>
* PATCH to update a user's password<br>
* GET to allow user login<br>
* POST to provide access to user model and convert JSONs to user objects<br>
* DELETE to delete users by username<br><br>

**Mapping Controller**<br>
* This controller class is responsible for URL mappings of coffeemaker, pages are available via GET mappings. Specifics of each page will be discussed in the 'Webpages' section<br>
***
## **CoffeeMaker Models**
### The following is a list of the main models used by coffeemaker, a description of their variables, and main methods<br>
**DomainObject**<br>
* This is the root class for our persistent entities, it defines no fields or methods btu is used to provide a common super class the service methods can use<br><br>

**Cutomer Order**<br>
* This contains the customer's orders which consist of a recipe and their order status<br>
* Variables:<br>
  * ID: The Recipe ID<br>
  * RECIPE: The name of the recipe referenced by the ID<br>
  * STATUS: An enum storing the status of the order<br>
* A constructor for this object takes a recipe, and and an order status<br><br>

**Ingredient**<br>
* This contains an ingredient with fields for a name and amount
* Variables:<br>
  * ID: The ingredient ID<br>
  * INGREDIENT NAME: the name of ingredient in storage<br>
  * AMOUNT: the number of units of ingredient in storage<br>
* A constructor for this object takes an ingredient name and initial amount<br><br>

**Inventory**<br>
* This contains an inventory, tied to the database using hibernate libraries<br>
* Variables:<br>
  * ID: id for inventory entry<br>
* Inventories are kept for ingredients in storage, stored in an arraylist<br>
* This class has a method to add ingredients to storage<br>
* This class has a method to get ingredients from inventory<br>
* This class has a method to verify if there are enough ingredients in storage for a recipe<br>
* This class has a method to consume ingredients for a recipe<br>
* This class can find ingredients in storage by name<br><br>

**Recipe**<br>
* This class manages recipe objects and is tied to the database using hibernate libraries<br>
* Variables:<br>
  * ID: id for inventory entry<br>
  * NAME: recipe name<br>
  * PRICE: the price of a recipe<br>
  * INGREDIENTS: The ingredients for a recipe<br>
* A constructor for a recipe takes no parameters. It begins with an arraylist for ingredients, no name, and no price
* Recipes are valid if they are not null, have a price < 0, and have at least one non-null ingredient with an amount > 0
* Add ingredient allows you to add ingredient objects to a recipe's internal list<br>
* Remove ingredient allows you to delete ingredients from a recipe<br>
* The name and price can be set or changed by their own setter methods<br>
* A recipe string is in the format: (Recipe name): (Ingredients)<br><br>

**User**<br>
* This class manages the user objects for coffeemaker, user is tied to the database using hibernate libraries<br>
* Variables<br>
  * ID: The user's id<br>
  * USERNAME: The user's username in system<br>
  * PASSWORD: a hashed password used for authentication<br>
  * ROLE: an enum used to store the user's role in system, either a customer or staff member<br>
* A constructor for a user object takes a string username, string password, and role enum<br>
* User passwords are hashed before being added to the database<br>
* A customer user is only able to order and view their order status, Staff are able to manage ingredients, recipes, and order statuses<br>
***
## **CoffeeMaker Roles**
The role enumeration defines the two current possible roles for users: CUSTOMERS and STAFF<br>
***
## **CoffeeMaker Statuses**
The status enumeration defines three current possible statuses for orders: ORDER_PLACED, ORDER_FULFILLED, and ORDER_COMPLETED<br>
***
## **CoffeeMaker Repositories**
### The following is a list of the repositories in coffeemaker<br>
**Customer Order Repository**<br>
* This repository is used to provide CRUD operations for the order model<br>
* Orders can be found via status<br>
* Orders can be found via owner<br><br>
**Ingredient Repository**<br>
* This repository is used to provide CRUD operations for the ingredient model<br><br>
**Inventory Repository**<br>
* This repository is used to provide CRUD operations for the inventory model<br><br>
**Recipe Repository**<br>
* This repository is used to provide CRUD operations for the recipe model<br>
* Recipes can be found by name<br><br>
**User Repository**<br>
* This repository is used to provide CRUD operations for the user model<br>
* Users can be found by username<br>
***
## **CoffeeMaker Services**
**Customer Order Service**<br>
* Provides the database services for customer orders<br><br>
**Ingredient Service**<br>
* Provides the database services for ingredients<br><br>
**Inventory Service**<br>
* Provides the database services for inventory<br><br>
**Recipe Service**<br>
* Provides the database services for recipe<br><br>
**Service**<br>
* The service class is responsible for providing CRUD operations against the database. It can save objects, update them, retrieve them, or delete them<br>
* Each service class requires an appropriate repository instance<br><br>
**User Service**<br>
* Provides the database services for user services<br><br>
***
## **CoffeeMaker User Authentication**
* This class is responsible for password encoding and encryption<br>
***
## **Webpages**
**addInventory**<br>
* This page allows creating adding/updating existing ingredients in inventory<br><br>
**createuser**<br>
* This page allows creating new staff and customer users. Role is determined by a selection box<br><br>
**customerMenu**<br>
* This page allows customers to view and order existing recipes<br><br>
**deleteRecipe**<br>
* This page allows staff to delete recipes<br><br>
**edit_unit**<br>
* This page allows staff to edit recipes, deprecated<br><br>
**editrecipe**<br>
* This page allows staff to edit recipes, current, staff only<br><br>
**editrecipePage**<br>
* This page allows staff to edit recipes, deprecated<br><br>
**fulfillOrders**<br>
* This page allows staff to mark existing orders as complete<br><br>
**homePage**<br>
* The main page for coffeemaker, depreciated<br><br>
**index**<br>
* The main page for coffeemaker, links to user login and user creation<br><br>
**ingredient**<br>
* This page allows staff to create and add new ingredients to the database<br><br>
**inventory**<br>
* This page allows staff to view and manage inventory<br><br>
**loginUser**<br>
* This page allows users and staff to login into coffeemaker<br><br>
**makeCoffee**<br>
* This page allows customers to order coffees with existing recipes<br><br>
**recipe**<br>
* This page allows staff to create new recipes<br><br>
**remove_ingredient**<br>
* This page allows deletion of ingredients from inventory<br><br>
**staffMenu**<br>
* This page acts as the mainpage once staff login, provides access to the pages view orders, fulfill orders, adding recipes, editing recipes, deleting recipes, adding ingredients, and viewing inventory<br><br>
**viewOrderHistory**<br>
* This page allows staff to view the order history<br><br>
**viewOrders**<br>
* This page allows customers to view the status of their current order<br><br>