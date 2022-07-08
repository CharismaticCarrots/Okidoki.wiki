These are steps we used to create our authentication routes and set up our sign up and sign in components. 

# Back End

## Model.js 

Starting with the model definition add in a custom getter (virtual attribute) to the User model that creates the token using JWT.

```
token: {
    type: VIRTUAL,
    get() {
      const token = jwt.sign({ userId: this.id }, process.env.JWT);
      return token;
    },
  },
  ```

From there, add in a custom query finder (https://sequelize.org/docs/v6/core-concepts/model-querying-finders/) to search `.byToken` and to return the whole user object back.

```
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


```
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

```
User.beforeCreate(async (user) => {
  const SALT_COUNT = num;
  const hashedPw = await bcrypt.hash(user.password, SALT_COUNT);
  user.password = hashedPw;
});
```
Finally, we have an instance method. This method is not necessary, but is a useful helper function. It returns a JSON object every time you run `res.json()` in your API express routes. You can customise this return object to include anything you want. 

```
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

```
router.post('/signin', async (req, res, next) => {
  try {
    const user = await User.authenticate(req.body);
    res.json(user);
  } catch (err) {
    next(err);
  }
});
```
This route calls `User.authenticate()` to check they are a user registered with the website/app. 

```
router.get('/me', requireToken, async (req, res, next) => {
  try {
    res.json(req.user);
  } catch (err) {
    next(err);
  }
});
```
`requireToken` is custom middleware. It is converting the token into a user object and serves as the second argument in the GET call. You can use this middleware anytime you need the user information in your routes. 

```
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

```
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

## Redux Store

The redux store is where I made the most changes to the boilerplate code. In their version, they were calling a thunk within a thunk that seemed too confusing to follow. I also handle login and signup in one file, they had it separated into two. 

The initial state is an object because we're only expecting to return one user at a time from the backend, and the way we have the routes set up, we should expect the following object back to be stored in state:

```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjIsImlhdCI6MTY1NTczMDk4N30.ZzOfzrPkSYFuzM7Jig9aXZkUhXvb1Dh5ZmrKWj8GsY8",
    "email": "JohnJones@gmail.com",
    "firstName": "John",
    "lastName": "Jones"
}
```
There are three thunk creators: `loginUser`, `autoLogin`, `createUser`. They are I hope self explanatory enough. Login will use the POST route, auto will use the GET route, and create will use the /api/users GET route. 

There is also an action called `logout`, this action will clear state and doesn't need a thunk as it does not make a axios request. 

## React 

In order to keep the user logged in, in the highest component of the app/web site we want to use the `autoLogin` thunk creator. In our case it's in App.js file. Here we map dispatch to props and add in a component life cylce method:

```
  componentDidMount() {
    const token = localStorage.getItem('token');
    if (token) {
      this.props.autoLogin(token);
    }
  }
```
This is also where we can dictate what components or pages logged in users or guests can see. 

And that's the end! If you have any questions, please feel free to leave comments and I can do a round up later on call! 



