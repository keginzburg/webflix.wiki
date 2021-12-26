```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "cinekyle@gmail.com",
        profileIds: [1, 2]
      }
    },
    profiles: {
      1: {
        id: 1,
        name: "Kyle",   
        avatar: "Chicken",
        userId: 1
      },
      2: {
        id: 2,
        name: "Ash",
        avatar: "Alien",
        userId: 1
      }
    },
    videos: {
      1: {
        id: 1,
        title: "Don't Look Up",
        description: "Two low-level astronomers must go on a giant media tour to warn mankind of an approaching 
        comet that will destroy planet Earth.",
        year: 2021,
        runtime: 138,
        genre: "comedies"
      }
    },
    likes: {
        1: {
           id: 1, 
           profileId: 1,
           videoId: 1
        }
    },
    mylists: {
        1: {
           id: 1,
           profileId: 1,
           videoId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    profile: ["Profile name cannot be blank"],
  },
  session: {
     currentUserId: 1,
     currentProfileId: 1
  }
}
```