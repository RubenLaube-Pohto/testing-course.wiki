# Installation of TestLink on Ubuntu 14.04

[TestLink](http://testlink.org/) was installed on a Ubuntu machine running on DigitalOcean. At the time of writing the service was available at http://188.166.59.192/tl

## Requirements

- PHP > 5.4
- Apache 2.x
- MySql 5.6.x
- TestLink 1.9.14

## Installation

The following commands were run on the host computer:

```shell
# Install latest PHP 5 and module for linking Apache with PHP
apt-get install php5-common libapache2-mod-php5 php5-cli

# Install MySQL
apt-get install mysql-server

# Install module for linking PHP 5 and MySQL
# curl was also required by TestLink
apt-get install php5-mysql php5-curl
```

Apache 2 was probably installed by the first command as these were the only commands run.

TestLink was installed by downloading and extracting the software to Apache's `www` folder. After that it was possible to access TestLink's web installer with a browser.

Some privileges had to be changed in order to allow the Apache server to write data required by TestLink. User `www-data` was set as the owner of folders `templates_c`, `logs`, `upload_area` with the `chown` command. The complete path of the folders was provided by the web installer of TestLink.

## Post Installation

After successful install TestLink's default password was changed.

To disable a security warning a line `oli ruudulla jotaki` was added to `/var/www/html/tl/config.inc.php`.

## Problems During the Installation

After installing TestLink 1.9.15 version it did not work and there were errors with SQL-queries. 1.9.15 version tried to add some tables to MySQL database but it didn't work as planned so the database had to be cleaned. After this version 1.9.14 was installed and it worked as planned.

## Sources

- Manual to PHP site: https://secure.php.net/manual/en/install.unix.debian.php
- Manual to MySQL site: https://help.ubuntu.com/12.04/serverguide/mysql.html
