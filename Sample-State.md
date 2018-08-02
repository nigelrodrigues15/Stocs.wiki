```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "username1",
        session_token: "session1",
        portfolioIds: [1]
      },
      2: {
      id: 2,
      username: "username2",
      session_token: "session2",
      portfolioIds: [2]
      }
    },
    portfolio: {
      1: {
        id: 1,
        num_shares_purchased: 2,
        stock_price_at_purchase: 11,
        current_balance: 20
      },
      2: {
        id: 2,
        num_shares_purchased: 5,
        stock_price_at_purchase: 21,
        current_balance: 12
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2 }
}
```