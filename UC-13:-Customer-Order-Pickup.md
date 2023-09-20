# UC 13: Customer Order Pickup
## 13.1 Preconditions
- Order must exist for the customer
- The customer must place an order before

## 13.2 Main Flow
1. The customer clicks the Order Status Page from the main menu
2. The system displays the user's customer display when the order is fulfilled or in-progress


## 13.3 Sub-Flows
None.

## 13.4 Alternative Flows
* [E1] The customer has not placed an order and the system will display an error message that no order has been fulfilled.

## 13.5 Logging

Transaction ID | Verbose Description | Transaction Type
---------------|---------------------|-----------------
1 | Order Status Completed | Update
2 | Order Status In-progress | Update
3 | Retrieve Staff Name | Retrieve 

## 13.6 Data Format

Field | Format
------|-------
Customer Name | Between 3 and 20 alpha characters and symbols - or _
Order Number | Between 1 to 5 characters
Order Item | Between 3 and 20 Characters
Status | Between 6 and 20 Characters

## 13.7 Acceptance Criteria
- The customer can successfully view if their order is fulfilled and check their order status
- The system displays appropriate error messages for invalid actions.