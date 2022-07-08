## Authentication Routes
* `POST /auth/login` - User Login
* `POST /auth/signup` - User Sign up

## API Routes

### `user` 
* `GET /api/user` - Returns user information
* `PUT /api/user` - Updates user's dailyStepGoal and carrotCount

***

* `GET /api/user/doki` - Returns user_doki
* `POST /api/user/doki` - Associates user with randomized doki
* `PUT /api/user/doki` - Updates user_doki's lastFed and lastPlayed times

***

* `GET /api/user/items` - Returns all user_items 
* `POST /api/user/items` - Associates user with an item
* `PUT /api/user/items` - Updates user_item quantity

### `dokis`
* `GET /api/dokis` - Returns all starter dokis

### `items`
* `GET /api/items` - Returns all items