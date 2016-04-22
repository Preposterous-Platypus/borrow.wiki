The Item model is the main model dealing with everything relating to items, and creates the Postgres `item` table.

##Columns
* `itemName`
  * Type: `Sequelize.STRING`
* `borrowed`
  * Type: `Sequelize.STRING`
* `itemDescription`
  * Type: `Sequelize.STRING`
* `picture`
  * Type: `Sequelize.STRING`