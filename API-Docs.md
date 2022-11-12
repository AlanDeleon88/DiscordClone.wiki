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
      "profile_picture" : "imgurl"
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
    {
      "id" : 1
      "firstName": "John",
      "lastName": "Smith",
      "username": "jsmith",
      "profile_picture" : "imgurl"
      "email": "john.smith@gmail.com",
      "owned_servers" : [],
      "servers" : [],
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
  - Body: 
      ```json
    {
      "email" : "john.smith@gmail.com",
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
                                                "description" : "for gamerz"
                                                "server_icon" : "imgurl"
                                            },
                                        ]
                    "servers" : 
                                  [
                                    {
                                        "id" : 1
                                        "name" : "gamerz"
                                        "description" : "for gamerz"
                                        "server_icon" : "imgurl"
                                        "permissions" : "owner"
                                    },
                                    {
                                        "id" : 2
                                        "name" : "schoolscool"
                                        "description" : "for schoolz"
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
       ```json
          {
             "msg" : "logout successful"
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
- Get a user by id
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
                                                "description" : "for schoolz",
                                                "server_icon" : "imgurl"
                                            },
                                        ]
                    "servers" : 
                                  [
                                    {
                                        "id" : 1
                                        "name" : "gamerz"
                                        "description" : "for schoolz",
                                        "server_icon" : "imgurl"
                                        "permissions" : "owner"
                                    },
                                    {
                                        "id" : 2,
                                        "name" : "schoolscool",
                                        "description" : "for schoolz",
                                        "server_icon" : "imgurl",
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
  - Status Code : 404
  ```json
    {"error" : "unable to find a user with that id"}
  ```
### create a dm room
Creates a new DM room between 2 users OR if one exists with the same 2 users, returns the previously created one. url ID is the user who current user wants to DM.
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
  ```json
    {
      "id" : 1
      "user1_id" : 1
      "user2_id" : 2
      "user1_active" : true
      "user2_active" : true 
    }
  ```
- Error Response: Can't find user
  ```json
    {"error" : "unable to find a user with the id of {id}"}
  ```                     
### Edit user profile picture
Change the current user's profile picture
- Requires Authentication : true
- Request
  - Method : Put
  - URL : /users/:id
  - Headers : 
    - Content-Type : application/json
  - Body : 
    ```json
      {
        "profile_picture" : "imgurl"  
      }
    ```
- Successful Response
  - Status Code : 201
  - Headers : 
   - Content-Type : application/json
  - Body : 
     ```json
        {
          "profile_picture" : "new imgurl"
        }

     ```
- Error Response : Cannot find user with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a user with that id"}
  ```
- Error Response :  Body validation
  - Status Code : 400
  ```json
  {"error" : "profile_picture field required"}
  ```
## Servers
### Get all servers
Get all servers in the database
 - Require Authentication : true
 - Request : 
  - Method : Get
  - URL : /servers
  - Body: none
- Successful Response :
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
  - Body : 
    ```json
     {
       "servers" : [
                     {
                        "id" : 1,
                        "name" : "gamerz",
                        "owner_id" : 1,
                        "icon_img" : "imgurl"
                     },
                   ]
     }
    ```
### Get server by id
Gets a server by its id
- Require Authentication : true
- Request : 
  - Method : Get
  - URL : /servers/:id
  - Body : none
-Successful Response
  -Status Code : 200
  - Headers : 
    - Content-Type: application/json
  - Body:
    ```json
      {
        "id" : 1,
        "name" : "gamerz",
        "description" : "for schoolz"
        "icon_img" : "imgurl",
        "cover_img" : "imgurl"
        "owner_id" : 1,
        "members" : 
                    [
                      {
                         "id" : 1,
                         "username" : "Jsmhiz",
                         "profile_picture" : "imgurl",
                         "permissions_id" : 1 
                      }
                    ]
        "channels" : 
                     [
                       {
                         "id" : 1,
                         "server_id" : 1,
                         "name" : "valorantz",
                         "description" : "for the dinks"
                       },
                     ]
      }
   
    ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### Get all users in a server
Gets all the users who are a member of a server.
- Require Authentication : true
- Request
  - Method : Get
  - URL : /servers/:id/users
  - Body : none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
           "users" : [
                       {
                          "id" : 1,
                          "username" : "JShmiz",
                          "profile_picture" : "imgurl",
                          "permissions_id" : 1
                       }
                     ]
        }


      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### Get all channels in a server
Gets all the channels in the server
- Require Authentication : true
- Request
  - Method : Get
  - URL : /servers/:id/channels
  - Body : none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
           "channels" : [
                       {
                          "id" : 1,
                          "server_id" : 1
                          "name" : "valorantzz",
                          "description" : "for the dinks"
          
                       }
                     ]
        }


      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### Create a new server
