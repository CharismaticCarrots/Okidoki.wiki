## Authentication Routes
* `POST /auth/login` - User Login
* `POST /auth/signup` - User Sign up
* `GET /auth/me` - Persist user login

## API Routes
### `dokis`
* `GET /api/dokis` - Returns all starter dokis

### `user` 
* `GET /api/user` - Returns user information
* `PUT /api/user` - Updates user's dailyStepGoal and carrotCount
* `GET /api/user/doki` - Returns user_doki
* `POST /api/user/doki` - Associates user with randomized doki
* `PUT /api/user/doki` - Updates user_doki's isEgg status

