# Backend
## Signup API
HTTP Method: `POST`

URL: `localhost:8080/signup`

Body:
```json 
{
    "email": "john.doe@ufl.edu",
    "username": "johndoe",
    "password": "password123",
    "name": "John"
}
```
Response: 
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "data": {
            "InsertedID": "61e910ddf76bbd299b7e7445"
        }
    }
}
```

## Login API

HTTP Method: `POST`

URL: `localhost:8080/users/loginuser`

Body:
```json
{
    "username": "albert",
    "password": "special-relativity"
}
```

Response:
```json
 {
    "status": 200,
    "message": "success",
    "data": {
        "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoiYWxiZXJ0IiwiZXhwIjoxNjQ0MTI5MjI3LCJpYXQiOjE2NDM5NTY0MjcsImlzcyI6IkFkbWluIn0.l-k8vmK1yq121j5yXV6SJL468Zrm7wJKzloYpoPzUHo"
    }
}
```