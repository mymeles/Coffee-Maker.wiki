# APIUserController

Handles operations related to Users, such as adding, updating, deleting, and retrieving users.

## GET /users

### Description
Retrieve all users in the system.

### Request
- URL: `/users`
- Method: `GET`

### Response
- Status: `200 OK` if users are found, `404 Not Found` if no users exist.
- Body: A JSON array of User 
- Example: 
```
[
    {
        "id": 1,
        "username": "johndoe",
        "password": "password123",
        "role": "CUSTOMER"
    },
    {
        "id": 2,
        "username": "janedoe",
        "password": "password456",
        "role": "STAFF"
    }
]

```

## GET /users/{username}

### Description
Retrieve a user by their username.

### Request
- URL: `/users/{username}`
- Method: `GET`

### Response
- Status: `200 OK` if the user is found, `404 Not Found` if the user does not exist.
- Body: A JSON object representing the User.
- Example: 
```
{
    "id": 1,
    "username": "johndoe",
    "password": "password123",
    "role": "CUSTOMER"
}
```

## PATCH /users/{username}/{password}

### Description
Update a user's password.

### Request
- URL: `/users/{username}/{password}`
- Method: `PATCH`

### Response
- Status: `200 OK` if the password is updated, `404 Not Found` if the user does not exist.
- Body: A success or error message.
- Example: 
```
{
    "status": "success",
    "message": "johndoe password updated"
}
```

## GET /users/{username}/{password}

### Description
Log into a user account by providing the username and password.

### Request
- URL: `/users/{username}/{password}`
- Method: `GET`

### Response
- Status: `200 OK` if the login details are correct, `404 Not Found` if the user does not exist, or `409 Conflict` if the password is incorrect.
- Body: A success or error message.
- Example: 
```
{
    "status": "success",
    "message": "Correct login details!"
}
```

## POST /users

### Description
Create a new user account.

### Request
- URL: `/users`
- Method: `POST`
- Body: A JSON object representing the new User.
- Example:
```
{
    "username": "testuser",
    "password": "pass",
    "role": 1
}
```

### Response
- Status: `201 Created` if the user is created, `409 Conflict` if the username already exists.
- Body: A success or error message.
- Example: 
```
{
  "status":"success",
  "message":"testuser successfully created"
}
```

## DELETE /users/{username}

### Description
Delete a user account by their username.

### Request
- URL: `/users/{username}`
- Method: `DELETE`

### Response
- Status: `200 OK` if the user is deleted, `409 Conflict` if the user does not exist.
- Body: A success or error message.
- Example: 
```
{
    "status": "success",
    "message": "testuser successfully deleted"
}
```
