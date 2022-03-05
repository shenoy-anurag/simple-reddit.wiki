# Backend
## Signup API
HTTP Method: `POST`

URL: `/users/signup`

Body:
```json 
{
    "email": "john.doe@ufl.edu",
    "username": "jonnyboy1123",
    "password": "password123",
    "firstname": "Johnny",
    "lastname":"Dough"
}
```

Response: 
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "data": {
            "InsertedID": "6222f0a55e5d989234d589fc"
        }
    }
}
```

## Login API

HTTP Method: `POST`

URL: `/users/loginuser`

Body:
```json
{
    "username": "albert",
    "password": "special-relativity"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoiYWxiZXJ0IiwiZXhwIjoxNjQ2NjE4ODExLCJpYXQiOjE2NDY0NDYwMTEsImlzcyI6IkFkbWluIn0.2-W7fy0N_0G6rLnBRmv158pAZWBvnPgIvz7jFAVyvGs",
        "user": {
            "email": "einsteinalbert@ufl.edu",
            "username": "albert",
            "Joined": "2022-01-21T04:41:56.616Z"
        }
    }
}
```

## Get Profile

HTTP Method: `GET`

URL: `/profile`

Body:
```json
{
    "username": "jonnyboy1123"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "posts": {
            "firstname": "Johnny",
            "lastname": "Dough",
            "email": "john.doe@ufl.edu",
            "username": "jonnyboy1123",
            "karma": 0,
            "joined": "2022-03-05T05:09:57.269Z"
        }
    }
}
```

## Create Community (Create Subreddit)

HTTP Method: `POST`

URL: `/community/`

Body:
```json
{
    "username": "albert",
    "name": "statistics",
    "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research."
}
```

HTTP Status Code: `201`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "community_name": "statistics",
        "created": {
            "InsertedID": "6222f0d05e5d989234d589fd"
        }
    }
}
```

## Get Community (Get Subreddit details)

HTTP Method: `GET`

URL: `/community/:name`

Example URL: `/community/maths`

Body:
```json
{
    "isuser":false
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "community": {
            "_id": "622034f897a3bc4ddc6333cd",
            "name": "maths",
            "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research.",
            "subscriber_count": 0,
            "created_at": "2022-03-03T03:24:40.546Z"
        }
    }
}
```

## Edit Community

HTTP Method: `PATCH`

URL: `/community`

Body:
```json
{
    "name": "sociology",
    "description": "The description is changed."
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "updated": {
            "MatchedCount": 1,
            "ModifiedCount": 1,
            "UpsertedCount": 0,
            "UpsertedID": null
        },
        "community_name": "sociology"
    }
}
```

## Delete Community

HTTP Method: `DELETE`

URL: `/community`

Body:
```json
{
    "username": "albert",
    "name": "science"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "community_name": "science",
        "deleted": {
            "DeletedCount": 1
        }
    }
}
```

## Create Post

HTTP Method: `POST`

URL: `/post`

Body:
```json
{
    "username": "johndoe",
	"community_id": "622034f897a3bc4ddc6333cd",
	"title" : "alpha post!!",
    "body" : "this really an alpha post!!"
}
```

HTTP Status Code: `201`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "data": {
            "InsertedID": "6222f34c89db1660936da40c"
        }
    }
}
```

## Get All Posts

HTTP Method: `GET`

URL: `/home`

Body: `null`

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "posts": [
            {
                "_id": "62214671a6c46a7c5cd7a022",
                "title": "phi post",
                "body": "this really a post!!",
                "upvotes": 1,
                "downvotes": 0,
                "created_at": "2022-03-03T22:51:29.045Z"
            },
            {
                "_id": "6220309d173468c1de0dc9e8",
                "title": "beta post",
                "body": "this really a beta post!!",
                "upvotes": 1,
                "downvotes": 0,
                "created_at": "2022-03-03T03:06:05.89Z"
            },
            {
                "_id": "622031474d66af313d24b425",
                "title": "gamma post",
                "body": "this really a post!!",
                "upvotes": 1,
                "downvotes": 0,
                "created_at": "2022-03-03T03:08:55.096Z"
            },
            {
                "_id": "6221b29a867a982137b08b33",
                "title": "alpha post!!",
                "body": "this really an alpha post!!",
                "upvotes": 1,
                "downvotes": 0,
                "created_at": "2022-03-04T06:32:58.043Z"
            }
        ]
    }
}
```

## Edit Post

HTTP Method: `PATCH`

URL: `/post`

Body:
```json
{
    "id": "622180f7c60d1b27017d77e9",
    "username": "johndoe",
    "title": "this is changed",
    "body": "lubba lubba dub dub"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "updated": {
            "MatchedCount": 1,
            "ModifiedCount": 1,
            "UpsertedCount": 0,
            "UpsertedID": null
        }
    }
}
```

## Delete Post

HTTP Method: `DELETE`

URL: `/post`

Body:
```json
{
    "id": "622180abc60d1b27017d77e8",
    "username": "johndoe"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "deleted": {
            "DeletedCount": 1
        }
    }
}
```
