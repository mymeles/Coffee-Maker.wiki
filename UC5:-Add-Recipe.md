# UC5: Add Recipe

## 5.1 Preconditions
- User selected the Add Recipe option from the menu [UC4]
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has a valid account with appropriate permissions.

## 5.2 Main Flow
1. A user selects the option to add a recipe.
2. The user enters the name and price of the recipe, and the units of each ingredient [Add Ingredient] [Remove Ingredient] [Edit Units] that make up the recipe [Too Many] [Invalid Price] [Invalid Unit] [Duplicate] [No Ingredients].
3. The user returns to the main menu [UC4].

## 5.3 Subflows
- [Add Ingredient] A user can select a new ingredient to add to the recipe.
- [Remove Ingredient] A user can remove an ingredient in the recipe.
- [Edit Units] A user can provide a unit for the ingredient [Invalid Unit].

## 5.4 Alternative Flows
- [Too Many] If there are already three recipes in the system, then a new recipe may not be added. An error message is printed, and the recipe is not added.
- [Invalid Price] The price must be a positive integer. If the price is not a positive integer then, an error message is printed, and the user is returned to the form to edit. The recipe is not added.
- [Invalid Unit] The units of coffee, sugar, milk, and chocolate must be positive integers. If the unit value on any of the ingredients is not a positive integer, an error message is printed, and the user is returned to the form to edit. The recipe is not added.
- [Duplicate] If the name of the new recipe already exists in a recipe in the system, an error message is printed, and the user is returned to the form to edit. The recipe is not added.
- [No Ingredients] If the recipe has no ingredients, then an error message is printed, and the user is returned to the form to edit. The recipe is not added.

## 5.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Add Recipe | Add Recipe
2 | Entered Recipe Details | Create
3 | Recipe Creation Failed | Failed Create

## 5.6 Data Format

Field | Format
------|-------
Recipe Name | String (1-50 characters)
Price | Positive Integer
Ingredients | List of Ingredients
Units | Positive Integer

## 5.7 Acceptance Criteria
- The user can add a new recipe with valid inputs.
- The system displays appropriate error messages for invalid inputs.
- The new recipe is added to the system and is visible in the list of recipes.
