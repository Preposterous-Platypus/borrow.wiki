The Request model is the main model dealing with everything relating to requests, and creates the Postgres `request` table.

## Table of Contents

1. [Columns](#columns)
1. [Model Methods](#model-methods)


##Columns
* `borrow_message`
  * Type: `Sequelize.STRING`
* `durration`
  * Type: `Sequelize.INTEGER`
* `approved`
  * Type: `Sequelize.BOOLEAN`
* `denied`
  * Type: `Sequelize.BOOLEAN`

##Model Methods
> **NOTE:** These methods are on the `Item` model itself, _not_ individual instances.

* `loadRequestsWithItems(query, callback)`
  * `query` Format: `{'approved': true, 'BorrowerId': req.currentUser.id}`. 
  * Output: Array of requests with `Item` fully populated.
  * Desc: Returns requests that match the input query, then joins the relevant items onto it.