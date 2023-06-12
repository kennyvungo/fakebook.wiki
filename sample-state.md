```js

    const store =  {
        entities:{
            users:{
                4: {
                    id: 4,
                    name: "Kenny",
                    authored_posts: [1,3,4],
                    authored_comments: [2,1,3],
                    authored_likes: [3,5,6]
                    },
            },
            posts:{
                1:{
                    id: 1,
                    authorId: 4,
                    title: "Cats",
                    body: "I don't like cats"
                }
                3:{
                    id: 3,
                    authorId: 4,
                    title: "Dogs",
                    body: "I love dogs, they are my favorite animal"
                }
    
                4:{
                    id: 4,
                    authorId: 4,
                    title: "Monkeys",
                    body: "I also love monkeys"
                }
            },
            postLikes:{ 
                    1:{
                    id: 1,
                    userId: 2,
                    postId: 4
                    }
            }
            comments:{
                2:{
                    id: 2,
                    authorId: 4,
                    body: "LOL"
                }
                1:{
                    id: 1,
                    authorId: 4,
                    body: "that's hilarious"
                }
    
                3:{
                    id: 3,
                    authorId: 4,
                    body: "me too"
                }
            },
            commentLikes:{ 
                1:{
                id: 1,
                userId: 6,
                commentId: 3
                }
            },
            likes:{
                3:{
                    id: 3,
                    userId: 4
                }
                5:{
                    id: 5,
                    userId: 4
                }

                6:{
                    id: 6,
                    userId: 4
                }
            },
        },
    
        session: {
            currentUserId: 1
        },
        ui:{
            modalOpen: true
        },
        errors:{
            userErrors: ["Incorrect username/password"],
            sessionErrors: ["You must be logged in first"],
            postErrors: ["Body is empty"]
        }
    
}

```