# Remember the Milk Clone

## Database Schema Design

![db_diagram](https://user-images.githubusercontent.com/104551393/208265013-642fcbf2-e58e-4bfd-b616-8bd30333fe62.png)

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```


### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Unauthorized",
      "statusCode": 401
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 401,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "Username is already in use."
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## LISTS

### Get all Lists of current user

Returns all the lists of current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/list/all
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
        "completed": false,
        "due": "Mon, 02 Jan 2023 00:00:00 GMT",
        "group_id": null,
        "id": 2,
        "name": "Household Chores",
        "notes": null,
        "user_id": 1
    },
    ```



### Get all lists of a group by group id

Returns all lists associated with a particular group

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/lists/groups/:groupId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
        "completed": false,
        "due": "Mon, 02 Jan 2023 00:00:00 GMT",
        "group_id": 1,
        "id": 2,
        "name": "Household Chores",
        "notes": null,
        "user_id": 1
    },
    ```

### Get list by list id

Returns a list by its id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/lists/id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
        "completed": false,
        "due": "Mon, 02 Jan 2023 00:00:00 GMT",
        "group_id": null,
        "id": 2,
        "name": "Household Chores",
        "notes": null,
        "user_id": 1
    },
    ```

### Create new list

Creates a new list associated with the current user or group

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/lists/new
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

### Edit existing list

Edits an existing list associated with the current user or group

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/lists/:listId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

### Delete a list

Deletes an existing list

* Require Authentication: true
* Require proper authorization: List must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/lists/:listId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a list with the specified id
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "List couldn't be found",
      "statusCode": 401
    }
    ```


## Tasks

### Get all tasks of current user

Returns all the tasks of current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/tasks/all
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
        "completedBy": "Mon, 02 Jan 2023 00:00:00 GMT",
        "due": "Mon, 02 Jan 2023 00:00:00 GMT",
        "list_id": 1,
        "id": 2,
        "name": "Eat a sandwich",
        "notes": null,
        "user_id": 1
    },
    ```


### Get task by task id

Returns a task by its id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/tasks/:taskId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
        "completedBy": "Mon, 02 Jan 2023 00:00:00 GMT",
        "due": "Mon, 02 Jan 2023 00:00:00 GMT",
        "group_id": null,
        "id": 2,
        "name": "Household Chores",
        "notes": null,
        "user_id": 1
    },
    ```

### Get all tasks by list id

Returns all the tasks associated with a list id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/tasks/lists/:listId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
        "completedBy": "Mon 02 Jan 2023 00:00:00 GMT",
        "due": "Mon 02 Jan 2023 00:00:00 GMT",
        "list_id": 1,
        "id": 2,
        "name": "Eat a sandwich",
        "notes": null,
        "user_id": 1
    },
    ```


### Create new task

Creates a new task associated with the current user or group Id

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/tasks/new
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

### Edit existing task

Edits an existing tasks associated with the current user or group

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/tasks/:taskId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Go to grocery store",
      "userId": "1",
      "notes": "words",
      "due": "2022-2-15",
      "groupId": 1
    }
    ```

### Delete a task

Deletes an existing task

* Require Authentication: true
* Require proper authorization: Task must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/tasks/:taskId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a task with the specified id
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Task couldn't be found",
      "statusCode": 401
    }
    ```

## Followers

### Get followers of current user

Returns all followers of the current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/follows/followers
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    },
    ```

### Get following of current user

Returns the following of the current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/follows/following
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    },
    ```

### Follow selected user

returns the followed user

* Require Authentication: true
* Request
  * Method: POST
  * URL: /follows/add/:userId
  * Headers:
    * Content-Type: application/json
  * Body:

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    }
    ```

## Unfollow selected user

### returns the unfollowed user

* Require Authentication: true
* Request
  * Method: POST
  * URL: /follows/delete/:userId
  * Headers:
    * Content-Type: application/json
  * Body:

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    }
    ```

## Groups

### Get all groups of current user

Returns all groups of the current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/groups/all
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     'id': self.id,
     'name': self.name,
     'image_url': self.image_url,
     'owner_id': self.owner_id,
    },
    ```


## Create new group

### Creates a new group for the current user

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/groups/create
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Cool guys club",
      "id": "1",
      "imageurl": "image.jpg",
      "ownerid": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Cool guys club",
      "id": "1",
      "imageurl": "image.jpg",
      "ownerid": 1
    }
    ```

### Delete a group

Deletes an existing group

* Require Authentication: true
* Require proper authorization: group must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/groups/:groupId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Group Successfully deleted",
      "statusCode": 200
    }
    ```

## Members

### Get all members based off of group id

Returns all members based off of group id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/members/group/:groupId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    },
    ```

## Add member to a group based off of group id

### Creates a new member in the specified group

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/members/:userId/group/:groupId
  * Headers:
    * Content-Type: application/json
  * Body:

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "image_url": "image.png"
    }
    ```

Deletes an existing member

* Require Authentication: true
* Require proper authorization: group must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/members/delete/:userId/group/:groupId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Member Successfully deleted",
      "statusCode": 200
    }
    ```
