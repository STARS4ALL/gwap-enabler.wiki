The wiki pages gives you some more details and instructions about the GWAP Enabler.

The technical pre-requisites to install the GWAP Enabler: 
* [Apache 2.4+](https://httpd.apache.org/)
* [PHP 5.6+](http://php.net/) and [Composer 1.5+](https://getcomposer.org/)
* [MySQL 5.6+](https://www.mysql.com/)
* (if you prefer, Apache, PHP and MySQL are conveniently packaged in [XAMPP](https://www.apachefriends.org/index.html); in this case, you simply need to additionally install Composer)

After cloning the GWAP Enabler repository, the installation steps are:
1. to populate the MySQL db used by the application, run the SQL scripts under the `Db` folder
2. to deploy the application, copy the `gwap-enabler/App` folder under the root of the Apache web server
3. to make the app access the db, change the database connection params in `gwap-enabler/App/secret/globals.php`
4. to install the additional libraries, from command shell under the gwap-enabler/App/api folder:
   * for PHP 7.0+: run `composer require "spomky-labs/jose:^7.0"`
   * for PHP 5.6: run `composer require "spomky-labs/jose:^6.1"`
5. now you can reach the basic application in a browser from `http:/localhost/gwap-enabler/app`

To understand the internal structure and to further customize the application, check the other wiki pages (menu on the right) or follow the [tutorial in this repository](https://github.com/STARS4ALL/gwap-enabler-tutorial).
