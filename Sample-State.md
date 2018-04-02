# NoizeNimbus Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "email1",
        password_digest:
        profile_url: "noizenimbus.com/custom_url"
        profile_img_url: "profile_img_url1",
        first_name: "",
        last_name: "",
        city: "",
        country: "",
        bio: "",
        tracks: [1,2],
        playlists: [1,2],
        posts: [1,2],
        likes: [1,2],
        followers: [2,3],
        following: [2,3]
      },
      ...
    },
    tracks: {
      1: {
        id: 1,
        title: "track1",
        genre: "edm",
        tags: ["tag1", "tag2", "tag3"],
        description: "i made this",
        song_img_url: "song_img_url",
        date_created: 20180401,
        likes: 1,
        plays: 1
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 1,
        track_id: 1,
        date_created: 20180401,
        song_time_stamp: 60,
        description: "comment"
      }
      ...
    },
    playlists: {
      1: {
        id: 1,
        author_id: 1,
        tracks: [1,2,3],
        likes: 
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["incorrect username/password combination"],
    signup: ["email already taken"],
  },
  session: {
    id: 1,
    email: "email1"
  }
```