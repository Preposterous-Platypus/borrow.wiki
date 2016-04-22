The User model is the main model dealing with everything relating to users, and creates the Postgres `users` table.

 > Requires `bcrypt-nodejs`

## Table of Contents

1. [Columns](#columns)
1. [Hooks](#hooks)
1. [Instance Methods](#instance-methods)


##Columns
* `firstName`
  * Type: `Sequelize.STRING`
* `lastName`
  * Type: `Sequelize.STRING`
* `userName`
  * Type: `Sequelize.STRING`
  * **Required**: `true`
* `password`
  * Type: `Sequelize.STRING`
  * **Required**: `true`
* `salt`
  * Type: `Sequelize.STRING`
* `picture`
  * Type: `Sequelize.STRING`

##Hooks
Hooks are functions that are called before and after creation/updating/deletion and validation.
* `beforeCreate`
  *  Generates and stores salt, then proceeds to replace the plain-text password with a hashed one. 

##Instance Methods
* `comparePasswords(inputPassword, callback)`
  * Output: Boolean.
  * Desc: Utilizes `bcrypt.compare` to determine whether or not the `inputPassword` is correct, then returns a boolean to that effect.
* `getFriends(callback`
  * Output: An array of `User` models that are "Friends" with the `User` instance.
  * Desc: Finds matching friends from the `Friends` join table and populates their values (excludes `password & `salt`.
* `loadInventory(callback)`
  * Output: An array of `Item` models where the `User` is the "Owner". In addition, `Request` models associated with each found `Item` model are populated onto the `Item`'s data values. 
  * Desc: Used to fully populate a user's inventory with deep information about related requests to the items within. 
