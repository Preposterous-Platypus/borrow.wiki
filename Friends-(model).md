The Friends model is essentially a join table, creating the relation between two users and the Postgres `friends` table.

##Columns
* `user1`
  * Type: `Sequelize.INTEGER` (Foreign Key)
* `user2`
  * Type: `Sequelize.INTEGER` (Foreign Key)