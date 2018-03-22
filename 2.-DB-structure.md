This page describes the database structure of the GWAP Enabler. 
The `gwap-enabler-db` database is a relational MySQL database and its data model is shown in the picture below. 
The detailed documentation of each table and their fields is contained in [this file](https://github.com/STARS4ALL/gwap-enabler/blob/master/Db/gwap-enabler-db-description.pdf).

The database is made of 13 tables, which belong to three main groups:
* Game data: `resource`, `resource_has_topic` and `topic`; those tables contain the data linking problem information; they are filled according to the purpose of the specific GWAP built on top of the enabler.
* Game customization: `configuration` and `badge`; those tables can be customized in relation to the desired game behaviour (_configuration_ to change the GWAP parameters and _badge_ to change the badges given to the players in the game).
* Game internals: `user`, `user_has_badge`, `user_reputation`, `leaderboard`, `round`, `level`, `logging` and `true_response`; the other tables are automatically filled during the gameplay and do not need to be modified; you are of course free to adapt anything at your will, but be aware that altering those tables will require also modifying the code.

![Picture of the DB structure](https://github.com/STARS4ALL/gwap-enabler/blob/master/Db/gwap-enabler-db.png)


