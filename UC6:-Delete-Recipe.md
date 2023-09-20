# UC6: Delete Recipe

## 6.1 Preconditions
- User selected the Delete Recipe option from the menu [UC4]
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has a valid account with appropriate permissions.

## 6.2 Main Flow
1. The user will be shown a list of all recipes in the system.
2. The user may select one or more recipes that they want to delete.
3. The user selects the option to delete the recipes.
4. The selected recipes are deleted and a success message is displayed [Cannot Delete].
5. The user returns to the main menu [UC4].

## 6.3 Alternative Flows
- [Cannot Delete] If the recipe is deleted by a concurrent user before it’s selected for deletion, an error message is displayed, and the user is returned to the list of recipes.

## 6.4 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Delete Recipe | Delete Recipe
2 | Chose Recipe for Deletion | Select
3 | Recipe Deleted Successfully | Delete
4 | Failed to Delete Recipe | Failed Delete

## 6.5 Data Format

Field | Format
------|-------
Recipe Name | String (1-50 characters)

## 6.6 Acceptance Criteria
- The user can delete a recipe from the list of recipes.
- The system displays appropriate error messages for invalid actions.
- The deleted recipe is removed from the system and is no longer visible in the list of recipes.
