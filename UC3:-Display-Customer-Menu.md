# UC3: Display Customer Menu
## 3.1 Preconditions
- The customer is authenticated and logged in to the CoffeeMaker website.
- The customer has a valid account.

## 3.2 Main Flow
1. A customer goes to the CoffeeMaker website.
2. The system displays the customer menu with the following options:
   - Order Beverage [UC4]
   - View Order Status [UC5]
   - View Order History [UC6]
   - Manage Account Details [UC7]

## 3.3 Sub-Flows
None.

## 3.4 Alternative Flows
None.

## 3.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Order Beverage | Order Beverage
2 | Selected View Order Status | View Order Status

## 3.6 Data Format

No data format is required as the customer menu only involves selecting an option, which will redirect the user to the respective page.


## 3.7 Acceptance Criteria
- The customer menu is displayed correctly, with all options visible and functional.
- The customer can navigate to the desired use case by selecting the appropriate menu option.