Creates a new server
- Require Authentication : true
- Request
  - Method : Post
  - URL : /servers/
  - Body : 
    ```json
     {
       "name" : "gamerzonly",
       "description" : "for schoolz",
       "icon_img" : "imgurl"
     }
    ```
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 2,
          "owner_id" : 1,
          "name" : "gamzerzonly",
          "description" : "for schoolz",
          "icon_img" : "imgurl"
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
        "name": "name field required, or invalid characters",
      }
    }
    ```
### Edit a server
Edit a server
- Require Authentication : true
- Request
  - Method : Put
  - URL : /servers/:id
  - Body : 
    ```json
     {
       "name" : "gamerzonly",
       "description" : "for schoolz",
       "icon_img" : "imgurl"
     }
    ```
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 2,
          "owner_id" : 1,
          "name" : "gamzerzonlyEdit"
          "icon_img" : "imgurlEdit"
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
        "name": "name field required, or invalid characters",
        "server_icon" : "please provide a url for the new icon"
      }
    }
    ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### Delete a server
Delete a server
- Require Authentication : true
- Request
  - Method : Delete
  - URL : /servers/:id
  - Body : none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 2,
          "owner_id" : 1,
          "name" : "gamzerzonly"
          "icon_img" : "imgurl"
        }
      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### Create a new channel in server
Creates a new server
- Require Authentication : true
- Request
  - Method : Post
  - URL : /servers/:id/channels
  - Body : 
    ```json
     {
       "name" : "chillGamez",
       "description" : "for schoolz"
     }
    ```
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 1,
          "server_id" : 2,
          "name" : "chillGamez"
          "description" : "for chillz and gamez"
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
        "name": "name field required, or invalid characters",
      }
    }
    ```
### Join a server
Join a server as a member
- Require Authentication : true
- Request
  - Method : Post
  - URL : /servers/:id/join
  - Body :  none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 1,
          "user_id" : 1,
          "server_id" : 2,
          "permissions_id" : 1,
        }
      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### Leave a server
Leave a server as a member
- Require Authentication : true
- Request
  - Method : Delete
  - URL : /servers/:id/leave
  - Body : none

- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 1,
          "user_id" : 1,
          "server_id" : 2,
          "permissions_id" : 1,
        }
      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
### edit a members from permissions
Edits a members permission in the  server
- Require Authentication : true, must be server owner
- Request
  - Method : put
  - URL : /servers/:id/users/:userId
  - Body :
         ```json
           {
             "permission" : "Moderator"
           }
         ```

- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 1,
          "user_id" : 1,
          "server_id" : 2,
          "permissions_id" : 2,
        }
      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
- Error Response : Cannot find user with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a user with that id"}
  ```
- Error Response : Body validation
  - Status Code : 401
  ```json
     {"permission" : "invalid permission"}
  ```
### Kick a member from server
Removes user from server
- Require Authentication : true must be server owner
- Request
  - Method : Delete
  - URL : /servers/:id/users/:userId
  - Body : none

- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "id" : 1,
          "user_id" : 1,
          "server_id" : 2,
          "permissions_id" : 1,
        }
      ```
- Error Response : Cannot find server with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server with that id"}
  ```
- Error Response : Cannot find user with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a user with that id"}
  ```

## Channels
### Get channel by Id
returns a specific channel by its Id
- Require Authentication : true
- Request
  - Method : Get
  - URL : /channel/:id
  - Body :  none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
           "id" : 1,
           "server_id" : 1,
           "name" : "valorantz"
           "description" : "for the dinks"
        }
      ```
- Error Response : Cannot find channel with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a channel with that id"}
  ```
### Get all messages in a channel by id
Returns an array of all the messages in a channel
- Require Authentication : true
- Request
  - Method : Get
  - URL : /channel/:id/messages
  - Body :  none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "messages" : 
                       [
                         {
                           "id" : 1,
                           "sender_id" : 1,
                           "channel_id" : 1,
                           "body" : "hey guys!",
                           "image_url" : "imgurl",
                           "username" : "Jshmiz",
                           "profile_pic" : "imgurl" 
                         }
                       ]
        }
      ```
- Error Response : Cannot find channel with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a channel with that id"}
  ```
### Post a message to a channel
Post a message to a channel by its id
- Require Authentication : true
- Request
  - Method : Post
  - URL : /channel/:id
  - Body :  none
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
           "sender_id" : 1,  
           "body" : "hai guyz",
           "image" : "imgurl"
        }
      ```
- Error Response : Cannot find channel with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a channel with that id"}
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
        "body": "body field required, or invalid characters",
      }
    }
    ```
### Edit a channel
Edit a channel by it id
- Require Authentication : true
- Request
  - Method : Put
  - URL : /channel/:id
  - Body :  none
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
          "name" : "edited name"
          "description" : "edited desc"
        }
      ```
- Error Response : Cannot find channel with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a channel with that id"}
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
        "name": "name field required, or invalid characters",
      }
    }
    ``` 
### Delete a channel
Delete a channel by its id
- Require Authentication : true user must be server owner.
- Request
  - Method : Delete
  - URL : /channel/:id
  - Body :  none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : none
