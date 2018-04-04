Welcome to the gwap-enabler wiki!

requirements: 
* Apache 2.4
* PHP 5.6 + composer 1.5
* MySQL 5.6

installation steps:
<br>
1. run the sql scripts under the Db folder to create and populate the MySQL db used by the application
2. copy the gwap-enabler/App folder under the root of a web server to reach it in a browser from http:/localhost/gwap-enabler/app
3. change the connection params in gwap-enabler/App/secret/globals.php
4. run ``` composer require "spomky-labs/jose:^7.0" ``` from command shell under the gwap-enabler/App/api folder for PHP 7.0+; for PHP 5.6 run ``` composer require "spomky-labs/jose:^6.1" ``` instead