## Authentication Routes
* `POST /auth/login` - User Login
* `POST /auth/signup` - User Sign up

## API Routes
### `dokis`
* `GET /api/dokis` - Returns all starter dokis --> May not be necessary 
* `POST /api/dokis` - Associates doki with a user --> `POST /api/user/doki`

### `users` --> `GET /api/user`
* `GET /api/user` - Returns user information
* `PUT /api/user` - Updates user's dailyStepCount
* `GET /api/user/doki` - Returns user_doki
* `POST /api/user/doki` - Associates user with randomized doki
* `PUT /api/user/doki` - Updates user_doki's isEgg status

