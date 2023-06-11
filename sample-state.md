```js
{
const store =  {
    entities:{
        users:{
            4: {
                id: 4,
                name: "Kenny",
                authored_posts: [1,3,4]
                },
        },
        posts:{
            1:{
                id: 1,
                author_id: 4,
                title: "Cats",
                body: "I don't like cats"
            }
            3:{
                id: 3,
                author_id: 4,
                title: "Dogs",
                body: "I love dogs, they are my favorite animal"
            }

            4:{
                id: 4,
                author_id: 4,
                title: "Monkeys",
                body: "I also love monkeys"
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
        userErrors: [],
        sessionErrors: [],
        postErrors: []
    }

}

```