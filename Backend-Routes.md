## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## /signup
* GET sign up page

* POST new user to database:

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false

Example Request Body:

```json
{
  "user": {
    "firsName": "Jacob",
    "lastName": "Sample",
    "email": "jake@jake.jake",
    "password": "jakejake"
  }
}
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## /login
* POST log in user - email + password
Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * Headers:
    * Content-Type: 'application/json'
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
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## /logout
* DELETE log out user
* Request
  * Method: DELETE
  * Headers: Content-Type: ?

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body: 
    ```json
     {
       "Message": "Success"
     }
    ```

## /me 
* GET current user basic info (AUTHENTICATION REQUIRED)

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com"
    }
    ```

## /profiles/:userId
* GET an author profile (includes stories owned by a user)
* Require Authentication: False
* Request
  * Method: GET
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "imageUrl": "image.url",
    },
    "Stories": {
          "title": "title",
          "content": "this is sample content",
          "image_url": "/url/example",
          "created_at": "date string",   
    },
    "Following": {
          "numFollowing": 10,
          "numFollowers": 5,
    },
    
    ```

## /stories
* Method: GET user feed
* Require Authentication: False
* Request
  * Method: GET
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:

    ```json

       "Stories": [
        {
          "id": 1,
          "title": "title",
          "content": "this is sample content",
          "image_url": "/url/example",
          "created_at": "date string",
          "Author": {
              "id": 1,
              "firstName": "name",
              "lastName": "last name",
              "profile_image_url": "image/url",
             },
        },
        {
          "id": 2,
          "title": "title",
          "content": "this is sample content"
          "image_url": "/url/example",
          "created_at": "date string",
          "Author": {
              "id": 2,
              "firstName": "name",
              "lastName": "last name",
              "profile_image_url": "image/url"
             }   
         },   
      ]   
  ```
* POST user story (AUTHENTICATION REQUIRED)
* Require Authentication: true
* Request
  * Method: POST
  * Body: 
     ```json
        {
         "title": "This is my story",
         "content": "lorem ipsum....",
         "image_url": "this will be optional/can be null",
        }
      ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "This article is about tennis",
      "content": "Tennis is fun. Tennis is cool.",
      "image_url": "In person",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "title is required",
        "content": "content is required",
        "image_url": "this must be a url",
      }
    }
    ```

## /stories/:storyId
* Method: GET single story
* Require Authentication: false
* Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: 'application/json'
  * Body:
```json
    {
      "id": 1,
      "userId": 1,
      "title": "Evening Tennis on the Water",
      "content": "Enjoy rounds of tennis with a tight-nit group of people on the water facing the Brooklyn Bridge. Singles or doubles.",
      "image_url": "image/url"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "Author": {
          "id": 2,
          "firstName": "name",
          "lastName": "last name",
          "profile_image_url": "image/url"
        },
      "Likes": {
        "numLikes": 3,
      },
     "Comments": {
        "numComments": 10,
      },

    }
```
* UPDATE A STORY
* Method: PUT   
* AUTHENTICATION REQUIRED: true
* Request
  * Body: 
     ```json
        {
         "title": "This is my story",
         "content": "lorem ipsum....",
         "image_url": "this will be optional/can be null",
        }
      ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "This article is about tennis",
      "content": "Tennis is fun. Tennis is cool.",
      "image_url": "In person",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "title is required",
        "content": "content is required",
        "image_url": "this must be a url",
      }
    }
    ```


* Method: DELETE  
* AUTHENTICATION REQUIRED: true
* Request:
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
    

## /profiles/:userId/follows
list of authors followed
* Method: GET 
* Require Authentication: false
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "firstName": "Bob",
                "lastName": " Cruz",
                "imageUrl": "http://image.url"
            }    
        ```
* Method: POST (follow another user) 
* AUTHENTICATION REQUIRED: True
* Body: none (get userId from param)


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully Un-followed user"
            }
        ```


Unfollow User
* Method:UPDATE/DELETE 
* AUTHENTICATION REQUIRED: True
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully Un-followed user"
            }
        ```    

## /stories/:storyId/likes
* Method: POST (like a story) 
* AUTHENTICATION REQUIRED: True
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully liked story"
            }
        ```



* Method: UPDATE/DELETE (unlike a story) 
* AUTHENTICATION REQUIRED: True
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully un-liked story"
            }
        ```

## /comments/:commentId/likes
* Method: POST (like a comment) 
* AUTHENTICATION REQUIRED: True
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully liked a comment"
            }
        ```



* Method: UPDATE/DELETE (unlike a comment) 
* AUTHENTICATION REQUIRED: True
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully un-liked story"
            }
        ```

## /stories/:storyId/comments
* Method: GET comments on a story
* Authentication Required: false
* Body: none

* Successful Response:
   * Status Code: 200
   * Headers:
    * Content-Type: 'application/json'
  * Body:
```json
{
  "comments": [{
    "id": 1,
    "createdAt": "2016-02-18T03:22:56.637Z",
    "updatedAt": "2016-02-18T03:22:56.637Z",
    "content": "i like this story",
    "author": {
      "firstName": "jake",
      "lastName": "jacobson",
      "profile_image_url": "https://i.stack.imgur.com/xHWG8.jpg",
    }
  }]
}

```

Comment on a Story
* Method: POST
* AUTHENTICATION REQUIRED: True
* Body: 
    ```json 
        {
            "comment:"{
                "content": "this is a comment"
            }

        }
    ```


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:    
```json
            {
    "comment": {
    "id": 1,
    "storyId": 2,
    "createdAt": "2016-02-18T03:22:56.637Z",
    "updatedAt": "2016-02-18T03:22:56.637Z",
    "content": "It takes a Jacobian",
    "author": {
      "firstName": "jake",
      "lastName": "jacobson",
      "profile_image_url": "https://i.stack.imgur.com/xHWG8.jpg",
    }
  }
} 
```



## /comments/:commentId
* Method: PUT (Update)
* AUTHENTICATION REQUIRED: True
* Authorization Required: true (user must own comment)
* Body: 
    ```json 
        {
            "comment:"{
                "content": "this is a comment"
            }

        }
    ```


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
    ```json
                {
        "comment": {
        "id": 1,
        "createdAt": "2016-02-18T03:22:56.637Z",
        "updatedAt": "2016-02-18T03:22:56.637Z",
        "content": "It takes a Jacobian",
        "author": {
            "username": "jake",
            "bio": "I work at statefarm",
            "image": "https://i.stack.imgur.com/xHWG8.jpg",
            }
        }
    }
           
    ```
* Method: POST (reply to a specific comment)
* Authentication Required: True
* Body: 
    ```json 
        {
            "comment:"{
                "content": "this is a comment"
            }

        }
    ```

* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:    
```json
            {
    "comment": {
    "id": 1,
    "storyId": 2,
    "replyId": 3,
    "createdAt": "2016-02-18T03:22:56.637Z",
    "updatedAt": "2016-02-18T03:22:56.637Z",
    "content": "It takes a Jacobian",
    "author": {
      "firstName": "jake",
      "lastName": "jacobson",
      "profile_image_url": "https://i.stack.imgur.com/xHWG8.jpg",
    }
  }
} 
```


Request:
* Method: DELETE (Delete a Comment) 
* AUTHENTICATION REQUIRED: True
* Authorization required: True (user must own comment)
* Body: none


* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: 'application/json'
    * Body:
        ```json
            {
                "message": "Successfully deleted comment"
            }
        ```