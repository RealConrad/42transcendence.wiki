# Authentication
## Register User

**URL:** `/api/auth/register/`

**Method:** `POST`

**Description:** Register a new user.

**Request Body:**
```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

**Response:**
- 201 Created

```json
{
  "user": {
    "username": "testuser",
    "email": "test@example.com"
  },
  "refresh": "<refresh_token>",
  "access": "<access_token>"
}
```

## Login User
**URL:** `/api/auth/login/`

**Method:** `POST`

**Description:** Login a user and obtain JWT tokens.

**Request Body:**
```json
{
  "username": "testuser",
  "password": "password123"
}
```

**Response:**
- 200 OK
```json
{
  "refresh": "<refresh_token>",
  "access": "<access_token>",
  "user": {
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

## Refresh Token
**URL:** `/api/auth/token/refresh/`

**Method:** `POST`

**Description:** Refresh JWT tokens.

**Request Body:**
```json
{
  "refresh": "<refresh_token>"
}
```

**Response:**
- 200 OK
```json
{
  "access": "<access_token>"
}
```





