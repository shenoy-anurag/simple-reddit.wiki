## Overview:
The Simple-Reddit API is based on REST. In general, Simple-Reddit API uses standard HTTP methods and response codes, and accepts JSON request bodies and returns JSON responses. Our API has predictable resource-oriented URLs, and a standard response structure.

We have used the [Gin](https://github.com/gin-gonic/gin) Go Web-Framework to write the APIs and create the web-server.

We use [JWT](https://jwt.io/introduction) for authentication of users and [bcrypt](https://en.wikipedia.org/wiki/Bcrypt) to safely store passwords.

## Standard Response Structure:
Every API endpoint's response has these fields:
* `"status"` - HTTP Status Codes (such as 200 OK, 201 Created, 404 Not Found etc)
* `"message"` - Which can take the values of `"success"` , `"failure"` , `"error"`
* `"data"` - For all the data and error messages.
