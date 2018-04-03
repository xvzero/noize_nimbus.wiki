# NoizeNimbus Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "email1",
        password_digest: "password_digest",
        session_token: "session_token",
        profile_url: "noizenimbus.com/custom_url",
        profile_img_url: "profile_img_url1",
        age: 21,
        first_name: "",
        last_name: "",
        city: "",
        country: "",
        bio: "",
        tracks: [1,2],
        // *********bonus*********
        playlists: [1,2],
        reposts: [1,2],
        likes: [1,2],
        followers: [2,3],
        following: [2,3]
        // *********bonus*********
      },
      ...
    },
    tracks: {
      1: {
        id: 1,
        author_id: 1,
        title: "track1",
        genre: "edm",
        description: "i made this",
        track_img_url: "track_img_url",
        created_at: 20180401,
        // *********bonus*********
        tags: ["tag1", "tag2", "tag3"],
        reposts: [1,2,3]
        likes: [1,2,3],
        plays: 1
        // *********bonus*********
      }
      ...
    },
    comments: {
      1: {
        id: 1,
        author_id: 1,
        track_id: 1,
        created_at: 20180401,
        description: "comment"
        // *********bonus*********
        track_timestamp: 60
        // *********bonus*********
      }
      ...
    },
    // *********bonus*********
    playlists: {
      1: {
        id: 1,
        author_id: 1,
        title: "my_playlist",
        genre: "electronic",
        tags: ["tag1", "tag2", "tag3"],
        description: "it's lit",
        playlist_img_url: "playlist_img_url",
        created_at: 20180401,
        tracks: [1,2,3],
        reposts: [1,2,3],
        likes: [1,2,3]
      },
      ...
    },
    // *********bonus*********
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["incorrect username/password combination"],
    signup: ["email already taken"]
  },
  session: {
    currentUser: {
      id: 1,
      email: "email1"
    }
  }
}
```