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
POST /api/v1/register/
```

Example request:

```
POST /api/v1/register/ HTTP/1.1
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
HTTP/1.1 201 CREATED
Content-Type: application/json; charset=utf-8

{
    "id": "2",
    "username": "enis",
    "email": "enis@factlist.org",
    "token": "example_token"
}
```

### User Authentication

```
POST /api/v1/login/
```

Example request:

```
POST /api/v1/login/ HTTP/1.1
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
    "id": "2",
    "username": "enis",
    "email": "enis@factlist.org",
    "token": "example_token"
}
```

### Posting a claim

```
POST /api/v1/claims/
```

Example request:

```
POST /api/v1/claims/ HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Token <YOUR-API-TOKEN>

{
    "links": [{"link": "http://www.bbc.com/news/world-asia-42999499"}],
    "text": "Thailand woman killed taking selfie on train tracks",
}
```

Example response:
```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    'date_created': '2018-02-28T12:42:44.191315Z',
    'text': 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
    'id': 9,
    'claim_links': [],
    'user': {
        'id': 1,
        'email': 'enis@factlist.org',
        'username': 'enis'
    }
    'evidences': []
}

```

### List of claims

```
GET /api/v1/claims/
```

Example request:

```
GET /api/v1/claims/ HTTP/1.1
Host: https://factlist.org
Content-Type: multipart/form-data
Authorization: Token <YOUR-API-TOKEN>
```

Example response:

```
[
        {
        "id": 4,
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
        "user": {
            "id": 4,
            "email": "enis@bob.com",
            "username": "enis"
        },
        "claim_links": [],
        "date_created": "2018-02-22T14:07:52.658847Z",
        "evidences": []
    },
    {
        "id": 5,
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
        "user": {
            "id": 4,
            "email": "enis@bob.com",
            "username": "enis"
        },
        "claim_links": [],
        "date_created": "2018-02-22T14:07:56.126445Z",
        "evidences": []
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
Authorization: Token <YOUR-API-TOKEN>
```

Example response:
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
    'date_created': '2018-02-28T12:42:44.191315Z',
    'text': 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
    'id': 9,
    'links': [],
    'user': {
        'id': 1,
        'email': 'enis@factlist.org',
        'username': 'enis'
    }
    'evidences': [],
    'files': []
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
Authorization: Token <YOUR-API-TOKEN>

{
    'date_created': '2018-02-28T12:42:44.191315Z',
    'text': 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.',
    'id': 9,
    'links': [],
    'user': {
        'id': 1,
        'email': 'enis@factlist.org',
        'username': 'enis'
    }
    'evidences': []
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
Authorization: Token <YOUR-API-TOKEN>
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
Authorization: Token <YOUR-API-TOKEN>

{
    "links": ["http://www.bbc.com/news/world-asia-42999499"],
    "files": []
    "evidence_text": "Thailand woman killed taking selfie on train tracks",
    "evidence_status": true,
    "user_id": 5
}
```

Example response.

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

[
    {
        "id": 1,
        "text": "Lorem",
        "status": "true",
        "created_at": "2018-03-03T18:05:22Z",
        "user": {
            "id": 1,
            "email": "enis@bob.com",
            "username": "enis"
        },
        "links": [
            {
                "link": "https://github.com/serafettin",
                "id": 1
            }
        ],
        "files": [
            {
                "file": "http://localhost:8001/media/files/claims/2018/03/03/octosetup-linux_i386.bin",
                "id": 1
            }
        ]
    }
]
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
Authorization: Token <YOUR-API-TOKEN>

```

Example response:

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
    "id": 1,
    "text": "Lorem",
    "status": "true",
    "created_at": "2018-03-03T18:05:22Z",
    "user": {
    "id": 1,
    "email": "enis@bob.com",
    "username": "enis"
    },
    "links": [
        {
            "link": "https://github.com/serafettin",
            "id": 1
        }
    ],
    "files": [
        {
            "file": "http://localhost:8001/media/files/claims/2018/03/03/test_files.bin",
            "id": 1
        }
    ]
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
Authorization: Token <YOUR-API-TOKEN>
```

Example response:

```
HTTP/1.1 204 NO CONTENT
Content-Type: application/json; charset=utf-8
```