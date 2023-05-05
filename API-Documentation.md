**Smack** API documentation for the backend is as follows:

# Users

### USER AUTHORIZATION

All endpoints that require authorization

All endpoints that require a current user to be logged in with appropriate credentials.

* Request: endpoints that require authorization
* Error Response: Require authorization
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": ["Unauthorized"],
          }
          ```

### Log In a User

Logs in a current user with valid credentials and returns the current user’s information.

* Require Authentication: False
* Request: 
    * Method: POST
    * URL: /api/auth/login
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "email": "example_email@aa.io",
            "password": "example_password"
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![login](https://user-images.githubusercontent.com/63670745/232119940-c9b04b68-d33c-4679-a568-d8bd1b77338f.png)
* Error Response: invalid credentials
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![loginbadcre](https://user-images.githubusercontent.com/63670745/232120180-3a453104-ec40-49e1-b36c-ea598fe6d1e0.png)
* Error Response: body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![loginbv](https://user-images.githubusercontent.com/63670745/232120491-bb6685ac-e925-4af5-af86-f129cad959a7.png)

### Log Out

Logs out the currently authenticated user.

* Request: 
    * URL: /api/auth/logout
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "User logged out"
          }
          ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user’s information.

* Require Authentication: False
* Request: 
    * Method: POST
    * URL: /api/auth/signup
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "username": "example_username",
            "first_name": "example_first_name"
            "last_name": "example_last_name",
            "email": "example_email@aa.io",
            "password": "example_password"
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![signup](https://user-images.githubusercontent.com/63670745/232123683-02087f5e-bee6-4752-9dfd-17e7e26b67fc.png)
* Error Response: Email already exists
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![signupemail](https://user-images.githubusercontent.com/63670745/232123771-a3e8d1e6-0eb9-494a-9e8f-6d6ea8d8fc7f.png)
* Error Response: body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![signupbv](https://user-images.githubusercontent.com/63670745/232123793-3552162f-c9b5-49d2-9414-ae932942a601.png)

### Display All Users

Returns all user information.

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/users
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![alluser](https://user-images.githubusercontent.com/63670745/232124914-0a0ed76e-58cc-4822-b383-c06d3d5b8266.png)

### Display User by ID

Returns user information.

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/users/user_id
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
             "users": [
                 {
                     "avatar": "https://ca.slack-edge.com/T03GU501J-U0476TK99LH-61c6e53dbd3d-512",
                     "bio": "Hello, I'm Demo User.  Nice to meet you!",
                     "email": "demo@aa.io",
                     "first_name": "Demo",
                     "id": 1,
                     "last_name": "User",
                     "username": "Demo"
                 },
                 {
                     "avatar": "https://ca.slack-edge.com/T0266FRGM-UQ46QH94Z-gc24d346e359-512",
                     "bio": "Hello, I'm Marnie Jones.  Nice to meet you!",
                     "email": "marnie@aa.io",
                     "first_name": "Marnie",
                     "id": 2,
                     "last_name": "Jones",
                     "username": "marnie"
                  }
              ]
          }
          ```
* Error Response: User does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![userinfoerror](https://user-images.githubusercontent.com/63670745/232124481-a310633a-d6ab-462e-96a1-4b471db138bb.png)

### Edit User

Allows edit of user information.

* Require Authentication: True
* Request: 
    * Method: PUT
    * URL: /api/user/user_id
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "first_name": "John"
            "last_name": "Smith",
            "email": "john.smith@gmail.com",
            "avatar": "https://myaws.aws.com/mypic.jpg",
            "bio": "I'm a student at the local university."
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
              "id": 3
              "first_name": "John",
              "last_name": "Smith",
              "email": "john.smith@gmail.com",
              "avatar": "https://myaws.aws.com/mypic.jpg",
              "bio": "I'm a student at the local university."
          }
          ```
* Error Response: Couldn't find a User with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
              "message": "User couldn't be found",
              "statusCode": 404
          }
          ```
* Error Response: body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
              "message": "Validation Error",
              "statusCode": 400,
              "errors": {
              "first_name": "First name is required",
              "last_name": "Last name is required",
              "email": "Email is required",
              }
          } 
          ```

# Channels

### Get all channels

Returns all channel information.

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/channels/all
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
               "all_channels": [
                 {
                     "id": 1,
                     "name": "Slack Channel Name",
                     "is_private": false,
                     "is_direct": false
                  }
               ]
          }
          ```

### Get all channels belonging to user

Gets all channels belonging to the logged-in user.

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/channels/user
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
               "user_channels": [
                 {
                     "id": 1,
                     "name": "Slack Channel Name",
                     "is_private": false,
                     "is_direct": false
                  }
               ]
          }
          ```

### Get a single channel by id

Gets a channel and all its details

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/channels/channel_id
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
             "single_channel": [
                 {
                     "Members": {
                         "1": {
                          "avatar": "https://ca.slack-edge.com/T0266FRGM-UQ46QH94Z-gc24d346e359-512",
                          "bio": "Hello, ",
                          "email": "demo@aa.io",
                          "first_name": "Demosdfgsdfg",
                          "id": 1,
                          "last_name": "Usersdfgsdfg",
                          "username": "Demo"
                       },
                 },
                     "id": 1,
                     "name": "Slack Channel Name",
                     "subject": "Set your slack description here!",
                     "is_private": false,
                     "is_direct": false,
                     "created_at": "2021-11-19 20:39:36",
                     "updated_at": "2021-11-19 20:39:36",
                     "user_count": 3,
                     "owner": "Demo-lition"
                 }
              ]
          }
          ```
