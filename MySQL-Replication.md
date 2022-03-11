# Setting up MySQL replication

Sources: 

```
https://www.digitalocean.com/community/tutorials/how-to-set-up-replication-in-mysql
```

```
https://dev.mysql.com/doc/refman/8.0/en/replication-howto-masterstatus.html
```

```
https://docs.ansible.com/ansible/latest/collections/community/mysql/mysql_replication_module.html#ansible-collections-community-mysql-mysql-replication-module
```
## Master Configuration

### Setup the Replication Source Configuration and Binary Logging
* Open `/etc/my.cnf`
* Add below lines under `[mysqld]` to enable binary logging and syncing
 
  ```
  log_bin

  server_id=2

  innodb_flush_log_at_trx_commit=1

  sync_binlog=1
  ```

* Enable SSL communication for data encryption under `[mysqld]`

  ```
  ssl_ca=/root/ssl2021/naarm2021ca.crt

  ssl_cert=/root/ssl2021/naarm2021.pem

  ssl_key=/root/ssl2021/naarm2021.key
  ```

* Restart MySQL server 

  `service mysqld restart`

* Check if binary logging is enabled (Value: ON) and server ID is set

  ```
  SHOW GLOBAL variables like 'log_bin';
  ```
  ```
  mysql> SHOW GLOBAL variables like 'log_bin';
  +---------------+-------+
  | Variable_name | Value |
  +---------------+-------+
  | log_bin       | ON    |
  +---------------+-------+
  ```
  ```
  SHOW GLOBAL variables like 'server_id';
  ```
  ```
  mysql> SHOW GLOBAL variables like 'server_id';
  +---------------+-------+
  | Variable_name | Value |
  +---------------+-------+
  | server_id     | 2     |
  +---------------+-------+
  ```

## Create the MySQL replication user

```
CREATE USER 'repl'@'%.naarm.org.in' IDENTIFIED BY 'YourPassword';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%.naarm.org.in';
```

# Slave Setup

### On the replica server setup Replica Configuration under [mysqld]

* Open /etc/mysql/my.cnf and add the following lines
  ```
  [mysqld]

  server_id=24

  [client]
  ssl_ca=/home/naarm/ssl2021/naarm2021ca.crt
  ssl_cert=/home/naarm/ssl2021/naarm2021.pem
  ssl_key=/home/naarm/ssl2021/naarm2021.key
  ```

## Helpful commands

* List MySQL service
  
  ```
  $ systemctl list-unit-files | grep mysql
  ```


* Create user
  
  ```
  CREATE USER 'naarmpu'@'localhost' IDENTIFIED BY 'YourPassword';
  
  GRANT ALL PRIVILEGES ON * . * TO 'naarmpu'@'localhost';

  FLUSH PRIVILEGES;
  ```
### Rsync setup

* Open crontab
  ```
  crontab -u naarm -e
  ```
* Schedule midnight every saturday
  ```
  0 0 * * 6 /home/naarm/rsync.sh

  ```
* Open $HOME/rsync.sh
  ```
   logfile=/tmp/rsync.log
   remote_serverip=192.168.10.9
   remote_user=root

   echo `date` > $logfile
   echo 'Sync HTML dir' >> $logfile
   sudo rsync -aP $remote_user@$remote_serverip:/var/www/html /var/www >> $logfile
   echo 'Sync Moodle Data dir' >> $logfile
   sudo rsync -aP $remote_user@$remote_serverip:/var/www/moodledata /var/www >> $logfile
  ```







