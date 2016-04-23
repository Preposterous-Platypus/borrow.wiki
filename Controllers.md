Currently, two controllers handle the entirety of work for interacting with the database. While there are more models than controllers, the remaining models are either join tables (`Friends`) or essentially utilities (`Request`). 

The current controllers are:
* [User (Controller)](User-(Controller))
* [Item (Controller)](Item-(Controller))
