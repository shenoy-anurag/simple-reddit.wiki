# Backend

## Users & Profiles

### Signup API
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

### Login API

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

### Get Profile

HTTP Method: `POST`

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
### Edit Profile

HTTP Method: `PATCH`

URL: `/profile/`

Body:
```json
{
    "firstname": "John",
    "lastname": "Dough",
    "email": "johnny.boy@ufl.edu",
    "username": "jonnyboy123"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "Updated": {
            "MatchedCount": 1,
            "ModifiedCount": 1,
            "UpsertedCount": 0,
            "UpsertedID": null
        }
    }
}
```

### Delete Profile

HTTP Method: `POST`

URL: `/profile/delete`

Body:
```json
{
    "username": "killed",
    "password": "password123"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "deletedProfile": {
            "DeletedCount": 1
        },
        "deletedSaved": {
            "DeletedCount": 1
        },
        "deletedUser": {
            "DeletedCount": 1
        },
        "updated_posts": {
            "MatchedCount": 0,
            "ModifiedCount": 0,
            "UpsertedCount": 0,
            "UpsertedID": null
        },
        "username": "killed"
    }
}
```

HTTP Method: `POST`

URL: `/profile/getsavedposts`

Request Body:
```json
{
    "username": "newstart",
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "saved_posts": [
            {
                "ID": "62203092173468c1de0dc9e7",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a beta post!!",
                "Upvotes": 1,
                "Downvotes": 1,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:05.89Z"
            },
            {
                "ID": "6220309d173468c1de0dc9e8",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a beta post!!",
                "Upvotes": 1,
                "Downvotes": 1,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:05.89Z"
            },
            {
                "ID": "622030a2173468c1de0dc9e9",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a omega post!!",
                "Upvotes": 1,
                "Downvotes": 0,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:10.402Z"
            },
            {
                "ID": "622031364d66af313d24b424",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a beta post!!",
                "Upvotes": 1,
                "Downvotes": 1,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:05.89Z"
            },
            {
                "ID": "622031474d66af313d24b425",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a omega post!!",
                "Upvotes": 1,
                "Downvotes": 0,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:10.402Z"
            },
            {
                "ID": "622031474d66af313d24b465",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a omega post!!",
                "Upvotes": 1,
                "Downvotes": 0,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:10.402Z"
            }
        ]
    }
}
```

## Communities
### Create Community (Create Subreddit)

HTTP Method: `POST`

URL: `/community/create`

Body:
```json
{
    "username": "albert",
    "name": "soiology",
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
        "community_name": "soiology",
        "created": {
            "InsertedID": "62567e37cf6eb9c361a175ea"
        }
    }
}
```

### Check Community exists

HTTP Method: `POST`

URL: `/community/check-name`

Body:
```json
{
     "name": "Automobiles"
}
```

