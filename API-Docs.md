# Discord Clone
## API Documentation

## All endpoints that require authentication

All endpoints require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```
## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: Post
  - URL: /users/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body: 
         ```json
            "user" : {
                    "id" : 1
                    "first_name" : "John" 
                    "last_name"  : "Smith"
                    "username" : "Jsmhiz"
                    "email" : "Jsmix@gmail.com"
                    "profile_picture" : "imgurl"
                    "owned_servers" : []
                    "servers" :[]   
                    "dm_rooms" : []
                                 
      }
     ```
- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Invalid credential",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## User Authorization
### Login a user
- Request
  -Method: Post
  -URL : /auth/login
  - Body:
          ```json
              {
                "email" : "jshmiz@gmail.com"
                "password" : "password"
              }
          ```
- Successful Response
  -Status Code: 201
  - Headers:
    -Content-Type : application/json
  - Body: 
              ```json
            "user" : {
                    "id" : 1
                    "first_name" : "John" 
                    "last_name"  : "Smith"
                    "username" : "Jsmhiz"
                    "email" : "Jsmix@gmail.com"
                    "profile_picture" : "imgurl"
                    "owned_servers" : 
                                       [
                                            {
                                                "id" : 1
                                                "name" : "gamerz"
                                                "server_icon" : "imgurl"
                                            },
                                        ]
                    "servers" : 
                                  [
                                    {
                                        "id" : 1
                                        "name" : "gamerz"
                                        "server_icon" : "imgurl"
                                        "permissions" : "owner"
                                    },
                                    {
                                        "id" : 2
                                        "name" : "schoolscool"
                                        "server_icon" : "imgurl"
                                        "permissions" : "member"
                                    }
                                ]
                    "dm_rooms" : 
                                [
                                    {
                                        "id" : 1
                                        "user1_id" : 1
                                        "user2_id" : 2
                                        "user1_active" : "true"
                                        "user2_active" : "false"

                                    }
                                 ]
                                 
      }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "Credential": "Credential is required",
        "password": "Password is required"
      }
    }
    ```
### Logout a user
- logs a user out of the session

- Require Authentication: true
- Request
  - Method: Delete
  - URL : /auth/logout
  - Body: none
- Successful Response:
  - Body :
          {
             "msg" : "logout successful"
          }

## Users
### Get all registered users
Returns all users.
- Require Authentication : true
- Request
  - Method : GET
  - URL: /users
  - Body: none
- Successful Response
  - Status code: 200
  - Headers: 
    - Content-Type: application/json
  -Body:
    ```json
     {
       "users": [
                {
                  "id" : 1,
                  "first_name" : "John",
                  "last_name" : "Smith",
                  "username"  : "jshimizle",
                  "email" : "jshmiz@gmail.com",
                  "profile_picture" : "imgurl",
                }
              ]
     }

    ```
### get user by id
- get a user by id
- Require Authentication: true
- Request
  - Method : GET
  - URL : /users/:id
  - Body : none
- Successful Response
  - Status Code : 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
            "user" : {
                    "id" : 1
                    "first_name" : "John" 
                    "last_name"  : "Smith"
                    "username" : "Jsmhiz"
                    "email" : "Jsmix@gmail.com"
                    "profile_picture" : "imgurl"
                    "owned_servers" : 
                                       [
                                            {
                                                "id" : 1
                                                "name" : "gamerz"
                                                "server_icon" : "imgurl"
                                            },
                                        ]
                    "servers" : 
                                  [
                                    {
                                        "id" : 1
                                        "name" : "gamerz"
                                        "server_icon" : "imgurl"
                                        "permissions" : "owner"
                                    },
                                    {
                                        "id" : 2
                                        "name" : "schoolscool"
                                        "server_icon" : "imgurl"
                                        "permissions" : "member"
                                    }
                                ]
                    "dm_rooms" : 
                                [
                                    {
                                        "id" : 1
                                        "user1_id" : 1
                                        "user2_id" : 2
                                        "user1_active" : "true"
                                        "user2_active" : "false"

                                    }
                                 ]
                    "messages" : 
                                 [
                                    {
                                      "id" : 1,
                                      "sender_id" : 1,
                                      "body" : "message"
                                      "image" : "imgurl"
                                    }
                                 ] 
                                 
      }
    ```
- Error Response: Can't find user
  ```json
    {"error" : "unable to find a user with that id"}
  ```
### create a dm room
Creates a new DM room between 2 users OR if one exists with the same 2 users, returns the previously created one.
  - Method : Post
  - URL : /users/:id/dm
  - Headers:
             - application/json
  - Body:
          {
            "user1_id" : 1
            "user2_id" : 2
          }
- Successful Response:
  - Status Code: 201
  - Headers : 
    - application / json
  - Body : 
    {
      "id" : 1
      "user1_id" : 1
      "user2_id" : 2
      "user1_active" : true
      "user2_active" : true 
    }
- Error Response: Can't find user
  ```json
    {"error" : "unable to find a user with the id of {id}"}
  ```                     
### Edit user profile picture
Change the current user's profile picture
- Requires Authentication : true

