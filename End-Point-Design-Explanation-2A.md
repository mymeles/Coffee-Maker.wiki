# APIOrderController

Handles operations related to individual orders, such as adding, updating, and deleting orders, and marking orders as completed.

## POST /orders

### Description
Add a new order to the system.

### Request
- URL: `/orders`
- Method: `POST`
- Body: A JSON object representing the new Order.
- Example:
```
{
    "ownerName": "johndoe",
    "recipeOrdered": 1,
    "amountPaid": 5,
    "status": "pending"
}
```

### Response
- Status: `201 Created` if the order is added, `400 Bad Request` if there is an issue with the provided data.
- Body: A success or error message.
- Example: 
```
{
  "status":"success",
  "message":"Order successfully created"
}
```

## GET /orders

### Description
Retrieve a list of all orders in the system.

### Request
- URL: `/orders`
- Method: `GET`

### Response
- Status: `200 OK` if orders are found, `404 Not Found` if no orders exist.
- Body: A JSON array of Order objects.
- Example: 
```
[
  {
    "id": 1,
    "ownerName": "johndoe",
    "recipeOrdered": 1,
    "amountPaid": 5,
    "status": "pending"
  },
  {
    "id": 2,
    "ownerName": "janedoe",
    "recipeOrdered": 2,
    "amountPaid": 6,
    "status": "completed"
  }
]
```


## GET /orders/{id}

### Description
Retrieve a specific order by its ID.

### Request
- URL: `/orders/{id}`
- Method: `GET`

### Response
- Status: `200 OK` if the order is found, `404 Not Found` if the order does not exist.
- Body: A JSON object representing the Order.
- Example: 

```
{
    "id": 1,
    "ownerName": "johndoe",
    "recipeOrdered": 1,
    "amountPaid": 5,
    "status": "pending"
}
```

## PUT /orders/{id}

### Description
Update a specific order by its ID.

### Request
- URL: `/orders/{id}`
- Method: `PUT`
- Body: A JSON object representing the updated Order.
- Example:
```
{
    "id": 1,
    "ownerName": "johndoe",
    "recipeOrdered": 1,
    "amountPaid": 5,
    "status": "completed"
}
```

### Response
- Status: `200 OK` if the order is updated, `404 Not Found` if the order does not exist.
- Body: A success or error message.
- Example: 
```
{
  "status":"success",
  "message":"Order successfully updated"
}
```

## DELETE /orders/{id}

### Description
Delete a specific order by its ID.

### Request
- URL: `/orders/{id}`
- Method: `DELETE`

### Response
- Status: `200 OK` if the order is deleted, `404 Not Found` if the order does not exist.
- Body: A success or error message.
- Example: 
```
{
  "status":"success",
  "message":"Order successfully deleted"
}
```

## PUT /orders/{id}/complete

### Description
Mark a specific order as completed.

### Request
- URL: `/orders/{id}/complete`
- Method: `PUT`

### Response
- Status: `200 OK` if the order is marked as completed, `404 Not Found` if the order does not exist.
- Body: A success or error message.
- Example: 
```
{
  "status":"success",
  "message":"Order marked as completed"
}
```

# APIOrdersController

Handles operations related to the entire list of orders in the system, such as retrieving and updating orders, and fetching orders by username.

## GET /orders/all

### Description
Retrieve the Orders object containing the list of all orders in the system.

### Request
- URL: `/orders/all`
- Method: `GET`

### Response
- Status: `200 OK` if the Orders object is found, `404 Not Found` if there are no orders.
- Body: A JSON object representing the Orders object.
- Example: 
```
{
    "id": 1,
    "orders": [
        {
            "id": 1,
            "ownerName": "johndoe",
            "recipeOrdered": 1,
            "amountPaid": 5,
            "status": "pending"
        },
        {
            "id": 2,
            "ownerName": "janedoe",
            "recipeOrdered": 2,
            "amountPaid": 6,
            "status": "completed"
        }
    ]
}
```


## PUT /orders/all

### Description
Update the Orders object containing the list of all orders in the system.

### Request
- URL: `/orders/all`
- Method: `PUT`
- Body: A JSON object representing the updated Orders object.
- Example:
```
{
    "id": 1,
    "orders": [
        {
            "id": 1,
            "ownerName": "johndoe",
            "recipeOrdered": 1,
            "amountPaid": 5,
            "status": "completed"
        },
        {
            "id": 2,
            "ownerName": "janedoe",
            "recipeOrdered": 2,
            "amountPaid": 6,
            "status": "completed"
        }
    ]
}
```

### Response
- Status: `200 OK` if the Orders object is updated, `400 Bad Request` if there is an issue with the provided data.
- Body: A success or error message.
- Example: 
```
{
  "status":"success",
  "message":"Orders object successfully updated"
}
```

## GET /orders/user/{username}

### Description
Retrieve a list of orders placed by a specific user.

### Request
- URL: `/orders/user/{username}`
- Method: `GET`

### Response
- Status: `200 OK` if orders are found, `404 Not Found` if no orders exist for the specified user.
- Body: A JSON array of Order objects.
- Example: 
```
[
  {
    "id": 1,
    "ownerName": "johndoe",
    "recipeOrdered": 1,
    "amountPaid": 5,
    "status": "pending"
  },
  {
    "id": 3,
    "ownerName": "johndoe",
    "recipeOrdered": 3,
    "amountPaid": 7,
    "status": "completed"
  }
]
```

