# Installation of Testilink on Ubuntu 14.04

## DigitalOcean Droplet creation with Ubuntu 14.04 512mb 

Required features PHP5, Apache2, MySql5

Manual to PHP site:
https://secure.php.net/manual/en/install.unix.debian.php

Manual to MySql site:
https://help.ubuntu.com/12.04/serverguide/mysql.html

#### Command to download PHP5:
apt-get install php5-common libapache2-mod-php5 php5-cli
#### Command to install MySql5:
apt-get install mysql-server
#### Command to install PHP5 and MySql5 connection:
apt-get install php5-mysql php5-curl

#### Installation
After installing TestLink 1.9.15 version it did not work and there were errors with Sql -queries.
1.9.15 version tried to add some tables to MySql database but it didn't work as planned so we had to clean the database. 
After this we installed 1.9.14 version and it worked as planned.

There have to be done some privilege changes to folders templates_c, logs, upload_area. We used "chmod" and "chown" commands.

After successfull install we changed TestLink's default password "admin".

Link to TestLink website: http://188.166.59.192/tl
