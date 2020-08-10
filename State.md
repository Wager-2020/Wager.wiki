```
{
  entities: {
    users: {
      id: {
        id,
        handle,
        email,
      },...
    },
    messages: {
      id: {
        id,
        author,
        body,
      },...
    },
    wagers: {
      id: {
        id,
        user_id,
        group_id,
        title,
        description,
        wager_choices,
        karma_points,
        due_date,
      },...
    },
    bets: {
      id: { 
        id,
        user_id,
        wager_id,
        amount_bet,
      },...
    },
    karmas: {
      id: {
        id,
        user_id,
        group_id,
        total_points,
      },...
    },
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