This page contains the description of the available REST API.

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

**URL:** http://127.0.0.1:8000/restapi/users/userid (for example, http://127.0.0.1:8000/restapi/users/1)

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

**URL:** http://127.0.0.1:8000/restapi/users/userid (for example, http://127.0.0.1:8000/restapi/users/1)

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

**URL:** http://127.0.0.1:8000/restapi/users/userid (for example, http://127.0.0.1:8000/restapi/users/1)

**Response:**

`HTTP 204 No Content`  
`Content-Type: application/json`  
