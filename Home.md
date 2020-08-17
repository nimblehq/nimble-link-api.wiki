# nimblelink-backend API docs

# Base URL
- https://backend.namtx.dev

# POST `/auth/storeauthcode`
Headers: 
> - `Content-Type: application/x-www-form-urlencoded`

Parameters:

> - *️⃣ `code` 
> - *️⃣ `code_verified`

Response:
> - **422** _Unprocessable Entity_
> - **500** _Internal Server Error_
> - **200** _OK_

```json
{
  "id": 1,
  "access_token": "YjcyYjc0MjBlNWQzZGY3NWE2YzkzMTZiMjJkMTNmMWIxNWY3NTMzOGE3ZWM1N2IxNmQwOTY2YjlmYTY3N2ZjNw==",
  "refresh_token": "MTBiMWY3N2QwYTc2MDAzOGVlMjc1MGRkMWU5M2E5ZDAzYjYwM2JjN2MxMjUwZTE5NTQ2NWM0YzJjOWViMzcxZQ==",
  "..."
}
```
# POST `/auth/logout`

Headers:
> - `Authorization: Bearer <access_token>`

Response:
> - **401** _Unauthorized_
> - **200** _OK_

# GET `/auth/userinfo`

Headers
> - `Authorization <access_token>`

Response:
> - 401 Unauthorized
> - 200 OK
```json
{
  "id":1,
  "created_at":"2020-08-12T09:48:28.493637Z",
  "updated_at":"2020-0814T15:19:58.181119Z",
   "deleted_at":null,
  "sub":"108939698196250378615",
  "picture":"https://lh6.googleusercontent.com/-3Rq4gDs3UyY/AAAAAAAAAAI/AAAAAAAAAAA/AMZuucm7mn69UxvX22Hpikl0fMr0PMTGdA/photo.jpg",
  "email":"nam@nimblehq.co"
}
```

# POST `/auth/refresh_token`

Headers:
> - `Content-Type: application/json`

Parameters:
> - *️⃣ `refresh_token`

Response:
> - 422 _Unprocessable Entity_
> - 401 _Unauthorized_
> - 200 _OK_

```json
{
  "id": 15,
  "created_at": "2020-08-14T15:19:58.187757Z",
  "updated_at": "2020-08-14T22:36:45.999172+07:00",
  "deleted_at": null,
  "access_token": "NDk3YzA0Mzk5NTBmZmNkMzI3OGMyYmQyMmQ0OGJlNjA1ZTZmNTY3NDg1MjU5YWRkOWE3MGEyN2JmMjY4NWU3NA==",
  "refresh_token": "MTBiMWY3N2QwYTc2MDAzOGVlMjc1MGRkMWU5M2E5ZDAzYjYwM2JjN2MxMjUwZTE5NTQ2NWM0YzJjOWViMzcxZQ==",
  "access_token_expires_at": "2020-08-15T10:36:45.997579+07:00",
  "refresh_token_expires_at": "2020-08-21T15:19:58.177992Z",
  "user_id": 1
}
```

# POST `/api/v1/links`

Headers:
> - `Authorization: Bearer <access_token>`
> - `Content-Type: application/json`

Parameters:
> - *️⃣ `original_url` 
> - `alias`
> - `password`

Response:
> - **401** _Unauthorized_
> - **422** _Unprocessable Entity_
> - **400** _Bad Request_
> - **200** _OK_


```json
{
  "id": 14,
  "created_at": "2020-08-14T22:39:24.147855+07:00",
  "updated_at": "2020-08-14T22:39:24.147855+07:00",
  "deleted_at": null,
  "original_url": "https://google.com",
  "alias": "ZTJiNW",
  "password": "",
  "user_id": 1
}
```

# GET `/api/v1/links`
Headers:
> - `Authorization: Bearer <access_token>`

Response:
> - **401** _Unauthorized_
> - **200** _OK_

```json
[
  {
    "id": 2,
    "created_at": "2020-08-12T11:16:37.422938Z",
    "updated_at": "2020-08-12T11:16:37.422938Z",
    "deleted_at": null,
    "original_url": "https://google.com",
    "alias": "NjE5ZW",
    "password": "",
    "user_id": 1
  },
  {
    "id": 14,
    "created_at": "2020-08-14T15:39:24.147855Z",
    "updated_at": "2020-08-14T15:39:24.147855Z",
    "deleted_at": null,
    "original_url": "https://google.com",
    "alias": "ZTJiNW",
    "password": "",
    "user_id": 1
  }
]
```

# DELETE `/api/v1/links/:id`
Headers
> - `Authorization: Bearer <access_token>`

Response:
> - **401** _Unauthorized_
> - **404** _Not Found_
> - **204** _No Content_

# PATCH `/api/v1/links/:id`

Headers:
> - `Authorization: Bearer <access_token>`
> - `Content-Type: application/json`

Parameters:
> - `alias`
> - `password`

Response:
> - **401** _Unauthorized_
> - **422** _Unprocessable Entity_
> - **400** _Bad Request_
> - **200** _OK_


```json
{
  "id": 14,
  "created_at": "2020-08-14T22:39:24.147855+07:00",
  "updated_at": "2020-08-14T22:39:24.147855+07:00",
  "deleted_at": null,
  "original_url": "https://google.com",
  "alias": "ZTJiNW",
  "password": "",
  "user_id": 1
}
```