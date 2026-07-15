# Authentication API

## Login

POST /api/login

### Request

{
  "email":"admin@example.com",
  "password":"password123"
}

### Response

{
  "token":"eyJhbGc..."
}