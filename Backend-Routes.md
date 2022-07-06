## Authentication Routes
* `POST /auth/login` - User Login
* `POST /auth/signup` - User Sign up

## API Routes
### `dokis`
* `GET /api/dokis` - Returns all starter dokis --> May not be necessary 
* `POST /api/dokis` - Associates doki with a user --> `POST /api/user/doki`

### `users` --> `GET /api/user`
* `GET /api/users/:userId` - Returns user information
* `PUT /api/users/:userId` - Updates user's dailyStepCount
* `GET /api/users/:userId/doki` - Returns user_doki
* `PUT /api/users/:userId/doki` - Updates user_doki's isEgg status

