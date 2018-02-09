## List of endpoints

- [User Registration](#user-registration)
- [User Authentication](#user-authentication)
- [Posting a claim](#posting-a-claim)
- [List of claims](#list-of-claims)
- [Get a claim](#get-a-claim)
- [Modify a claim](#modify-a-claim)
- [Delete a claim](#delete-a-claim)
- [Post an evidence](#post-an-evidence)
- [Modify an evidence](#modify-an-evidence)
- [Delete an evidence](#delete-an-evidence)

### User Registration

```
POST /api/v1/register
```

Example request:

```
POST /api/v1/register HTTP/1.1
Host: https://factlist.org
Content-Type: application/json

{
    "username": "enis",
    "email": "enis@factlist.org",
    "password": "123456"
}
```

Example response:

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "ID": 5,
    "CreatedAt": "2018-02-02T17:51:36.464448+03:00",
    "UpdatedAt": "2018-02-02T17:51:36.464448+03:00",
    "DeletedAt": null,
    "username": "enis",
    "email": "enis@factlist.org",
    "password": "$2a$10$SmIX1audHzg0iAX6nHs6Xe.YcFN7xDbe8XWlCVDRqRbG590VtH9wm"
}
```

### User Authentication

```
POST /api/v1/login
```

Example request:

```
POST /api/v1/login HTTP/1.1
Host: https://factlist.org
Content-Type: application/json

{
    email: "enis@factlist.org",
    password: "123456"
}
```

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "token": "<USER_TOKEN>"
}
```

### Posting a claim

```
POST /api/v1/claims
```

Example request:

```
POST /api/v1/claims HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>

{
    "claim_links": ["http://www.bbc.com/news/world-asia-42999499"],
    "claim_text": "Thailand woman killed taking selfie on train tracks",
    "user_id": 5
}
```

Example response:
```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "ID": 12,
    "CreatedAt": "2018-02-02T17:50:18.643474+03:00",
    "UpdatedAt": "2018-02-02T17:50:18.643474+03:00",
    "DeletedAt": null,
    "user_id": 1,
    "text": "Thailand woman killed taking selfie on train tracks",
    "Files": [
        {
            "ID": 46,
            "CreatedAt": "2018-02-02T17:50:18.646746+03:00",
            "UpdatedAt": "2018-02-02T17:50:18.646746+03:00",
            "DeletedAt": null,
            "type": "image/png",
            "user_id": 1,
            "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/Screen Shot 2018-01-31 at 16.16.44.png"
        }
    ],
    "Links": [
        {
            "ID": 38,
            "CreatedAt": "2018-02-02T17:50:18.649405+03:00",
            "UpdatedAt": "2018-02-02T17:50:18.649405+03:00",
            "DeletedAt": null,
            "url": "http://www.bbc.com/news/world-asia-42999499",
            "archive_url": "",
            "user_id": 5
        }
    ],
    "Evidences": null,
    "User": {
        "ID": 0,
        "CreatedAt": "0001-01-01T00:00:00Z",
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "username": "",
        "email": "",
        "password": ""
    }
}
```

### List of claims

```
GET /api/v1/claims
```

Example request:

```
GET /api/v1/claims HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>
```

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

[
    {
        "ID": 1,
        "CreatedAt": "2018-02-02T16:10:07+03:00",
        "UpdatedAt": "2018-02-02T16:10:07+03:00",
        "DeletedAt": null,
        "user_id": 1,
        "text": "Thailand woman killed taking selfie on train tracks",
        "Files": [
            {
                "ID": 25,
                "CreatedAt": "2018-02-02T16:10:07+03:00",
                "UpdatedAt": "2018-02-02T16:10:07+03:00",
                "DeletedAt": null,
                "type": "image/jpeg",
                "user_id": 1,
                "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/photo_2017-11-17_16-14-20.jpg"
            }
        ],
        "Links": [
            {
                "ID": 31,
                "CreatedAt": "2018-02-02T17:07:12+03:00",
                "UpdatedAt": "2018-02-02T17:07:12+03:00",
                "DeletedAt": null,
                "url": "http://www.bbc.com/news/world-asia-42999499",
                "archive_url": "",
                "user_id": 0
            }
        "Evidences": null,
        "User": {
            "ID": 1,
            "CreatedAt": "2018-01-28T14:40:20+03:00",
            "UpdatedAt": "2018-01-28T14:40:20+03:00",
            "DeletedAt": null,
            "username": "enis",
            "email": "enis@factlist.org",
            "password": "$2a$10$bWTLbkXD7nSF5m0WoQyUbe9I7MkodrrHiXbKIl8pv7adm6SvfgEk."
        }
    },
    {
        "ID": 3,
        "CreatedAt": "2018-02-02T16:15:20+03:00",
        "UpdatedAt": "2018-02-02T16:15:20+03:00",
        "DeletedAt": null,
        "user_id": 1,
        "text": "example claim text",
        "Files": [
            {
                "ID": 26,
                "CreatedAt": "2018-02-02T16:15:20+03:00",
                "UpdatedAt": "2018-02-02T16:15:20+03:00",
                "DeletedAt": null,
                "type": "image/jpeg",
                "user_id": 1,
                "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/photo_2017-11-17_16-14-20.jpg"
            }
        ],
        "Links": null,
        "Evidences": null,
        "User": {
            "ID": 1,
            "CreatedAt": "2018-01-28T14:40:20+03:00",
            "UpdatedAt": "2018-01-28T14:40:20+03:00",
            "DeletedAt": null,
            "username": "onerciller",
            "email": "onerciller@gmail.com",
            "password": "$2a$10$bWTLbkXD7nSF5m0WoQyUbe9I7MkodrrHiXbKIl8pv7adm6SvfgEk."
        }
    }
]
```

### Get a claim

```
GET /api/v1/claims/:claim_id
```

Example request:

```
GET /api/v1/claims/:claim_id HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>
```

Example response:
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "ID": 12,
    "CreatedAt": "2018-02-02T17:50:19+03:00",
    "UpdatedAt": "2018-02-02T17:50:53+03:00",
    "DeletedAt": null,
    "user_id": 1,
    "text": "example claim text",
    "Files": [
        {
            "ID": 46,
            "CreatedAt": "2018-02-02T17:50:19+03:00",
            "UpdatedAt": "2018-02-02T17:50:19+03:00",
            "DeletedAt": null,
            "type": "image/png",
            "user_id": 1,
            "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/Screen Shot 2018-01-31 at 16.16.44.png"
        }
    ],
    "Links": [
        {
            "ID": 38,
            "CreatedAt": "2018-02-02T17:50:19+03:00",
            "UpdatedAt": "2018-02-02T17:50:19+03:00",
            "DeletedAt": null,
            "url": "www.google.com",
            "archive_url": "",
            "user_id": 1
        }
    ],
    "Evidences": [
        {
            "ID": 35,
            "CreatedAt": "2018-02-02T17:50:53+03:00",
            "UpdatedAt": "2018-02-02T17:50:53+03:00",
            "DeletedAt": null,
            "user_id": 1,
            "status": "true",
            "text": "example evidence text",
            "Files": [
                {
                    "ID": 47,
                    "CreatedAt": "2018-02-02T17:50:53+03:00",
                    "UpdatedAt": "2018-02-02T17:50:53+03:00",
                    "DeletedAt": null,
                    "type": "image/png",
                    "user_id": 1,
                    "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/Screen Shot 2018-01-31 at 16.16.44.png"
                }
            ],
            "Links": [
                {
                    "ID": 39,
                    "CreatedAt": "2018-02-02T17:50:53+03:00",
                    "UpdatedAt": "2018-02-02T17:50:53+03:00",
                    "DeletedAt": null,
                    "url": "www.testevidencelink.com",
                    "archive_url": "",
                    "user_id": 1
                }
            ],
            "User": {
                "ID": 0,
                "CreatedAt": "0001-01-01T00:00:00Z",
                "UpdatedAt": "0001-01-01T00:00:00Z",
                "DeletedAt": null,
                "username": "",
                "email": "",
                "password": ""
            }
        }
    ],
    "User": {
        "ID": 1,
        "CreatedAt": "2018-01-28T14:40:20+03:00",
        "UpdatedAt": "2018-01-28T14:40:20+03:00",
        "DeletedAt": null,
        "username": "onerciller",
        "email": "onerciller@gmail.com",
        "password": "$2a$10$bWTLbkXD7nSF5m0WoQyUbe9I7MkodrrHiXbKIl8pv7adm6SvfgEk."
    }
}
```

### Modify a claim

```
PATCH /api/v1/claims/:claim_id
```

Example request:

```
PATCH /api/v1/claims/:claim_id HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>

{
    "evidence_links": [https://testevidencelink.com],
    "evidence_status": true,
    "evidence_text" "Example evidence text",
    "user_id": 1 
}
```

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    "ID": 12,
    "CreatedAt": "2018-02-02T17:50:19+03:00",
    "UpdatedAt": "2018-02-02T17:50:53.296669+03:00",
    "DeletedAt": null,
    "user_id": 1,
    "text": "example claim text",
    "Files": null,
    "Links": null,
    "Evidences": [
        {
            "ID": 35,
            "CreatedAt": "2018-02-02T17:50:53.298649+03:00",
            "UpdatedAt": "2018-02-02T17:50:53.298649+03:00",
            "DeletedAt": null,
            "user_id": 1,
            "status": "true",
            "text": "example evidence text",
            "Files": [
                {
                    "ID": 47,
                    "CreatedAt": "2018-02-02T17:50:53.308393+03:00",
                    "UpdatedAt": "2018-02-02T17:50:53.308393+03:00",
                    "DeletedAt": null,
                    "type": "image/png",
                    "user_id": 1,
                    "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/Screen Shot 2018-01-31 at 16.16.44.png"
                }
            ],
            "Links": [
                {
                    "ID": 39,
                    "CreatedAt": "2018-02-02T17:50:53.304057+03:00",
                    "UpdatedAt": "2018-02-02T17:50:53.304057+03:00",
                    "DeletedAt": null,
                    "url": "www.testevidencelink.com",
                    "archive_url": "",
                    "user_id": 1
                }
            ],
            "User": {
                "ID": 0,
                "CreatedAt": "0001-01-01T00:00:00Z",
                "UpdatedAt": "0001-01-01T00:00:00Z",
                "DeletedAt": null,
                "username": "",
                "email": "",
                "password": ""
            }
        }
    ],
    "User": {
        "ID": 0,
        "CreatedAt": "0001-01-01T00:00:00Z",
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "username": "",
        "email": "",
        "password": ""
    }
}
```

### Delete a claim

```
DELETE /api/v1/claims/:claim_id
```

Example request:

```
DELETE /api/v1/claims/:claim_id HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>
```

Example response:

```
HTTP/1.1 204 NO CONTENT
Content-Type: application/json; charset=utf-8
```

### Post an evidence

```
POST /api/v1/evidences
```

Example request:

```
POST /api/v1/claims HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>

{
    "evidence_links": ["http://www.bbc.com/news/world-asia-42999499"],
    "evidence_text": "Thailand woman killed taking selfie on train tracks",
    "evidence_status": true,
    "user_id": 5
}
```

Example response.

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    {
    "ID": 36,
    "CreatedAt": "2018-02-02T18:00:18.219394+03:00",
    "UpdatedAt": "2018-02-02T18:00:18.219394+03:00",
    "DeletedAt": null,
    "user_id": 1,
    "status": "true",
    "text": "",
    "Files": [
        {
            "ID": 48,
            "CreatedAt": "2018-02-02T18:00:18.222347+03:00",
            "UpdatedAt": "2018-02-02T18:00:18.222347+03:00",
            "DeletedAt": null,
            "type": "image/jpeg",
            "user_id": 1,
            "source": "https://s3.eu-central-1.amazonaws.com/factlist.org/uploads/photo_2017-11-17_16-14-20.jpg"
        }
    ],
    "Links": [
        {
            "ID": 40,
            "CreatedAt": "2018-02-02T18:00:18.225385+03:00",
            "UpdatedAt": "2018-02-02T18:00:18.225385+03:00",
            "DeletedAt": null,
            "url": "www.evidencelinks.com",
            "archive_url": "",
            "user_id": 0
        }
    ],
    "User": {
        "ID": 0,
        "CreatedAt": "0001-01-01T00:00:00Z",
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "username": "",
        "email": "",
        "password": ""
    }
    }
}
```

### Modify an evidence

```
PATCH /api/v1/evidences/:evidence_id
```

Example request:

```
PATCH /api/v1/evidences/:evidence_id HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Bearer <YOUR-API-TOKEN>

```

Example response:

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "ID": 0,
    "CreatedAt": "0001-01-01T00:00:00Z",
    "UpdatedAt": "2018-02-02T18:02:11.521408+03:00",
    "DeletedAt": null,
    "user_id": 1,
    "status": "",
    "text": "update  evidence text",
    "Files": null,
    "Links": null,
    "User": {
        "ID": 0,
        "CreatedAt": "0001-01-01T00:00:00Z",
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "username": "",
        "email": "",
        "password": ""
    }
}
```

### Delete an evidence

```
DELETE /api/v1/evidences/:evidence_id
```

Example request:

```
DELETE /api/v1/evidences/:evidence_id HTTP/1.1
Host: https://factlist.org
Content-Type: application/json
Authorization: Bearer <YOUR-API-TOKEN>
```

Example response:

```
HTTP/1.1 204 NO CONTENT
Content-Type: application/json; charset=utf-8
```