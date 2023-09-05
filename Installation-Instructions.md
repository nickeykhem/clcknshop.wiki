Installation procedure of Clcknshop Multitenant E-Commerce platform
Server Requirements
Before you install make sure your server meets the following requirements:

PHP 7.x
MySQL 5.6+ or MariaDB 10.0+
Intl PHP Extension
OpenSSL PHP Extension
PDO PHP Extension
Mbstring PHP Extension
XML PHP Extension
Ctype PHP Extension
JSON PHP Extension
PHP GD Extension
Please follow the instructions below to install the php script.
Step 1: Unzip the downloaded project zip to your web hosting folder.
Say example `/var/www/html/clcknshop `

Step 2: Run composer update Command from shell(Optional).
COMMAND `composer update`

Step 3: Change permission some folders like tmp , logs etc.
COMMAND
```
chmod -R 0777 tmp logs webroot/contents webroot/themestore
```
