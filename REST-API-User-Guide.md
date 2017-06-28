# REST API User Guide

This page contains the description of the available REST API.

## API for Managing Users

This section contains the description of methods to manipulate User objects.

**NOTE** The local host URL should be replaced with the domain URL.

### List Users

Returns the list of Users created in the system. The list is ordered by creation date descending.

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

### Show User Details

Returns the list of Users created in the system. The list is ordered by creation date descending.

**Method:** GET

**URL:** http://127.0.0.1:8000/restapi/users/id (for example, http://127.0.0.1:8000/restapi/users/id)

**Response:**
