The User controller is the primary mechanism to work with the User model, providing a variety of utility methods to obtain, verify, change, and populate user information.

 > Requires `jwt` module 

> Requires `Sequelize` module

## Table of Contents

1. [Methods](#Methods)
  1. [filterUser(userObject, currentUser)](#filteruseruserobject-currentuser)
  1. [sendError(response, errorString)](#senderrorresponse-errorString)
  1. [createOne(request, response)](#createonerequest-response)
  1. [verifyLogin(request, response)](#verifyloginrequest-response)
  1. [createNewSessionForUser(user, response)](#createnewsessionforuseruser-response)
  1. [getUser(request, response)](#getuserrequest-response)
  1. [authCheck(request, response, authCallback)](#authcheckrequest-response-authcallback)
  1. [retrieveAll(request, response)](#retrieveallrequest-response)
  1. [updateOne(request, response)](#updateonerequest-response)


#Methods
All methods for the User controller are exported by their name, and can thus be imported & used as such:

```
var userController = require('/controllers/userController.js');

app.post('/api/users/signup', logger, userController.createOne);
```

##filterUser(userObject, currentUser)
**Returns:** Sanitized object.

Legacy method that cleans input objects prior to being sent back. While still used in a few places, it isn't recommended for future use. Many models now sanitize certain information prior to being sent to the controller.

##sendError(response, errorString)
**Returns:** 403 response with relevant text.

Legacy utility method that sends out a response with error. While still used, it will possibly be deprecated/updated in the future. 

##createOne(request, response)
**Returns:** New user via secondary response.

**Input:** `req.body` with an object containing keys & values.
* _Note:_ For required & available values see [User (model)](User-(model)).

Invokes [createNewSessionForUser](#createNewSessionForUser) upon completion.


##verifyLogin(request, response)
**Returns:** Logged in user via secondary response.

**Input:** `req.body` with an object containing username & password.
```
// Example Request Input
var userName = req.body.userName;
var password = req.body.password;
```

Invokes [createNewSessionForUser](#createNewSessionForUser) upon completion.

##createNewSessionForUser(user, response)
**Returns:** Encrypted token & success boolean in response object.
```
// Expected Output
{
  token: token,
  success: true
};
```

##getUser(request, response)
**Returns:** User with context-sensitive data.

**Input:** `req.params.user_id`.

A deceptively powerful and complex method, `getUser` is the backbone of the entire app. `getUser` is capable of accepting a special `user_id` called `me`, that will return information relevant to the current user. Incredibly powerful for context-generation.

**Example Output:**
```
{
  borrowing: Array[0],
  firstName: "Jason",
  lastName: "Bourne",
  userName: "JBourne"
  friends: [],
  inventory: [],
  picture: "https://cdn.filepicker.io/api/file/FWwT1SbrSrmMf6zYdXbw"
}
```

##authCheck(request, response, authCallback)
**Returns:** Boolean.

**Input:** None.
* _Note:_ Requires `req.headers['x-access-token'];` to be present for affirmation.

Currently used as middleware, but has more potential.

##retrieveAll(request, response)
**Returns:** An array of all Users.

**Input:** None.
* _Note:_ Currently, some information is not populated via this request such as `Inventory` and `Inventory.Item.Request`.

##updateOne(request, response)
**Returns:** Updated user via response.
**Input:** `req.body` with an object containing keys & replacement values.
* _Note:_ User is found via `req.params.userid`.