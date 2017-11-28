Welcome to the ctews wiki!

* sudo apt-get install libmysqlclient-dev
* pip install mysql-python tweepy python-dateutil
* nano /etc/mysql/my.cnf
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