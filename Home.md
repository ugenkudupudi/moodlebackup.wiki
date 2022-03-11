Setting up MySQL replication

Source: 

1. Setup the Replication Source Configuration and Binary Logging
> 2.1 vi /etc/my.cnf
> 2.2 Add below lines

`log_bin`

`server_id=2`

`innodb_flush_log_at_trx_commit=1`

`sync_binlog=1`

3. Restart MySQL server 
> 3.1 service mysqld restart

4. Check if binary logging is enabled (Value: ON) and server ID is set
> 4.1 mysql> SHOW GLOBAL variables like 'log_bin';
> 4.2 mysql> SHOW GLOBAL variables like 'server_id';

5. On the replica server setup Replica Configuration under [mysqld]
> 5.1 vi /etc/mysql/my.cnf
`[mysqld]`
`server_id=2`


Helpful commands
$ systemctl list-unit-files | grep mysq




