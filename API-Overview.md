## Overview:
The Simple-Reddit API is based on REST. In general, Simple-Reddit API uses standard HTTP methods and response codes, and accepts JSON request bodies and returns JSON responses. Our API has predictable resource-oriented URLs, and a standard response structure.

We have used the [Gin](https://github.com/gin-gonic/gin) Go Web-Framework to write the APIs and create the web-server.

We use [JWT](https://jwt.io/introduction) for authentication of users and [bcrypt](https://en.wikipedia.org/wiki/Bcrypt) to safely store passwords.

## Standard Response Structure:
Every API endpoint's response has these fields:
* `"status"` - HTTP Status Codes (such as 200 OK, 201 Created, 404 Not Found etc)
* `"message"` - Which can take the values of `"success"` , `"failure"` , `"error"`
* `"data"` - For all the data and error messages.

## Binding Error

If the JSON which is sent in the body of the request, has different data-types for variables in comparison to the struct to which it is binding to, then our API returns a Binding error which looks like the following.

HTTP Status Code: `400`

Response:
```json
{
	"status": 400,
	"message": "error",
	"data": {
		"error": "json: cannot unmarshal number into Go struct field {structName}.{propertyName} of type {typeOfProperty}"
	}
}
```

For example, consider an API `/ping`, which echoes the message which you send to it.

HTTP Method: `POST`

URL: `/ping`

Body:
```json
{
    "message": 1.0
}
```

Struct: 
```go
type PingRequest struct {
	Message string `json:"message"`
}
```

If the input is being bound to the `PingRequest` struct, then it will fail as the json body has an integer value for `message` key, while our struct has a `string` data-type for the `Message` property.

HTTP Status Code: `400`

Response:
```json
{
	"status": 400,
	"message": "error",
	"data": {
		"error": "json: cannot unmarshal number into Go struct field PingRequest.message of type string"
	}
}
```

## Validation Error

If the JSON which is sent in the body of the request, has different or missing keys, in comparison to the struct to which it is binding to, then our API returns a Validation error which looks like the following.

HTTP Status Code: `400`

Response:
```json
{
    "status": 400,
    "message": "failure",
    "data": {
        "error": "Key: '{structName}.{propertyName}' Error:Field validation for '{propertyName}' failed on the '{validationTag}' tag"
    }
}
```

For example, again consider the API `/ping`, which echoes the message which you send to it.

HTTP Method: `POST`

URL: `/ping`

Body:
```json
{
    "msg": "Hey there!"
}
```

Struct: 
```go
type PingRequest struct {
	Message string `json:"message" validate:"required"`
}
```

The validation for `PingRequest` struct will fail as the json key, value pair for `"message"` is missing.

HTTP Status Code: `400`

Response:
```json
{
    "status": 400,
    "message": "failure",
    "data": {
        "error": "Key: 'PingRequest.Message' Error:Field validation for 'Message' failed on the 'required' tag"
    }
}
```

There can be other types of validation errors and what type or error depends on the tags used.

## Database Errors

If there are no reecords found, or due to any other reason, the database throws an error, our api will return a Database error, which looks like the following.

HTTP Status Code: Depends on the cause.

Response:
```json
{
    "status": 200,
    "message": "failure",
    "data": {
        "error": "mongo: no documents in result"
    }
}
```
