```
{
  entities: {
    users: {
      id
    },
    posts: {
      id: {
        id,
        author,
        body,
        album,
        photos
      },...
    },
    comments: {
      id,
      author,
      body,
      album,
      photos
    },
    likes: {
      id,
      likable_type,
      likable_id,
    },
    photos: {
      id,
      owner,
      album
    },
    albums: {
      id,
      owner,
      photos
    }
  },
  ui: {
    loading
  }
  errors: {
    sign_in,
    forms: {
      post,
      comment
    }
  },
  session: {
    current_user
  }
}
```