Welcome to the ctews wiki!
* `sudo apt-get install python3-dev`
* PyCharm
    * `sudo apt-get install libxrender1 libxtst6 libxi6`
* http://pythondata.com/collecting-storing-tweets-python-mysql/
* MongoDB
    * `sudo apt-get install sysfsutils`
    * Append to '/etc/sysfs.conf' to line 'kernel/mm/transparent_hugepage/enabled = never'. Reboot
    * https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
    ```
       sudo systemctl enable mongod.service
       sudo systemctl daemon-reload
    ```
    * https://docs.mongodb.com/manual/administration/security-checklist/
    * https://www.cyberciti.biz/faq/how-to-secure-mongodb-nosql-production-database/
* `sudo apt-get install libmysqlclient-dev`
* `pip3 install tweepy==3.2 python-dateutil pymongo`
    * need version 3.2 of tweepy as of 12/8/17 due to a known bug https://github.com/tweepy/tweepy/pull/942
* https://github.com/PyMySQL/mysqlclient-python
* https://mathiasbynens.be/notes/mysql-utf8mb4 - nano /etc/mysql/my.cnf
```
[client]
default-character-set = utf8mb4

[mysql]
default-character-set = utf8mb4

[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
```

```
CREATE TABLE `twitter` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `tweet_id` varchar(250) DEFAULT NULL,
 `screen_name` varchar(128) DEFAULT NULL,
 `created_at` timestamp NULL DEFAULT NULL,
 `text` text,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=56 DEFAULT CHARSET=utf8mb4 COLLATE utf8mb4_unicode_ci;
```
* Apache
    * `sudo apt-get install apache2`
    * `sudo apt-get install libapache2-mod-wsgi-py3`
    * Create a conf file in `/etc/apache2/sites-available/` with 
```
<virtualhost *:80>
    ServerName ctews.site

    WSGIDaemonProcess ctews user=www-data group=www-data threads=5 home=/var/www/ctews/
    WSGIScriptAlias / /var/www/ctews/ctews.wsgi

    <directory /var/www/ctews>
        WSGIProcessGroup ctews
        WSGIApplicationGroup %{GLOBAL}
        WSGIScriptReloading On
        Require all granted
    </directory>
    ErrorLog /var/www/ctews/log/error.log
</virtualhost>
```
    * `/etc/init.d/apache2 restart`
    * `sudo a2ensite <filename>.conf`
    * Permissions must be assigned to the apache user controlling the app
    * `sudo chown -R www-data <directory>`