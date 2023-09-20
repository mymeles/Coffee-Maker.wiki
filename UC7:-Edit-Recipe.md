# UC7: Edit Recipe
## 7.1 Preconditions
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has the appropriate permissions to edit recipes.

## 7.2 Main Flow
1. The staff member selects the "Edit Recipe" option from the staff menu.
2. The system displays a list of recipes available for editing.
3. The staff member selects a recipe to edit.
4. The staff member updates the recipe details and saves the changes.

## 7.3 Sub-Flows
None.

## 7.4 Alternative Flows
None.

## 7.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Edit Recipe | Edit Recipe
2 | Chose Recipe for Editing | Select
3 | Recipe Updated Successfully | Update
4 | Failed to Update Recipe | Failed Update

## 7.6 Data Format

Field | Format
------|-------
Recipe Name | String (1-50 characters)
Ingredients | List of ingredients with quantities

## 7.7 Acceptance Criteria
- The user can edit a recipe from the list of recipes.
- The system displays appropriate error messages for invalid actions.
- The edited recipe reflects the changes made by the user.