HTTP Status Code: `201`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "communityAlreadyExists": true
    }
}
```

### Get Community Details

HTTP Method: `POST`

URL: `/community`

Body:
```json
{
    "name":"Automobiles",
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
            "_id": "6252415034f27cddf5eed238",
            "name": "Automobiles",
            "description": "Cars",
            "subscriber_count": 0,
            "created_at": "2022-04-10T02:30:40.756Z"
        }
    }
}
```

### Get Communities created by a user

HTTP Method: `POST`

URL: `/community`

Body:
```json
{
    "name":"albert",
    "isuser":true
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "communitites": [
            {
                "_id": "622034f897a3bc4ddc6333cd",
                "name": "maths",
                "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research.",
                "subscriber_count": 0,
                "created_at": "2022-03-03T03:24:40.546Z"
            },
            {
                "_id": "6222920c8d23ca452a704b5d",
                "name": "philosphy",
                "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research.",
                "subscriber_count": 0,
                "created_at": "2022-03-04T22:26:20.909Z"
            },
            {
                "_id": "6222f0d05e5d989234d589fd",
                "name": "statistics",
                "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research.",
                "subscriber_count": 0,
                "created_at": "2022-03-05T05:10:40.005Z"
            },
            {
                "_id": "624730de212504780a388aad",
                "name": "tech",
                "description": "test community        ",
                "subscriber_count": 0,
                "created_at": "2022-04-01T17:05:34.348Z"
            },
            {
                "_id": "62567e37cf6eb9c361a175ea",
                "name": "soiology",
                "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research.",
                "subscriber_count": 0,
                "created_at": "2022-04-13T07:39:35.46Z"
            }
        ]
    }
}
```

### Get All Communities
HTTP Method: `GET`

URL: `/community/all`

Example URL: `/community/all?p=1&per_page=25`

Params:
```json
{
    "p": 1,
    "per_page": 25
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "communities": [
            {
                "_id": "622034f897a3bc4ddc6333cd",
                "name": "maths",
                "description": "This community is a place to share and discuss new scientific research related to mathematics. Find and submit new publications and popular science coverage of current research.",
                "subscriber_count": 0,
                "created_at": "2022-03-03T03:24:40.546Z"
            }
        ],
        "num_communities": 1
    }
}
```

### Edit Community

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

### Delete Community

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

### Get subscribers for a Community

HTTP Method: `POST`

URL: `/community/subscribers`

Body:
```json
{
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
        "community_subscribers": [
            {
                "ID": "6221aede166f9af20221409d",
                "firstname": "Johnny",
                "lastname": "Dough",
                "email": "john.doe@ufl.edu",
                "username": "jonnyboy123",
                "password": "$2a$10$ihEoWpkC1qAz2440xZegqeWBN3zrA8etvKrrnc8QL4/IkwqnPfHHW",
                "subcriptions": [
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa"
                ],
                "Joined": "2022-03-04T06:17:02.673Z"
            },
            {
                "ID": "6221aede166f9af20221409d",
                "firstname": "Johnny",
                "lastname": "Dough",
                "email": "john.doe@ufl.edu",
                "username": "jonnyboy123",
                "password": "$2a$10$ihEoWpkC1qAz2440xZegqeWBN3zrA8etvKrrnc8QL4/IkwqnPfHHW",
                "subcriptions": [
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa"
                ],
                "Joined": "2022-03-04T06:17:02.673Z"
            },
            {
                "ID": "6221aede166f9af20221409d",
                "firstname": "Johnny",
                "lastname": "Dough",
                "email": "john.doe@ufl.edu",
                "username": "jonnyboy123",
                "password": "$2a$10$ihEoWpkC1qAz2440xZegqeWBN3zrA8etvKrrnc8QL4/IkwqnPfHHW",
                "subcriptions": [
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e263ba363a3aa"
                ],
                "Joined": "2022-03-04T06:17:02.673Z"
            },
            {
                "ID": "6221aede166f9af20221409d",
                "firstname": "Johnny",
                "lastname": "Dough",
                "email": "john.doe@ufl.edu",
                "username": "jonnyboy123",
                "password": "$2a$10$ihEoWpkC1qAz2440xZegqeWBN3zrA8etvKrrnc8QL4/IkwqnPfHHW",
                "subcriptions": [
                    "6247cdb1139e263ba363a3aa",
                    "6247cdb1139e2t3bffr3a367",
                    "6247cdb1139e2d3ba363adr3",
                    "6247cdb1139e2q3bas63a3qa",
                    "6247cdb1139e263ta363a3ra"
                ],
                "Joined": "2022-03-04T06:17:02.673Z"
            }
        ]
    }
}
```

## Posts
### Create Post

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

### Get All Posts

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

### Edit Post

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

### Delete Post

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

## Comments

### Create Comment

HTTP Method: `POST`

URL: `/comment`

Body:
```json
{
    "username": "albert",
    "post_id": "62203092173468c1de0dc9e7",
    "parent_id": null,
    "body": "My first comment"
}
```

HTTP Status Code: `201`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "created": {
            "InsertedID": "6247835d1397ba098f3591da"
        }
    }
}
```

### Get Comment

HTTP Method: `GET`

URL: `/comment`

Query Params:
```json
{
    "post_id": "62203092173468c1de0dc9e7"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "comments": [
            {
                "_id": "6247835d1397ba098f3591da",
                "username": "albert",
                "post_id": "62203092173468c1de0dc9e7",
                "parent_id": "000000000000000000000000",
                "body": "My first comment",
                "upvotes": 0,
                "downvotes": 0,
                "total_votes": 0,
                "is_root": true,
                "is_votable": true,
                "is_deleted": false,
                "created_at": "2022-04-01T22:57:33.138Z",
                "deleted_at": "0001-01-01T00:00:00Z"
            },
            {
                "_id": "624783a71397ba098f3591db",
                "username": "albert",
                "post_id": "62203092173468c1de0dc9e7",
                "parent_id": "6247835d1397ba098f3591da",
                "body": "My second comment",
                "upvotes": 0,
                "downvotes": 0,
                "total_votes": 0,
                "is_root": false,
                "is_votable": true,
                "is_deleted": false,
                "created_at": "2022-04-01T22:58:47.43Z",
                "deleted_at": "0001-01-01T00:00:00Z"
            }
        ]
    }
}
```

## Feed & Home

### Feed/Homepage Latest/Hot

HTTP Method: `POST`

URL: `/home`

