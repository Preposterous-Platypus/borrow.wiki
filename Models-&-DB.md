##The move to Postgres
Upon taking over the **borrow** project, the Preposterous Platypus team converted its database system and related controllers over to Postgres & the Sequelize ORM from MongoDB & Mongoose ODM. This change was brought about due to the highly relational nature of the data.

With this change, certain sacrifices where made. Sequelize has notorious problems when attempting to instantiate models in separate files, due to NodeJS's circular loading. While there are work-arounds for this, they're clunky and somewhat inefficient. Since we have only a few models, it was decided that for simplicity and time we were going to move all models and in fact DB instantiation to a single file called `db.js`, located in the `server` directory.

##Accessing Models
All models are exported from `db.js` as properties. Thus, to access the `User` model, use the following require statement:

`    var User = require('../db.js').User;`

The following models are exported from `db.js`:
* [Item](Item-(model))
* [User](User-(model))
* [Request](Request-(model))
* [Friends](Friends-(model))

In fact, the instance of Sequelize we use is also exported as `db`. For more information about the individual models, view their respective pages above. While you can interact with them directly, it's recommended that you see if any of the controllers has the functionality you require. 