## Challenges or Issues faced
Upon inspection, we have noticed a couple of issues that we feel are a challenge to the acceptance scenario.<br>

The first one is the front end does not consider accessibility with regards to color/shapes, tabs orders, and also tooltips to help the user complete the task they want to complete. This is a cornerstone of our coffeemaker system and takes priority.<br>

The code base we are working with although good in its standing there is not sufficient design documentation to refer to in terms of how the system is implemented. These will bring challenged which make it difficult to integrate new functionality and roles into the coffeemaker system. <br>

Unit tests satisfy the requirements but we have noticed that some of them are not meaningful tests that inspect the code. These would relate to the Ingredient API class and the back-end implementation for ingredients. Especially the ingredients database persistence testing.


## Paths of interest 
There are multiple paths of interest we have noticed while inspecting the base code for our coffee maker system. The home page is the center of attention with our current requirements. What the home page will look like will be based on the user that is logged into the coffeemaker system. A staff member will have a different view of the application than a customer and a manager. Customers will be able to order beverages and pay for those beverages where as staffs and managers have access to the full functionality of the coffeemaker application. As of right now, those distinctions have not been made and as we implement those roles those pages and their flow will change based on the user role. 
# 
### Front-End Design 
After inspecting the front end there seem to be certain inconveniences that will need to be resolved in our implementation. The first one is when a user tries to update ingredients it requires a lot more effort than it needs to. This will be mitigated by reimplementing the updated ingredient efficiency. 

The current system we have does not have enough assessability, such as bigger texts, visualizations, and colors. Upon inspecting this changes will be made by revamping how the front end will look. 

Certain error messages such as when a user input invalid inputs are not displayed correctly, in The Add ingredient, Edit ingredient, and Update ingredient. It is important to let the user know why their inputs are incorrect and as such the bugs will need to be fixed. 

We have also noticed that there are minor displaying issues about buttons not appearing where they are supposed to be. This bug shows when the user plays with the size of we browser window. The position of the functional buttons should be consistent as such will be fixed in this design. 

We will be using all the pages that already exist in the coffeemaker system but there are going to be modifications made to how they are displayed as new role-based users are introduced into the coffeemaker system. 
### Back-End Design 

The Back-end implementation as it stands will mostly be used by our new system. We will be using the inventory and recipe class supported by the ingredient class. These three POJOs are pillars of the implementation of our new coffeemaker system. As it stands now we won't be refactoring any of the code but utilizing the full implementation.

### REST API Endpoints
There are two things we have noticed while inspecting the REST API endpoints: 

1. The endpoints of the ingredient type are not being used as part of the coffeemaker system. These are endpoints that support operation on a single ingredient whether they are in the inventory or a recipe. For a more efficient and scalable system, these endpoints will have to be reimplemented to efficiently handle requests and CRUD operations done to the database. 
2. The Edit Recipe endpoint has an inefficient implementation of a recipe that is updated. It gets a recipe deletes the one that exists by that name and saves it back. This has a lot of drawbacks if we want to scale the coffeemaker system beyond just only saving only three recipes.

_In general, the REST API endpoints apart from the ones mentioned above are efficiently implemented and will be used to the full extent in our coffeemaker system. With the modification of the above two points our coffeemaker system should be utilized efficiently and implemented._ 

## New User Roles 
The new user roles we will be considered for this design proposal are as follows Manager, staff, and customer. There is only one coffeemaker manager who will be responsible for creating the roles of staff and also creating a customer. To make this role applicable there have to be changes made to the original base code we are working with. The pages that will be associated with these roles are as follows:<br>
* **Manager**: The manager is the sole owner of the coffee maker system and as such is entitled to the pages for updating ingredients, adding ingredients, adding a recipe, and editing a recipe. The manager is also responsible for creating new user roles (staff and customer) which will be a new page that is added to the system. 
* **Staff**: staff members can create new recipes, edit recipes, and complete user orders which are making the order. Those are the pages associated with the staff user role. 
* **Customer**: The customer user role is associated with the page for ordering a beverage. 

_There are new pages that will be added to the system to support the creation of these new roles which will include, a login page, and a separation between ordering a drink and making a drink._
