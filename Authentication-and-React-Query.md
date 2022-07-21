These are steps we used to create our authentication routes and set up our sign up and sign in components. We decided to use two methods for accounts and authentication, to allow users more freedom to chose how they create their accounts. For traditional sign up through our form, we used JSON web tokens and bcrypt for security. And then, for Google sign in, we used [expo-auth-sessions](https://docs.expo.dev/versions/latest/sdk/auth-session/) and [google-auth-library](https://cloud.google.com/nodejs/docs/reference/google-auth-library/latest).

# Back End

## Model.js 

Starting with the model definition add in a custom getter (virtual attribute) to the User model that creates the token using JWT.

```Javascript
token: {
    type: VIRTUAL,
    get() {
      const token = jwt.sign({ userId: this.id }, process.env.JWT);
      return token;
    },
  },
  ```

From there, add in a custom query finder (https://sequelize.org/docs/v6/core-concepts/model-querying-finders/) to search `.byToken` and to return the whole user object back.

```Javascript
  try {
    const parsedToken = jwt.verify(token, process.env.JWT);
    if (parsedToken) {
      const user = await User.findByPk(parsedToken.userId);
      return user;
    }
  } catch (err) {
    const error = Error('bad credentials');
    error.status = 401;
    throw err;
  }
};
```

Add another method in called `User.authenticate`. This will check if the user exists via email (as we should have set that to unique) and then returns the user object back. Inside this method, we are calling `bcrypt.compare()` which takes in the hashed password (covered next) from the database and the form inputted password and compares them. 


```Javascript
  const user = await User.findOne({
    where: {
      email,
    },
  });
  if (user) {
    const isValid = await bcrypt.compare(password, user.password);
    if (isValid) {
      return user;
    }
  }
  const error = Error('bad credentials');
  error.status(401);
  throw error;
};

```
As for hashing... a hook was added for the model using `.beforeCreate()` to hash the password before the user is created in the database.

```Javascript
User.beforeCreate(async (user) => {
  const SALT_COUNT = num;
  const hashedPw = await bcrypt.hash(user.password, SALT_COUNT);
  user.password = hashedPw;
});
```
Finally, we have an instance method. This method is not necessary, but is a useful helper function. It returns a JSON object every time you run `res.json()` in your API express routes. You can customise this return object to include anything you want. 

```Javascript
User.prototype.toJSON = function () {
  return {
    token: this.token,
    email: this.email,
    firstName: this.firstName,
    lastName: this.lastName,
  };
};
```

## API Routes

The API routes for auth and logging in are funny. You will use a `POST` route when you want to have a user sign in. Think of it as creating a new session. And then a `GET` route is when you want create a persistent login state for the user.

```Javascript
router.post('/signin', async (req, res, next) => {
  try {
    const user = await User.authenticate(req.body);
    res.json(user);
  } catch (err) {
    res.status(422).json({ message: 'Invalid username or password' });
  }
});
```
This route calls `User.authenticate()` to check they are a user registered with the website/app. 

```Javascript
router.get('/me', requireToken, async (req, res, next) => {
  try {
    res.json(req.user);
  } catch (err) {
    next(err);
  }
});
```
`requireToken` is custom middleware. It is converting the token into a user object and serves as the second argument in the GET call. You can use this middleware anytime you need the user information in your routes. 

```Javascript
const requireToken = async (req, res, next) => {
  try {
    const user = await User.byToken(req.headers.authorization);
    req.user = user;
    next();
  } catch (err) {
    next(err);
  }
};
```
And finally, for signing up, there's a POST route. 

```Javascript
router.post('/signup', async (req, res, next) => {
  try {
    const { email, password, firstName, lastName } = req.body;
    const newUser = await User.create({ email, password, firstName, lastName });
    res.status(201).json(newUser);
  } catch (err) {
    if (err.name === 'SequelizeUniqueConstraintError') {
      res.status(401).send('That email address is already in use.');
    } else {
      next(err);
    }
  }
});
```
# Front End

## React Query

this is where Kristin explains the front end with React Query and secureStorage~ 

# External Accounts

## Google Auth

Set up
1. set up a google client iOS type ID here: https://console.cloud.google.com/ / https://www.appypie.com/faqs/how-to-create-ios-client-id
2. follow the expo directions for installation
3. useEffect
4. useMutation




