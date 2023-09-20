# UC 12: View and Fulfill Beverages

## 12.1 Preconditions
- The staff member is authenticated and logged in to the CoffeeMaker website.

## 12.2 Main Flow
1. Staff Member selects "View Open Orders".
2. The system displays a list of open orders [No Orders].
3. Staff member selects an order and selects "Fulfill Order".
4. The system displays a success message and the customer is notified [UC13].

## 12.3 Sub-Flows
None

## 12.4 Alternative Flows
[No Orders] If there are no open orders then the system displays an error message and returns the staff member to the original staff member page.

## 12.5 Logging
Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Selected Complete Order | Complete Order
2 | Chose Order for Completion | Select
3 | Order Completed Successfully | Complete
4 | Failed to Complete Order | Failed Complete


## 12.6 Data Format
Field | Format
------|-------
Order Name | String (1-50 characters)

## 12.7 Acceptance Criteria
- The staff member can view a list of open orders.
- The staff member can select an order and set it as complete.
