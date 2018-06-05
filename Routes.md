#  Gameshelf Routes
## Frontend Routes

* `/login` 
* `/signup`
* `/discover` - home, game directory
* `/discover/search` - search game directory
* `/users/:userId` - profile
* `/reviews/new` - post new review, on same page as game display
* `/collections/:collectionId` - collection view (BONUS)
* `/games/:gameId` - game display
* `/collections/new` - new collection (BONUS)

## API EndPoints
### users
* `GET /api/users/:id`
* `POST /api/users`

### games 
* `GET /api/games`
* `GET /api/games/:id`

### reviews
* `POST /api/games/:game_id/reviews`
* `PATCH /api/games/:game_id/reviews/:id`
* `DELETE /api/games/:game_id/reviews/:id`

### collections (BONUS)
* `GET /api/collection/:id`
* `POST /api/collections`

### favorites (BONUS)
* `POST /api/favorites`
* `DELETE /api/favorites`