- Error Response : Cannot find channel with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a channel with that id"}
  ```
## Dm rooms
### Get all messages in a DM room
Returns an array of all messages in a DM room by its id
- Require Authentication : true
- Request
  - Method : Get
  - URL : /dm_rooms/:id/messages
  - Body :  none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
            "messages" : 
                       [
                         {
                           "id" : 1,
                           "sender_id" : 1,
                           "channel_id" : 1,
                           "body" : "hey guys!",
                           "image_url" : "imgurl",
                           "username" : "Jshmiz",
                           "profile_pic" : "imgurl" 
                         }
                       ]
        }
      ```
- Error Response : Cannot find a DM room with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a DM room with that id"}
  ```
## Get all users in DM room
Returns an array of all users in a dm room
- Require Authentication : true
- Request
  - Method : Get
  - URL : /dm_rooms/:id/users
  - Body :  none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
        {
            "users" : 
                       [
                         {
                           "id" : 1,
                           "username" : "Jshmitz",
                           "profile_picture" : "imgurl"
                         },
                         {
                           "id" : 2,
                           "username" : "JaneDog",
                           "profile_picture" : "imgurl"
                         }
                       ]
        }
- Error Response : Cannot find a DM room with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a DM room with that id"}
  ```
### Post a direct message in a DM room
Post a message in a direct message room by it id
- Require Authentication : true
- Request
  - Method : Post
  - URL : /dm_rooms/:id
  - Body : 
     ```json
         {
           "sender_id" : 1,
           "body" : "hey",
           "image_url" : "imgurl" 
         }
     ```
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id" : 1,
             "sender_id" : 1,
             "dm_room_id" : 1
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find DM room with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a DM room with that id"}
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
        "body": "body field required, or invalid characters",
      }
    }
    ``` 
### Edit a DM room active status
Changes users active status in DM room, which in turns sets its visibility
- Require Authentication : true
- Request
  - Method : Put
  - URL : /dm_rooms/:id
  - Body : none
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
            "id" : 1,
            "user1_id" : 1,
            "user2_id" : 2,
            "user1_active" : "false"
            "user2_active" : "true"
          }
      ```
- Error Response : Cannot find DM room with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a DM room with that id"}
  ```
## Server Messages
### Get server message by id
Returns a server message by id
- Require Authentication : true
- Request
  - Method : get
  - URL : /server_messages/:id
  - Body : none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id"
             "sender_id" : 1,
             "sender_username" : "Jsmhiz",
             "sender_profile_picture" : "imgurl"
             "channel_id" : 1,
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find a message with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a message with that id"}
  ```
### Edit a message by Id
Edit a message by its id
- Require Authentication : true
- Request
  - Method : Put
  - URL : /server_messages/:id
  - Body : 
     ```json
         {
           "body" : "hey",
           "image_url" : "imgurl" 
         }
     ```
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id" : 1,
             "sender_id" : 1,
             "channel_id" : 1
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find a server message with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server message with that id"}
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
        "body": "body field required, or invalid characters",
      }
    }
    ``` 
### Delete a server message by its id
Deletes a server message by its id
- Require Authentication : true
- Request
  - Method : Delete
  - URL : /server_messages/:id
  - Body : none
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id" : 1,
             "sender_id" : 1,
             "channel_id" : 1
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find server message with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a server message with that id"}
  ```
## Direct Messages
### Get direct message by id
Returns a direct message by id
- Require Authentication : true
- Request
  - Method : get
  - URL : /direct_messages/:id
  - Body : none
- Successful Response
  - Status Code : 200
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id"
             "sender_id" : 1,
             "sender_username" : "Jsmhiz",
             "sender_profile_picture" : "imgurl"
             "dm_room_id" : 1,
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find a direct message with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a direct message with that id"}
  ```
### Edit a direct message by Id
Edit a direct message by its id
- Require Authentication : true
- Request
  - Method : Put
  - URL : /direct_messages/:id
  - Body : 
     ```json
         {
           "body" : "hey",
           "image_url" : "imgurl" 
         }
     ```
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id" : 1
             "sender_id" : 1,
             "direct_id" : 1
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find a direct message with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a direct message with that id"}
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
        "body": "body field required, or invalid characters",
      }
    }
    ``` 
### Delete a direct message by its id
Deletes a direct message by its id
- Require Authentication : true
- Request
  - Method : Delete
  - URL : /direct_messages/:id
  - Body : none
- Successful Response
  - Status Code : 201
  - Headers : 
    - Content-Type : application/json
    - Body : 
      ```json
          {
             "id" : 1,
             "sender_id" : 1,
             "channel_id" : 1
             "body" : "hey",
             "image_url" : "imgurl" 
          }
      ```
- Error Response : Cannot find direct message with that Id
  - Status Code : 404
  ```json
    {"error" : "unable to find a direct message with that id"}
  ```