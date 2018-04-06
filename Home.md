The wiki pages gives you some more details and instructions about the GWAP Enabler.

The technical pre-requisites for installing the GWAP Enabler: 
* Apache 2.4+
* PHP 5.6+ + Composer 1.5+
* MySQL 5.6+

After cloning the GWAP Enabler repository, the installation steps are:
<br>
1. to populate the MySQL db used by the application, run the SQL scripts under the `Db` folder
2. to deploy the application, copy the `gwap-enabler/App` folder under the root of the Apache web server
3. to make the app access the db, change the database connection params in `gwap-enabler/App/secret/globals.php`
4. to install the additional libraries, from command shell under the gwap-enabler/App/api folder:
   * for PHP 7.0+: run `composer require "spomky-labs/jose:^7.0"`
   * for PHP 5.6: run `composer require "spomky-labs/jose:^6.1"`
5. now you can reach the basic application in a browser from `http:/localhost/gwap-enabler/app`