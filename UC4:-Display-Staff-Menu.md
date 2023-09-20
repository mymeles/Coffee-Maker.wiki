# UC4: Display Staff Menu
## 4.1 Preconditions
- The staff member is authenticated and logged in to the CoffeeMaker website.
- The staff member has a valid account with appropriate permissions.

## 4.2 Main Flow
1. A staff member goes to the CoffeeMaker website.
2. The system displays the staff menu with the following options:
   - Add Recipe [UC5]
   - Delete Recipe [UC6]
   - Edit Recipe [UC7]
   - Update Inventory [UC8]
   - View List of Users [UC9]
   - Create User [UC10]
   - Delete User [UC11]

## 4.3 Sub-Flows
None.

## 4.4 Alternative Flows
None.

## 4.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Add Recipe | Add Recipe
2 | Selected Delete Recipe | Delete Recipe
3 | Selected Edit Recipe | Edit Recipe
4 | Selected Update Inventory | Update Inventory
5 | Selected Add Ingredient | Add Ingredient
6 | Selected View Users | View Users
7 | Selected Create User | Create User
8 | Selected Delete User | Delete User

## 4.6 Data Format

No data format is required as the staff menu only involves selecting an option, which will redirect the user to the respective page.

## 4.7 Acceptance Criteria
- The staff menu is displayed correctly, with all options visible and functional.
- The staff member can navigate to the desired use case by selecting the appropriate menu option.