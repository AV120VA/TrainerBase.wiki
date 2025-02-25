# Redux State

```javascript

store: {
    users: {
        1: {
            id: 1,
            first_name: 'Demo',
            last_name: 'Lition',
            username: 'Demo',
            email: 'demo@aa.io'
        }
    },
    posts: {
        allPosts: {
            1: {
                id: 1,
                title: 'Wow I cant believe this!',
                content: 'Wow so cool man!',
                likes: 88,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            },
            2: {
                id: 12,
                title: 'Wow I cant believe this!',
                content: 'Wow so cool man!',
                likes: 28,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            }
        },
        userPosts: {
            1: {
                id: 1,
                title: 'Wow I cant believe this!',
                content: 'Wow so cool man!',
                likes: 88,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            },
            2: {
                id: 12,
                title: 'Wow I cant believe this!',
                content: 'Wow so cool man!',
                likes: 28,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            }
        }
    },
    comments: {
        postComments: {
            1: {
                id: 1,
                content: 'This is a cool dog',
                user_id: 1,
                post_id: 1,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            },
            2: {
                id: 2,
                content: 'This is a cool cat',
                user_id: 2,
                post_id: 2,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            }
        },
        userComments: {
            1: {
                id: 1,
                content: 'This is a cool dog',
                user_id: 1,
                post_id: 1,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            },
            2: {
                id: 2,
                content: 'This is a cool cat',
                user_id: 2,
                post_id: 2,
                created_at: "2025-02-25T14:30:45.123456",
                updated_at: "2025-02-25T14:30:45.123456"
            }
        }
    }
}

```
