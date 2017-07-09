This page contains the description of the available REST API.

You can use Postman app or Chrome plugin for using the API.
The collection of request examples: https://www.getpostman.com/collections/ba7fc2125bb0b6392afd 

![postman](https://user-images.githubusercontent.com/28013464/27660132-556c764a-5c56-11e7-8f05-1316f43a84e7.png)

# Authentication
## Basic Authentication
Before sending any request, ensure to change the Authorization type from "no Auth" to "Basic Auth" and enter the login details of your user, press update request and then you can send your requests. 
Basic authentication allows also exploring the html API endpoints under http://127.0.0.1:8000/restapi/ .
## Token Authentication
To obtain an authentication token, send a POST request to http://127.0.0.1:8000/api-token/ with the body containing your username and password. 
`{`
	`"username": "galadmin",`
    `"password": "galya0401"`
`}`
The response provides the authentication token, which should be specified in the further request headers: `{"Authorization" : "Token your_obtained_token"}`

# API for Managing Users

This section contains the description of methods to manipulate User objects.

**NOTE** The local host URL should be replaced with the domain URL.

## List Users

Returns the list of Users created in the system and their basic details. The list is ordered by creation date descending.

**Method:** GET

**URL:** http://127.0.0.1:8000/restapi/users/

**Response:**

`HTTP 200 OK`  
`Content-Type: application/json`  

`{`  
    `"count": 4,`  
    `"next": null,`  
    `"previous": null,`  
    `"results": [`  
        `{`  
            `"id": 4,`  
            `"url": "http://127.0.0.1:8000/restapi/users/4/",`  
            `"username": "lala",`  
            `"email": "lala@example.com",`  
            `"last_name": "",`  
            `"first_name": ""`  
        `},`  
       `...`  
    `]`  
`}`  

## Create User

Creates a new user with the details specified in the message body. The `name` and `email` parameters are mandatory.

**Method:** POST

**URL:** http://127.0.0.1:8000/restapi/users/

**Media-type:** application/json

**Request body:** 

`{`  
    `"username": "eva",`  
    `"email": "eva@example.com",`  
    `"last_name": "",`  
    `"first_name": ""`  
`}`  

**Response:**

`HTTP 201 Created`  
`Content-Type: application/json`  
`Location: http://127.0.0.1:8000/restapi/users/5/`  

`{`  
    `"id": 5,`  
    `"url": "http://127.0.0.1:8000/restapi/users/5/",`  
    `"username": "eva",`  
    `"email": "eva@example.com",`  
    `"last_name": "",`  
    `"first_name": ""`  
`}`  

## Show User Details

Returns the basic details of the user specified by user id.

**Method:** GET

**URL:** http://127.0.0.1:8000/restapi/users/userid/   
(for example, http://127.0.0.1:8000/restapi/users/1/)

**Response:**

`HTTP 200 OK`  
`Content-Type: application/json`  

`{`  
    `"id": 4,`  
    `"url": "http://127.0.0.1:8000/restapi/users/4/",`  
    `"username": "lala",`  
    `"email": "lala@example.com",`  
    `"last_name": "",`  
    `"first_name": ""`  
`}`  

## Update User Details

Updates the basic details of the user specified by user id. The details provided in the request body are saved for the specified user.

**Method:** PUT

**URL:** http://127.0.0.1:8000/restapi/users/userid/   
(for example, http://127.0.0.1:8000/restapi/users/1/)

**Media-type:** application/json

**Request body:** 

`{`  
    `"username": "lala",`  
    `"email": "lala@example.com",`  
    `"last_name": "Galina",`  
    `"first_name": "Atamankina"`  
`}`  

**Response:**

`HTTP 200 OK`  
`Content-Type: application/json`  

`{`  
    `"id": 4,`  
    `"url": "http://127.0.0.1:8000/restapi/users/4/",`  
    `"username": "lala",`  
    `"email": "lala@example.com",`  
    `"last_name": "Galina",`  
    `"first_name": "Atamankina"`  
`}`  

## Delete User

Deletes the user specified by user id.

**Method:** DELETE

**URL:** http://127.0.0.1:8000/restapi/users/userid/   
(for example, http://127.0.0.1:8000/restapi/users/1/)

**Response:**

`HTTP 204 No Content`  
`Content-Type: application/json`  

# API for Managing User Profiles

This section contains the description of methods to manipulate detailed User Profile objects.

**NOTE** The local host URL should be replaced with the domain URL.

**NOTE** The POST and DELETE methods are not allowed for User Profile as it is automatically created and linked with a user. Deleting a user cascades to deleting their profile.

## List User Profiles

Returns the list of User Profiles created in the system and their details.

**Method:** GET

**URL:** http://127.0.0.1:8000/restapi/profiles/

**Response:**

`HTTP 200 OK`  
`Content-Type: application/json`  

`{`  
    `"count": 4,`  
    `"next": null,`  
    `"previous": null,`  
    `"results": [`  
        `{`  
            `"id": 1,`  
            `"url": "http://127.0.0.1:8000/restapi/profiles/1/",`  
            `"user": "http://127.0.0.1:8000/restapi/users/1/",`  
            `"personal_info": "",`  
            `"job_title": "QA",`  
            `"department": "Innovation",`  
            `"location": "Berlin",`  
            `"expertise": "doing QA, playing piano, having fun, presenting things",`  
            `"phone_number": "",`  
            `"contact_skype": "",`  
            `"contact_facebook": "",`  
            `"contact_linkedin": "",`  
            `"user_photo": "http://127.0.0.1:8000/media/img/XS14kYSiUTY.jpg"`  
        `}, `  
       `...`  
    `]`  
`}`  

## Show User Profile Details

Returns the basic details of the user specified by user id.

**Method:** GET

**URL:** http://127.0.0.1:8000/restapi/profiles/userid/   
(for example, http://127.0.0.1:8000/restapi/profiles/1/)

**Response:**

`HTTP 200 OK`  
`Content-Type: application/json`  

`{`  
    `"id": 1,`  
    `"url": "http://127.0.0.1:8000/restapi/profiles/1/",`  
    `"user": "http://127.0.0.1:8000/restapi/users/1/",`  
    `"personal_info": "",`  
    `"job_title": "QA",`  
    `"department": "Innovation",`  
    `"location": "Berlin",`  
    `"expertise": "doing QA, playing piano, having fun, presenting things",`  
    `"phone_number": "",`  
    `"contact_skype": "",`  
    `"contact_facebook": "",`  
    `"contact_linkedin": "",`  
    `"user_photo": "http://127.0.0.1:8000/media/img/XS14kYSiUTY.jpg"`  
`}  `  

## Update User Profile Details

Updates the basic details of the user specified by user id. The details provided in the request body are saved for the specified user.

**Method:** PATCH

**URL:** http://127.0.0.1:8000/restapi/profiles/userid/   
(for example, http://127.0.0.1:8000/restapi/profiles/1/)

**Media-type:** application/json

**Request body:** 

`{`  
    `"personal_info": "Nice and sweet.",`  
    `"job_title": "",`  
    `"department": "",`  
    `"location": "Moscow",`  
    `"expertise": "rest api",`  
    `"phone_number": "",`  
    `"contact_skype": null,`  
    `"contact_facebook": null,`  
    `"contact_linkedin": null`  
`} `  

**Response:**

`HTTP 200 OK`  
`Content-Type: application/json`
  
`{`  
    `"id": 7,`  
    `"url": "http://127.0.0.1:8000/restapi/profiles/7/",`  
    `"user": "http://127.0.0.1:8000/restapi/users/7/",`  
    `"personal_info": "Nice and sweet.",`  
    `"job_title": "",`  
    `"department": "",`  
    `"location": "Moscow",`  
    `"expertise": "rest api",`  
    `"phone_number": "",`  
    `"contact_skype": null,`  
    `"contact_facebook": null,`  
    `"contact_linkedin": null,`  
    `"user_photo": "http://127.0.0.1:8000/media/img/anon.png"`  
`}`  


# API for Managing Posts
## List Posts
Method: GET
URL: http://127.0.0.1:8000/restapi/posts/
## Create Post
Method: POST
URL: http://127.0.0.1:8000/restapi/posts/
## Show Post Details
Method: GET
URL: http://127.0.0.1:8000/restapi/posts/postid/
## Update Post
Method: PUT
URL: http://127.0.0.1:8000/restapi/posts/postid/
## Delete Post
Method: DELETE
URL: http://127.0.0.1:8000/restapi/posts/postid/
# API for Managing Hashtags
## List Hashtags
Method: GET
URL: http://127.0.0.1:8000/restapi/hashtags/
## Create Hashtag
Method: POST
URL: http://127.0.0.1:8000/restapi/hashtags/
## Show Hashtag Details
Method: GET
URL: http://127.0.0.1:8000/restapi/hashtags/hashtagid/
## Update Hashtag
Method: PUT
URL: http://127.0.0.1:8000/restapi/hashtags/hashtagid/
## Delete Hashtag
Method: DELETE
URL: http://127.0.0.1:8000/restapi/hashtags/hashtagid/