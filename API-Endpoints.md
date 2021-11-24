# API Document Team - 13
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/authors```

Method: ```OPTIONS``` ```GET```

Description: Get the list of authors

Example:

```
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "df9b46d4-07cc-4c33-9568-3aa067fe214e",
            "displayName": "liuhao"
        },
        {
            "type": "author",
            "id": "b14b0826-a1b5-4459-96ed-86cf6c48a776",
            "displayName": "Xl"
        }   
    ]
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/```

Method:  ```GET``` 

Description: Get an author by  author’s ID

Example:

```
{
    "type": "author",
    "id": "df9b46d4-07cc-4c33-9568-3aa067fe214e",
    "displayName": "liuhao"
}
```
> 
Method:  ```POST``` 

Description: Update the author’s information by specific ID

Example:

```
{
    "type": "author",
    "id": "a8803dd1-f326-4c26-9747-b5509c47d2a9",
    "displayName": "ddd"
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/followers/```

Method:  ```GET``` 

Description: Get all followers of this author

Example:

```
{
    "type": "followers",
    "items": [
        {
            "type": "author",
            "id": "33fdc35e-dd31-4ee3-836f-3b498da4b2ed",
            "displayName": "hbr"
        }
    ]
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/followers/{uuid:follower_id}/```

Method:  ```GET``` 

Description: Get the profile of the specific follower of this author by the follower’s id

Example:

```
{
    "type": "author",
    "id": "33fdc35e-dd31-4ee3-836f-3b498da4b2ed",
    "displayName": "hbr"
}
```
> 
Method:  ```PUT``` 

Description: Add a follower by his/her id to the author

Example:

```
{
    "success": "Put successfully"
}
```

***

Method:  ```DELETE``` 

Description: Delete a follower of this author

Example:

```
{
    "success": "Delete successfully"
}
```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/follows/{uuid:follows_id}/```

Method:  ```POST``` 

Description: Let this author(author_id) follows the follower(follows_id)

Example:
```
{
    "type": "Follow",
    "summary": "Xl wants to follow hbr",
    "actor": {
        "type": "author",
        "id": "b14b0826-a1b5-4459-96ed-86cf6c48a776",
        "displayName": "Xl"
    },
    "object": {
        "type": "author",
        "id": "33fdc35e-dd31-4ee3-836f-3b498da4b2ed",
        "displayName": "hbr"
    }
}
```
***

URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/posts/```

Method:  ```POST``` 

Description: Let this author(author_id) follows the follower(follows_id)

Example:

```
{
    "type": "Follow",
    "summary": "Xl wants to follow hbr",
    "actor": {
        "type": "author",
        "id": "b14b0826-a1b5-4459-96ed-86cf6c48a776",
        "displayName": "Xl"
    },
    "object": {
        "type": "author",
        "id": "33fdc35e-dd31-4ee3-836f-3b498da4b2ed",
        "displayName": "hbr"
    }
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/{uuid:author_id}/posts/```

Method:  ```GET``` 

Description: Get all posts according to author id

Example:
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
            "id": "a8803dd1-f326-4c26-9747-b5509c47d2a9",
            "displayName": "aaa"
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

Example:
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
        "id": "a8803dd1-f326-4c26-9747-b5509c47d2a9",
        "displayName": "aaa"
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

Example:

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
        "id": "a8803dd1-f326-4c26-9747-b5509c47d2a9",
        "displayName": "ddd"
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

Example:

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
        "id": "a8803dd1-f326-4c26-9747-b5509c47d2a9",
        "displayName": "ddd"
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

Example:
```
{
    "success": "Delete successfully"
}
```

***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/posts/<uuid:post_id>/comments/```

Method:  ```GET``` 

Description: Get all comments of a post

Example:

```
[
    {
        "type": "comment",
        "author": {
            "type": "author",
            "id": "df9b46d4-07cc-4c33-9568-3aa067fe214e",
            "displayName": "liuhao"
        },
        "comment": "hello, aaa",
        "contentType": "PLAIN",
        "published": "2021-11-24T07:52:18.751616Z",
        "id": "f7da0a99-69f7-4b2c-a591-450f3f5fe2b7"
    }
]
```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/posts/<uuid:post_id>/likes/```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/inbox/```
***
URL: ```https://cmput404-team13-socialapp.herokuapp.com/api/author/<uuid:author_id>/likes/```
***