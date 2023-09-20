
# Testing Overview:
User runs CoffeeMaker within Eclipse that results in the console printing 
“2023-03-22 10:21:50.414  INFO 11164 --- [  restartedMain] e.n.c.C.CoffeeMakerApplication: Started CoffeeMakerApplication in 9.177 seconds (JVM running for 10.164)”. 
<br/><br/>
User accesses the url “localhost:8080” to access the CoffeeMaker webpage.

# Test Data Summary:

CoffeeMaker should have all empty elements within mySQL.
<br/><br/>
User can ensure a proper starting point by accessing mySQL and navigating to the schemas. 
Refresh the page and select the existing CoffeeMaker schema. 
Right-click the CoffeeMaker schema and select “Drop schema…” then select “Drop Now”.

# Test Plan:

<table>
  <tr>
    <td><strong>Test ID</strong></td>
    <td><strong>Test Description</strong></td>
    <td><strong>Expected Results</strong></td><br>
    <td><strong>Actual Results</strong></td>
  </tr>
  <tr>
    <td><strong>Test #1 testId: testMenuLinks Jmdoming </strong></td>
    <td>
        Preconditions: Coffemaker is running and user is on main menu page
        Steps:
        1- User selects one of the menu link options <br>
        2- User goes to corresponding option page with a visible home button <br>
        3- User selects home button and returns to main menu <br>
    </td>
    <td>
        User is able to select any of the available links to navigate from main menu to other pages then return to main menu to repeat process <br>
        If the user is not an admin, page to create new admin users is not available / visible as an option
    </td>
    <td>
        User is able to successfully use links on home menu page to navigate between different Coffeemaker pages
<br/> <strong> PASS </strong>
    </td>
  </tr>
   <tr>
    <td><strong>Test #2 testId: testAddValidRecipe Jmdoming </strong></td>
    <td>
        Preconditions: User is logged into Coffeemaker, is on the add recipe page, and there are no recipes in database <br>
        Steps: <br>
        1- User adds 1 unit of Coffee to recipe <br>
        2- User adds 1 unit of Milk to recipe <br>
        3- User adds name “Test Coffee” <br>
        4- User sets price to 1 <br>
        5- User submits recipe to database
    </td>
    <td>
        The user’s recipe database now contains one recipe “Test Coffee” that has 1 Coffee and Milk as ingredients. <br>
        The current recipe on the add recipe page is reset to default values <br>
        The new recipe is available on the edit recipe page for that user
    </td>
    <td>
        Test Coffee recipe is successfully added to the database and becomes available as an option in Edit Recipe <br>
        The add recipe page resets to default form values upon adding Test Coffee
<br/> <strong> PASS </strong>
    </td>
  </tr>
 <tr>
    <td><strong>Test #3 testId: testAddInvalidRecipe Jmdoming </strong></td>
    <td>
        Preconditions: User is logged into Coffeemaker, is on the add recipe page, and there are no recipes in database <br>
        Steps: <br>
        1- User adds 1 unit of Coffee to recipe <br>
        2- User adds 1 unit of Milk to recipe <br>
        3- User sets price to 1 <br>
        4- User attempts to submit recipe to database
    </td>
    <td>
        The user receives a message that the recipe must have a name to be a valid recipe <br>
        The current recipe on the page is not cleared and the user is allowed to continue to modifying it <br>
        The current recipe is not available on the edit recipe page
    </td>
    <td>
        The user is unable to attempt submitting coffee without the name field and is given an error message for name stating “This is a required field. This field is invalid”<br>
        Attempting to click submit button does not reset form or add the invalid recipe to the database
<br/> <strong> PASS </strong>
    </td>
  </tr>
 <tr>
    <td><strong>Test #4</strong><br/>testId: testDeleteRecipe<br/>
 skverma</td>
    <td><strong>Preconditions:</strong><br/>
1)CoffeeMaker system is running on localHost:8080<br/>
2)CoffeeMaker system has a recipe successfully added in the system (Test # 2)<br/>

<br/><strong>Steps:</strong><br/>
1)Select DeleteRecipe from the main menu options<br/>
2)Make sure “Test Coffee” is selected in the list of all recipes shown<br/>
3)After selecting “Test Coffee”, select the Delete button<br/>
4) observe results 
</td>
<td>The recipe that the user selected (Test Coffee) is deleted from the system successfully<br/><br/>

A message populates the system that the recipe was successfully deleted<br/>

The user returns to the main page
</td>
<td><strong>Results: </strong><br/>
CoffeeMaker Application is running properly, system has loaded the previously added recipes from Test 2.<br/><br/>

When I clicked delete recipe, it successfully brought me to a list of recipes added to delete<br/>

