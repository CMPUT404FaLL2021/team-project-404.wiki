# API Document Team - 13

## Swagger docs

https://cmput404-team13-socialapp.herokuapp.com/swagger/

Some endpoints are duplicated to allow trailing slashes to be handled, also there are some internal endpoints reflected there, this is more of a quick reference that can be used with the example below being more official

## API details Documentation

URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/authors```

Method:  ```GET```

Description: Get the list of authors and information of Authors

Example Response:

```
{
  "type": "authors",
  "items": [
    {
      "type": "author",
      "id": "f24cb837-9eb6-4b31-add5-325f5dec96f9",
      "displayName": "team11",
      "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/f24cb837-9eb6-4b31-add5-325f5dec96f9",
      "host": "http://cmput404-team13-socialapp.herokuapp.com",
      "github": "",
      "avatar": null
    },
    {
      "type": "author",
      "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
      "displayName": "zack",
      "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
      "host": "http://cmput404-team13-socialapp.herokuapp.com",
      "github": "",
      "avatar": null
    }
  ]
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/```

Method:  ```GET``` 

Description: Get an author by  author’s ID

Example Response:

```
{
  "type": "author",
  "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
  "displayName": "zack",
  "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
  "host": "http://cmput404-team13-socialapp.herokuapp.com",
  "github": "",
  "avatar": null
}
```
> 
Method:  ```POST``` 

Description: Update the author’s information by specific ID

Example Response:

```
{
  "type": "author",
  "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
  "displayName": "zack",
  "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
  "host": "http://cmput404-team13-socialapp.herokuapp.com",
  "github": "",
  "avatar": null
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/followers/```

Method:  ```GET``` 

Description: Get all followers of this author
```author_id: author in our server```

Example Response:

```
{
    "type": "followers",
    "items": [
        {
  
          "type": "author",
          "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
          "displayName": "zack",
          "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
          "host": "http://cmput404-team13-socialapp.herokuapp.com",
          "github": "",
          "avatar": null

        }
    ]
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/followers/{uuid:follower_id}/```

Method:  ```GET``` 

Description: Get the profile of the specific follower of this author by the follower’s id
```author_id: author in our server```
```follower_id: author in our server or remote server```

Example Response:

```
{
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
}
```
> 
Method:  ```PUT``` 

Description: Add a follower by his/her id to the author
```author_id: author in our server```
```follower_id: author from remote server```

Example Response:

```
{
    "success": "Put successfully"
}
```

***

Method:  ```DELETE``` 

Description: Delete a follower of this author 
```author_id: author in our server```
```follower_id: author from remote server```

Example Response:

```
{
    "success": "Delete successfully"
}
```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/follows/{uuid:follows_id}/```

Method:  ```POST``` 

Description: Let this author(author_id) send friend request to the author being followed (follows_id)
```author_id: author from remote server```
```follows_id: author in our server```

Example Response:
```
{
    "type": "Follow",
    "summary": "Xl wants to follow hbr",
    "actor": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    },
    "object": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    }
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/posts/```

Method:  ```GET``` 

Description: Get all posts according to author id

Example Response:
```
[
    {
        "type": "post",
        "title": "test1",
        "id": "f51d7226-3c87-4c66-a014-6c176c8a1ba1",
        "description": "this is a test",
        "contentType": "PLAIN",
        "content": "???",
        "author": {
             "type": "author",
             "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
             "displayName": "zack",
             "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
             "host": "http://cmput404-team13-socialapp.herokuapp.com",
             "github": "",
             "avatar": null
        },
        "count": 0,
        "comment": [],
        "published": "2021-11-23T11:16:25.778671Z",
        "visibility": "PUBLIC",
        "unlisted": false
    }
]
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/posts/<uuid:post_id>/```

Method:  ```GET``` 

Description: Get the specific post of an author

Example Response:
```
{
    "type": "post",
    "title": "test1",
    "id": "f51d7226-3c87-4c66-a014-6c176c8a1ba1",
    "description": "this is a test",
    "contentType": "PLAIN",
    "content": "???",
    "author": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    },
    "count": 0,
    "comment": [],
    "published": "2021-11-23T11:16:25.778671Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```
> 
Method:  ```POST``` 

Description: Update the information of a post by post id

Example Response:

```
{
    "type": "post",
    "title": "test1",
    "id": "f51d7226-3c87-4c66-a014-6c176c8a1ba1",
    "description": "this is a test",
    "contentType": "PLAIN",
    "content": "test post method",
    "author": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    },
    "count": 1,
    "comment": [],
    "published": "2021-11-23T11:16:25Z",
    "visibility": "PUBLIC",
    "unlisted": false,
    "success": "Updated Successfully"
} 

```
> 
Method:  ```PUT``` 

Description: Create a new post and its post id equal to the post id in URL

Example Response:

```
{
    "type": "post",
    "title": "test1",
    "id": "f51d7226-3c87-4c66-a014-6c176c8a1ba2",
    "description": "this is an another test",
    "contentType": "PLAIN",
    "content": "test put method",
    "author": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    },
    "count": 1,
    "comment": [],
    "published": "2021-11-23T11:16:25Z",
    "visibility": "PUBLIC",
    "unlisted": false,
    "success": "Updated Successfully"
}
```
> 
Method:  ```DELETE``` 

Description: Delete an existing post by post id

Example Response:
```
{
    "success": "Delete successfully"
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/posts/<uuid:post_id>/comments/```

Method:  ```GET``` 

Description: Get all comments of a post

Example Response:

```
[
    {
        "type": "comment",
        "author": {
             "type": "author",
             "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
             "displayName": "zack",
             "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
             "host": "http://cmput404-team13-socialapp.herokuapp.com",
             "github": "",
             "avatar": null
        },
        "comment": "hello, aaa",
        "contentType": "PLAIN",
        "published": "2021-11-24T07:52:18.751616Z",
        "id": "f7da0a99-69f7-4b2c-a591-450f3f5fe2b7"
    }
]
```

Method: ```POST```

Description: Create a comment of the post which belongs to this author

Example Response:

```
{
        "type": "comment",
        "author": {
            "type": "author",
            "id": "5146cdff-6246-4894-ae0f-6d76e91b5f4b",
            "displayName": "123",
            "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/5146cdff-6246-4894-ae0f-6d76e91b5f4b",
            "host": "http://cmput404-team13-socialapp.herokuapp.com",
            "github": "",
            "avatar": null
        },
        "comment": "POST test",
        "contentType": "PLAIN",
        "published": "2021-11-25T20:16:09.854095Z",
        "id": "f6da850a-fe82-423d-b75a-e7fcd93015eb"
        "success": "Updated Successfully"
}
```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/posts/<uuid:post_id>/likes/```

Method: ```GET```

Description: Get which author likes this post

Example Response:

```
[
    {
        "summary": "zack likes your post.",
        "type": "Like",
        "author": {
             "type": "author",
             "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
             "displayName": "zack",
             "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
             "host": "http://cmput404-team13-socialapp.herokuapp.com",
             "github": "",
             "avatar": null
        },
        "object": "df53d3ec-7bad-4017-8dd7-d7137cecd29d"
    }
]
```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/likes/```

Method: ```GET```

Description: Get what the author liked

Example Response:

```
[
    {
        "type": "post",
        "title": "Test Post",
        "id": "df53d3ec-7bad-4017-8dd7-d7137cecd29d",
        "description": "This is a test",
        "contentType": "PLAIN",
        "content": "test4test",
        "author": {
             "type": "author",
             "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
             "displayName": "zack",
             "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
             "host": "http://cmput404-team13-socialapp.herokuapp.com",
             "github": "",
             "avatar": null
        },
        "count": 0,
        "comment": [],
        "published": "2021-11-24T14:51:56.330450Z",
        "visibility": "PUBLIC",
        "unlisted": false
    }
]
```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/inbox/```

Method: ```GET```

Description: Get information from Inbox

Example Response:

```
{
    "type": "inbox",
    "author": "8bd63e05-7d89-4157-aa6f-7017108c953b",
    "items": [
        {
            "type": "post",
            "title": "test inbox",
            "id": "42f4daad-4bbd-4de4-9435-84556a85c940",
            "description": "no",
            "contentType": "PLAIN",
            "content": "????",
            "author": {
                  "type": "author",
                  "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
                  "displayName": "zack",
                  "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
                  "host": "http://cmput404-team13-socialapp.herokuapp.com",
                  "github": "",
                  "avatar": null
            },
            "count": 0,
            "comment": [],
            "published": "2021-11-24T15:22:19.731052Z",
            "visibility": "FRIENDS",
            "unlisted": false
        }
    ]
}
```

Method: ```DELETE```

Description: Delete all the inbox messages of this author

Example Response: 

```
{
    "message": "Deleted"
}
```

Method: ```POST```

Description: Add post/like/friend request message in this author's inbox

Example Response:

```
{
            "type": "post",
            "title": "test inbox",
            "id": "42f4daad-4bbd-4de4-9435-84556a85c940",
            "description": "no",
            "contentType": "PLAIN",
            "content": "????",
            "author": {
                  "type": "author",
                  "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
                  "displayName": "zack",
                  "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
                  "host": "http://cmput404-team13-socialapp.herokuapp.com",
                  "github": "",
                  "avatar": null
            },
            "count": 0,
            "comment": [],
            "published": "2021-11-24T15:22:19.731052Z",
            "visibility": "FRIENDS",
            "unlisted": false
            "message": "success"
        }
```
```
{
        "summary": "zack likes your post.",
        "type": "like",
        "author": {
             "type": "author",
             "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
             "displayName": "zack",
             "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
             "host": "http://cmput404-team13-socialapp.herokuapp.com",
             "github": "",
             "avatar": null
        },
        "object": "df53d3ec-7bad-4017-8dd7-d7137cecd29d"
        "message": "success"
}
```
```
{
    "type": "follow",
    "summary": "Xl wants to follow hbr",
    "actor": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    },
    "object": {
        "type": "author",
        "id": "b5359bf3-3001-486a-b873-975a12d9a2da",
        "displayName": "zack",
        "url": "http://cmput404-team13-socialapp.herokuapp.com/api/author/b5359bf3-3001-486a-b873-975a12d9a2da",
        "host": "http://cmput404-team13-socialapp.herokuapp.com",
        "github": "",
        "avatar": null
    }
    "message": "success"
}
```
***