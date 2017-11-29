Welcome to the ctews wiki!

* http://pythondata.com/collecting-storing-tweets-python-mysql/
* https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
    * https://docs.mongodb.com/manual/administration/security-checklist/
    * https://www.cyberciti.biz/faq/how-to-secure-mongodb-nosql-production-database/
* sudo apt-get install libmysqlclient-dev
* pip install mysql-python tweepy python-dateutil pymongo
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