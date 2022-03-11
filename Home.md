Setting up MySQL replication

Source: 

1. Setup the Replication Source Configuration 
> 1.1. mysql -u root -p
> 1.2. SET GLOBAL server_id = 2;
2. Enable binary logging
> 2.1 vi /etc/my.cnf
> 2.2 Add below lines

`log_bin`

`innodb_flush_log_at_trx_commit=1`

`sync_binlog=1`

3. Restart MySQL server 
> 3.1 service mysqld restart

4. Check if binary logging is enabled (Value: ON)
> 4.1 mysql> SHOW GLOBAL variables like 'log_bin';


Helpful commands
$ systemctl list-unit-files | grep mysq