I selected “Test Coffee” to delete and clicked the delete button, the recipe was successfully removed and a success message was shown that the recipe was properly deleted, only 1 recipe (recipe2) remains in the recipe list

**PASS**
</td>
  </tr>
 <tr>
    <td><strong>Test #5</strong><br/>testId: testEditRecipe<br/>
 skverma</td>
    <td><strong>Preconditions:</strong><br/>
1) CoffeeMaker system is running on localHost:8080<br/>
2) CoffeeMaker system has a recipe successfully added in the system (Test # 2)
<br/><br/>
Steps:<br/>
1) Select EditRecipe option from the menu<br/>
2) From a list of all recipes in the system select the recipe “Test Coffee”<br/>
3) Click the Edit Recipe option<br/>
4) Observe Results<br/>
5) Edit the price to 4 and the change the 1 unit of coffee ingredient to 2<br/>
6) Click the Submit button<br/>
7) Observe Results<br/>
</td>
    <td>The recipe Test Coffee is successfully edited with the new updated price of 4 and the units of the coffee ingredient successfully updated to 2 <br/><br/>

A message populates the system that the recipe was successfully deleted <br/>

The user returns to the main page<br/>
</td>
    <td><strong>Results: </strong><br/>
CoffeeMaker Application is running properly, system has loaded the previously added recipes from Test 2.<br/><br/>

When I clicked edit recipe, it successfully brought me to a list of recipes added to delete<br/><br/>

I selected “Test Coffee” to edit and clicked the edit recipe button, recipe was successfully edited and an success message was shown that the recipe was properly edited<br/><br/>

Recipe “Test Coffee” has the price 4 now and the ingredient for coffee is equal to 2<br/>

**PASS**
</td>
    
  </tr>
 <tr>
    <td><strong>Test #6<br/> testId: testAddValidIngredient<br/> cmlewis7</strong></td>
    <td>Preconditions:<br/> CoffeeMaker is running on localHost:8080. User is logged in and has selected ‘Add Ingredient’ from the home page.<br/><br/>

Steps:<br/>
1) The user enters a name for the ingredient<br/>
2) The users enters an initial amount for the ingredient<br/>
3) The users clicks ‘Add Ingredient’<br/>
</td>
    <td>The user receives a message that the ingredient was added and is given a fresh form to fill out. The new ingredient and its amount are added to the inventory.</td>
    <td>Message tells user the Ingredient was added, inventory is updated, form is cleared for next entry.<br/><br/>
PASS
</td>
  </tr>
 <tr>
    <td><strong>Test #7<br/>testId: testAddInvalidIngredient<br/>
 cmlewis7</strong></td>
    <td>Preconditions:<br/> CoffeeMaker is running on localHost:8080. User is logged in and has selected ‘Add Ingredient’ from the home page.
<br/><br/>
Steps:<br/>

1) The user enters a name for the ingredient<br/>
2) The users enters a negative initial amount for the ingredient<br/>
3) The users clicks ‘Add Ingredient’<br/>
</td>
    <td>The user gets an error message that the initial amount is an invalid number. Nothing is added to inventory.</td>
    <td>A pop up says the amount needs to be positive. New Ingredient isn’t added to the inventory.<br/><br/>
PASS
</td>
  </tr>
 <tr>
    <td><strong>Test #8</strong><br/>testId: testOrderValidBeverage<br/>
 skverma</td>
    <td><strong>Preconditions:</strong><br/>
1)CoffeeMaker system is running on localHost:8080<br/>
2) CoffeeMaker has sufficient ingredients added to make the beverage (Test #6- 2 chocolates and 1 Milk)<br/><br/>

<strong>Steps:</strong><br/>
1)The user selects the order Beverage option from the menu<br/>
2)The user selects the beverage chocolate milk<br/>
3)The user enters the money that will be used to purchase the beverage ($5 entered)<br/>
4)Select the Request Beverage Option<br/>
5)Check results<br/>
</td>
    <td>The system checks if there is enough money to pay for the selected beverage<br/>

The beverage is successfully ordered 
and there are enough ingredients to make the order, the ingredients (2 chocolate and 1 milk) are removed from the ingredients<br/>

A message indicating the beverage is ready appears and the user’s change is displayed ($3 in change)<br/>


The user returns to the main page<br/>
</td>
    <td><strong>Results:</strong><br/>
CoffeeMaker Application is running properly<br/>

User entered the money correctly and the message indicating beverage is ready appeared, change is displayed<br/>

**PASS** </td>
  </tr>
 <tr>
    <td><strong>Test #9<br/> testId: testOrderBeverageInsufficientFunds<br/>
 cmlewis7</strong></td>
    <td>Preconditions: CoffeeMaker is running on localHost:8080. User is logged in and has selected ‘Order Beverage’ from the home page. There are beverages available and enough ingredients to make them.<br/><br/>
