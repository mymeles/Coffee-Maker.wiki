# UC8: Update Inventory
## 8.1 Preconditions
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has the appropriate permissions to update the inventory.

## 8.2 Main Flow
1. The staff member selects the "Update Inventory" option from the staff menu.
2. The system displays the current inventory.
3. The staff member updates the inventory details and saves the changes.

## 8.3 Sub-Flows
None.

## 8.4 Alternative Flows
None.

## 8.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Update Inventory | Update Inventory
2 | Updated Inventory Successfully | Update
3 | Failed to Update Inventory | Failed Update

## 8.6 Data Format

Field | Format
------|-------
Ingredient Name | String (1-50 characters)
Quantity | Integer

## 8.7 Acceptance Criteria
- The user can update the inventory.
- The system displays appropriate error messages for invalid actions.
- The updated inventory reflects the changes made by the user.
