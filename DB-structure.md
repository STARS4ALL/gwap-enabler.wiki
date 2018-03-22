This page describes the database structure of the GWAP Enabler. The `gwap-enabler-db` database is a relational MySQL database and its data model is shown in the following picture. 

![Picture of the DB structure](https://github.com/STARS4ALL/gwap-enabler/blob/master/Db/gwap-enabler-db.png)

The database is made of 13 tables. There are tables to represent the linked data triple: resource, resource_has_topic and topic. There are tables representing the game: round, level and true_response. There are tables for the leaderboard, the badges, the players and their reputation: leaderboard, badge, user, user_has_badge and user_reputation. 
Finally, there are a configuration table and a logging table.
Below you can find a short description for each table and its schema definition.
The meaning of the columns is as follows…
