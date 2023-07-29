```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "How to use flex?",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "Which data types are used in RoR?",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "How to access Class Components in React?",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "aA_user",
        imgUrl: null       
      },
      25: {
        id: 25,
        username: "jferrertorres",
        imgUrl: null
      }
    },
    votes: {
        1: {
           id: 1, 
           userId: 2,
           postId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```