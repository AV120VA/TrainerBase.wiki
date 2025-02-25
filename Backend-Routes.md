## Posts Routes

### Get All Posts

Returns all posts.

- **Require Authentication**: `false`

**Request:**

- **Method**: `GET`
- **Route Path**: `/api/posts`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:

  - Content-Type: application/json

Body:

```json
{
  "Posts": [
    {
      "id": 1,
      "title": "Look at this!",
      "content": "Wow I can't believe this",
      "likes": 56,
      "user_id": 1,
      "created_at": "2025-02-25T14:30:45.123456",
      "updated_at": "2025-02-25T14:30:45.123456"
    },
    {
      "id": 2,
      "title": "Look at this too!",
      "content": "Wow I can't believe this either",
      "likes": 56,
      "user_id": 1,
      "created_at": "2025-02-25T14:30:45.123456",
      "updated_at": "2025-02-25T14:30:45.123456"
    }
  ]
}
```

### Get all user's posts

Returns all the posts belonging to the user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/posts/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "title": "Look at this!",
          "content": "Wow I can't believe this",
          "likes": 56,
          "user_id": 1,
          "created_at": "2025-02-25T14:30:45.123456",
          "updated_at": "2025-02-25T14:30:45.123456"
        },
        {
          "id": 2,
          "title": "Look at this too!",
          "content": "Wow I can't believe this either",
          "likes": 56,
          "user_id": 1,
          "created_at": "2025-02-25T14:30:45.123456",
          "updated_at": "2025-02-25T14:30:45.123456"
        }
      ]
    }
    ```

### Create a Post

Creates and returns a new post.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/posts
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "New Post",
      "content": "This is a new post"
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "title": "New Post",
      "content": "This is a new post",
      "likes": 0,
      "user_id": 1,
      "created_at": "2025-02-25T14:30:45.123456",
      "updated_at": "2025-02-25T14:30:45.123456"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required"
      }
    }
    ```

### Edit a Post

Updates and returns an existing post.

- Require Authentication: true
- Require proper authorization: Post must belong to the current user
- Request

  - Method: PUT
  - URL: /api/posts/:postId
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "title": "Updated Post",
    "content": "This is updated!"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "title": "Updated Post",
      "content": "This is updated!",
      "likes": 0,
      "user_id": 1,
      "created_at": "2025-02-25T14:30:45.123456",
      "updated_at": "2025-02-25T14:30:45.123456"
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

### Delete a Post

Deletes an existing post.

- Require Authentication: true
- Require proper authorization: Post must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/posts/:postId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Post with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

## Comments Routes

### Get all comments for a post

Returns all the comments belonging to a post.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/comments/post/:postId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "content": "Wow so cool!",
          "user_id": 1,
          "post_id": 1,
          "created_at": "2025-02-25T14:30:45.123456",
          "updated_at": "2025-02-25T14:30:45.123456"
        },
        {
          "id": 2,
          "content": "Wow so amazing!",
          "user_id": 2,
          "post_id": 2,
          "created_at": "2025-02-25T14:30:45.123456",
          "updated_at": "2025-02-25T14:30:45.123456"
        }
      ]
    }
    ```

### Get all of a user's comments

Returns all the comments belonging to a user.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/comments/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "content": "Wow so cool!",
          "user_id": 1,
          "post_id": 1,
          "created_at": "2025-02-25T14:30:45.123456",
          "updated_at": "2025-02-25T14:30:45.123456"
        },
        {
          "id": 3,
          "content": "Wow so great!",
          "user_id": 2,
          "post_id": 2,
          "created_at": "2025-02-25T14:30:45.123456",
          "updated_at": "2025-02-25T14:30:45.123456"
        }
      ]
    }
    ```

### Create a Comment

Creates and returns a new comment.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/comments
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "content": "This is a new comment",
      "user_id": 1,
      "post_id": 1
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "content": "This is a new comment!",
      "user_id": 2,
      "post_id": 2,
      "created_at": "2025-02-25T14:30:45.123456",
      "updated_at": "2025-02-25T14:30:45.123456"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "content": "Content is required"
      }
    }
    ```

### Edit a Comment

Updates and returns an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request

  - Method: PUT
  - URL: /api/comments/:commentId
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "content": "This is updated!"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "content": "This is updated!",
      "user_id": 1,
      "post_id": 1,
      "created_at": "2025-02-25T14:30:45.123456",
      "updated_at": "2025-02-25T14:30:45.123456"
    }
    ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```

### Delete a Comment

Deletes an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/comments/:commentId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```
