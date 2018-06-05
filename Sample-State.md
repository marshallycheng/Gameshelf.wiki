```javascript
 {
  entities: {
    games: {
      1: {
          id: 1
          title: "Fortnite"
          genre: "Action"
          description: "PUBG with buildings"
          image_url: "#"
          current_user_favorites: true
          review_ids: [2,3,5]
      }
    }
    users: {
      1: {
        id: 1
        username: "420dragonzlayerxX"
        image_url: "#"
        collection_ids: [1,5,7]
      }
    }
    reviews: {
      1: {
        id: 1
        author_id: 1
        game_id: 3
        content: "this game is bad. kappa."
      }
    }
   session: { currentUserId: 1 }
    errors: {
      login: ["Incorrect username and/or password"],
      reviewForm: ["You must write something in your review"]
    {
  }
 }