Request Body:
```json
{
    "pagenumber": 1,
    "numberofposts": 3,
    "mode": "latest" // can be either "latest" or "hot"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "posts": [
            {
                "_id": "624280fc3cf51b3e5a3b34f9",
                "title": "delta post!!",
                "body": "this really an delta post!!",
                "upvotes": 1,
                "downvotes": 0,
                "created_at": "2022-03-29T03:46:04.747Z"
            },
            {
                "_id": "62427a11934a5a17ec29fc67",
                "title": "zeta post!!",
                "body": "this really an zeta post!!",
                "upvotes": 1,
                "downvotes": 0,
                "created_at": "2022-03-29T03:16:33.821Z"
            }
        ]
    }
}
```

### Vote Comment

HTTP Method: `POST`

URL: `/comment/vote`

Body:
```json
{
    "username": "albert",
    "comment_id": "6247835d1397ba098f3591da",
    "vote": "upvote" // either upvote or downvote
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 200,
    "message": "success",
    "data": {
        "result": "voted"
    }
}
```

### Delete Comment

HTTP Method: `DELETE`

URL: `/comment`

Query Params:
```json
{
    "comment_id": "6247b8aa82d7be65e7a2b01d"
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
            "MatchedCount": 1,
            "ModifiedCount": 1,
            "UpsertedCount": 0,
            "UpsertedID": null
        }
    }
}
```

## Saved Items

### Update Saved Posts

HTTP Method: `POST`

URL: `/profile/savedposts`

Request Body:
```json
{
    "username": "beginner",
    "post_id" : "622030a2173468c1de0dc9e9"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "Updated": {
            "MatchedCount": 1,
            "ModifiedCount": 1,
            "UpsertedCount": 0,
            "UpsertedID": null
        }
    }
}
```

### Update Saved Comments

HTTP Method: `POST`

URL: `/profile/savedcomments`

Request Body:
```json
{
    "username": "newstart",
    "comment_id" : "6247c6d1e9fc8bd15527345e"
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "Updated": {
            "MatchedCount": 1,
            "ModifiedCount": 1,
            "UpsertedCount": 0,
            "UpsertedID": null
        }
    }
}
```

### Get Saved Comments

HTTP Method: `POST`

URL: `/profile/getsavedcomments`

Request Body:
```json
{
    "username": "newstart",
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "saved_comments": [
            {
                "ID": "6247cb2ee9fc8bd155273463",
                "UserName": "albert",
                "PostId": "62203092173468c1de0dc9e7",
                "ParentId": "6247cb16e9fc8bd155273462",
                "Body": "My second comment",
                "Upvotes": 0,
                "Downvotes": 0,
                "TotalVotes": 0,
                "IsRoot": false,
                "IsVotable": true,
                "IsDeleted": false,
                "CreatedAt": "2022-04-02T04:03:58.153Z",
                "DeletedAt": "0001-01-01T00:00:00Z"
            },
            {
                "ID": "6247c6d1e9fc8bd15527345e",
                "UserName": "albert",
                "PostId": "62203092173468c1de0dc9e7",
                "ParentId": "000000000000000000000000",
                "Body": "My first comment",
                "Upvotes": 0,
                "Downvotes": 0,
                "TotalVotes": 0,
                "IsRoot": true,
                "IsVotable": true,
                "IsDeleted": false,
                "CreatedAt": "2022-04-02T03:45:21.445Z",
                "DeletedAt": "0001-01-01T00:00:00Z"
            }
        ]
    }
}
```

### Get Saved Posts

HTTP Method: `POST`

URL: `/profile/getsavedposts`

Request Body:
```json
{
    "username": "newstart",
}
```

HTTP Status Code: `200`

Response:
```json
{
    "status": 201,
    "message": "success",
    "data": {
        "saved_posts": [
            {
                "ID": "62203092173468c1de0dc9e7",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a beta post!!",
                "Upvotes": 1,
                "Downvotes": 1,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:05.89Z"
            },
            {
                "ID": "6220309d173468c1de0dc9e8",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a beta post!!",
                "Upvotes": 1,
                "Downvotes": 1,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:05.89Z"
            },
            {
                "ID": "622030a2173468c1de0dc9e9",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a omega post!!",
                "Upvotes": 1,
                "Downvotes": 0,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:10.402Z"
            },
            {
                "ID": "622031364d66af313d24b424",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a beta post!!",
                "Upvotes": 1,
                "Downvotes": 1,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:05.89Z"
            },
            {
                "ID": "622031474d66af313d24b425",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a omega post!!",
                "Upvotes": 1,
                "Downvotes": 0,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:10.402Z"
            },
            {
                "ID": "622031474d66af313d24b465",
                "CommunityID": "622034f897a3bc4ddc6333cd",
                "UserName": "deleted-user",
                "Title": "beta post",
                "Body": "this really a omega post!!",
                "Upvotes": 1,
                "Downvotes": 0,
                "Ranking": 0,
                "CreatedAt": "2022-03-03T03:06:10.402Z"
            }
        ]
    }
}
```