* Error Response: Channel does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {"message": "Resource not found"}
          ```
* Error Response: User does not have permission to view channel
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {"message": "Forbidden"}
          ```

### Create a new channel

Gets a channel and all its details

* Require Authentication: True
* Request: 
    * Method: POST
    * URL: /api/channels
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
         {
           "name": "New Channel Name",
           "subject": "New Channel description",
           "is_private": false,
           "is_direct": false
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "id": 2,
            "name": "New Channel Name",
            "subject": "New Channel description",
            "is_private": false,
            "is_direct": false,
            "created_at": "2021-11-19 20:39:36",
            "updated_at": "2021-11-19 20:39:36"
           }
           ```
* Error Response: Body validation error
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "Resource not found",
            "errors": "Please fill out all the fields."
          }
          ```

### Delete Channel

Delete a channel belonging to an authorized user.

* Require Authentication: True
* Request: 
    * Method: DELETE
    * URL: /api/channels/channel_id
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "Channel successfully deleted."
           }
           ```
* Error Response: Channel does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Resource not found"
          }
          ```
* Error Response: User does not belong in the channel with specified id
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Current user does not belong to the specified channel."
          }
          ```

### Edit Channel

Edit a channel belonging to the logged-in user.

* Require Authentication: True
* Request: 
    * Method: PUT
    * URL: /api/channels/channel_id
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "name": "History Study Channel",
            "subject": "Come study history with other history lovers",
            "is_private": False,
            "is_direct": False,
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
         {
           "id": 1,
           "name": "History Study Channel",
           "subject": "Come study history with other history lovers",
           "is_private": False,
           "is_direct": False,
           “created_at”: “TIMESTAMP”,
           “updated_at”: “TIMESTAMP”
          }
          ```
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "Validation Error",
            "errors": {
            "name": "Name is required",
          }
          ```
* Error Response: Channel does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Resource not found"
          }
          ```
* Error Response: User does not belong in the channel with specified id
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Current user does not belong to the specified channel."
          }
          ```

### Get channel messages

Get all messages belonging to a channel.

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/channels/channel_id/messages
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![channelmessages](https://user-images.githubusercontent.com/63670745/232158844-14f2daf8-df7a-4a9a-8ed9-1f31abd3b083.png)

### Create a channel message

Create a message belonging to a channel.

* Require Authentication: True
* Request: 
    * Method: POST
    * URL: /api/channels/channel_id
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
              "content": "example_content",
              "is_pinned": true / false
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "id": message_id,
            "user_id": user_id,
            "channel_id": channel_id,
            "content": content,
            "is_pinned": true / false,
            "created_at": time of creation,
            "updated_at": time of update
          }
          ```
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "Failed to create message",
          }
          ```
# Messages

### Edit a message

Edit a message.

* Require Authentication: True
* Request: 
    * Method: PUT
    * URL: /api/messages/message_id
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "content": "example_content",
            "is_pinned": true / false
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![msgedit](https://user-images.githubusercontent.com/63670745/232157107-d64e1faf-c715-4d19-adb8-b050a6cb9563.png)
* Error Response: Message does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Message could not be found",
            "status_code": 404
          }
          ```
* Error Response: Incorrect authorization
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "messages": "Forbidden"
            "status_code": 403
          }
          ```

### Delete a Message

Delete a message belonging to an authorized user.

* Require Authentication: True
* Request: 
    * Method: DELETE
    * URL: /api/messages/message_id
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "Successfully deleted."
            "status_code": 200
           }
           ```
* Error Response: Message does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Message could not be found",
            "status_code": 404
          }
          ```
* Error Response: Incorrect authorization
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "messages": "Forbidden"
            "status_code": 403
          }
          ```

### Post a reaction to a message

* Require Authentication: True
* Request: 
    * Method: POST
    * URL: /api/messages/message_id/reactions
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "reaction": "example_reaction",
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "id": "example_id",
            "user_id": "example_user_id",
            "message_id": "example_message_id",
            "reaction": "example_reaction",
           }
           ```
* Error Response: Message does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Message could not be found",
            "status_code": 404
          }
          ```
* Error Response: Unauthorized reaction
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "messages": "Failed to post reaction"
          }
          ```
### Get reactions to a message

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/messages/message_id/reactions
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![reactions](https://user-images.githubusercontent.com/63670745/232158228-59a31952-7414-4837-8a39-470f32884e63.png)
* Error Response: Message does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Message could not be found",
            "status_code": 404
          }
          ```

# Reaction

### Delete reaction

Delete a reaction.

* Require Authentication: True
* Request: 
    * Method: GET
    * URL: /api/reactions/reaction_id
    * Headers:
        * Content-Type: application/json
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
               "message": "Successfully deleted",
               "status_code": 200
          }
          ```
* Error Response: Reaction does not exist with specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": "Reaction could not be found",
            "status_code": 404
          }
          ```
* Error Response: Incorrect authorization
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "messages": "Forbidden"
            "status_code": 403
          }
          ```