Steps: <br/>
1) The user selects the desired beverage<br/>
2) The user enters the amount of money they will use<br/>
3) They request the beverage
</td>
    <td>An error message is printed telling the user their money wasn’t enough and will be returned. The user is returned to the purchase beverage page. No inventory changes.</td>
    <td>Error message successfully is there and the user is returned to the the purchase beverage with no inventory changes<br/><br/>
PASS
</td>
  </tr>
 <tr>
    <td><strong>Test #10</strong><br/>
testId: testAddStaff<br/>
 epkite</td>
    <td><strong>Preconditions:</strong><br/> CoffeeMaker is running on localHost:8080. User is logged in as an administrator.<br/><br/>

<strong>Steps:</strong><br/>
1) The admin selects “Create a User”.<br/>
2) The admin enters a username, password, and confirms the password.<br/>
3) The admin selects “Staff”.<br/>
4) The admin selects “Create User”.
</td>
    <td>A success message is displayed and the user is added as a staff member to the system.</td>
    <td><strong>Results:</strong><br/>
CoffeeMaker Application is running properly<br/><br/>

Sucess message is displayed properly and the user is added as a staff<br/><br/>

**PASS** </td>
  </tr>
 <tr>
    <td><strong>Test #11</strong><br/>
testId: testAddCustomer<br/>
 epkite</td>
    <td><strong>Preconditions:</strong><br/> CoffeeMaker is running on localHost:8080. User is logged in as an administrator.<br/><br/>

<strong>Steps:</strong><br/>
1) The admin selects “Create a User”.<br/>
2) The admin enters a username, password, and confirms the password.<br/>
3) The admin selects “Customer”.<br/>
4) The admin selects “Create User”.
</td>
    <td>A success message is displayed and the user is added as a customer to the system.</td>
    <td><strong>Results:</strong><br/>
CoffeeMaker Application is running properly<br/><br/>

Customer is added to the system properly and the success message shows up<br/><br/>

**PASS** </td>
  </tr>
 <tr>
    <td><strong>Test #12</strong><br/>
testId: testRemoveUser<br/>
 epkite</td>
    <td><strong>Preconditions:</strong><br/> 
CoffeeMaker is running on localHost:8080. User is logged in as an administrator. CoffeeMaker has users from Test #10/#11.<br/>
<br/>
<strong>Steps:</strong><br/>
1) The admin selects “Delete a User”. <br/>
2) The admin selects a user from the list displayed. <br/>
3) The admin selects “Confirm Deletion”.<br/>

</td>
    <td>A success message is displayed and the user is removed from the system.</td>
    <td> <strong>Results:</strong><br/>
<br/>
CoffeeMaker Application is running properly<br/>

User is properly removed from the system and the success message shows up<br/>
<br/>

**PASS** </td>
  </tr>

<tr>
    <td><strong>Test #13</strong><br/>
testId: testFufillOrder<br/>
 epkite</td>
    <td><strong>Preconditions:</strong><br/> 
CoffeeMaker is running on localHost:8080. User is logged in as an administrator.Conditions from Test #10/#11/#12/#8.<br/>
<br/>
<strong>Steps:</strong><br/>
1) The staff selects an order from the open order.<br/>
2) The staff makes the coffee.<br/>
3) The staff member selects “Fufill Order”.

</td>
    <td>A success message is displayed and the system removes the order from “Open Orders”. Customer is notified their order is ready.</td>
    <td> <strong>Results:</strong><br/>
<br/>
CoffeeMaker Application is running properly<br/>

The system properly removes the order from open orders, the customer is notified that their order is ready and the success message is displayed
<br/>
<br/>

**PASS** </td>
  </tr>

<td><strong>Test #14</strong><br/>
testId: testPickupOrder<br/>
 epkite</td>
    <td><strong>Preconditions:</strong><br/> 
CoffeeMaker is running on localHost:8080. User is logged in as an administrator.Conditions from Test #10/#11/#12/#8/#13.<br/>
<br/>
<strong>Steps:</strong><br/>
1) The customer receives a message that their order is complete.<br/>
2) Customer picks up their order.<br/>
3) Customer selects “Order Received”.


</td>
    <td>A success message is displayed and the system removes the order from “Orders for Pickup”.</td>
    <td> <strong>Results:</strong><br/>
<br/>
CoffeeMaker Application is running properly<br/>

Success message is displayed and the system removed the order from orders for pickup succesfully

<br/>
<br/>

**PASS** </td>
  </tr>

</table>


