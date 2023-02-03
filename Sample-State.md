```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "Cat pic"
        img: AWS Amazon s3 Cloud Services,
        authorId: 1,
      },
      2: {
        id: 2,
        title: "Dog pic"
        img: AWS Amazon s3 Cloud Services,
        authorId: 56,
      },
      3: {
        id: 3,
        title: "Frog pic"
        img: AWS Amazon s3 Cloud Services,
        authorId: 56,
      }
    },
    users: {
      1: {
        id: 1,
        username: "user1",       
      },
      2: {
        id: 56,
        username: "user2",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 1,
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
    postForm: ["Image url cannot be blank"],
  },
  session: { currentUserId: 1 }
}

```