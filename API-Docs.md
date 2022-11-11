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
                                 
      }
    ```
- Error Response:
  ```json
    {"error" : "unable to find a user with that id"}
  ```



