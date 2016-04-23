# Social Authentication

### Facebook Auth (PassportJS)

---

**Borrow** has two types of Authentication: **Local** and **Facebook**.

> Local Authentication uses `JWT-Tokens` and uses whitelists to prevent unauthorized users from accessing the main pages of the app.

![Local Authentication](http://i.imgur.com/vooHq5D.png)

> Facebook Authentication uses `PassportJS` and, if the user does not already exist in the database, creates it. The following parameters from the `UserModel` are populated with the relevant info once the user is authenticated by _Facebook_. The following is an example of a `User` in the database:

        +id: 1,
        +firstName: 'James',
        +lastName: 'Bond',
        +userName: '007@MI6.com',
        +password: '$2a$10$.JnYV/CD3XwBy5QtsQMHEeAjVSRlW23Jgfe8ii9gWEOgdQMqnOUoK',
        +salt: '$2a$10$.JnYV/CD3XwBy5QtsQMHEe',
        +picture: 'http://www.007.com/wp-content/uploads/2016/01/site.jpg',
        +createdAt: '2016-04-23T21:40:00.430Z',
        +updatedAt: '2016-04-23T21:40:00.430Z' } } }

> The steps to use Facebook Authentication are as follows
        1.) Click on `Log In` on the _Landing Page_ of the app.
        2.) Click on the `Facebook` button on the landing page of the Borrow App.
        3.) Once you are on the Facebook Authentication page, enter your `Username` and `password`.
        4.) After your authentication succeeds, the app will redirect you back to the logged in `dashboard`.

> See the screenshots for reference
![Facebook Authentication - Step 1](http://i.imgur.com/729LVXt.png)
![Facebook Authentication - Step 2](http://i.imgur.com/vooHq5D.png)
![Facebook Authentication - Step 3](http://i.imgur.com/ldwdQi0.png)
![Facebook Authentication - Step 4](http://i.imgur.com/oHOGxkW.png)


