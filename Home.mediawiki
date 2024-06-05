Welcome to the go-gtids wiki!

Documenting tests and usage of tools that help identify and resolve Errant Transactions, broken replication.


<pre>


Testing adding and a record into the replica

cat tb_backup/test_in.sql | mysql --defaults-group-suffix=_replica1 chaos -vvv
--------------
INSERT INTO chaos.OffMap
VALUES
(NULL, 2101, 3, 0, 1891, 1891, NOW())
--------------

Query OK, 1 row affected (0.01 sec)

--------------
CREATE TABLE IF NOT EXISTS rollback.OffMap_XXX LIKE chaos.OffMap
--------------

Query OK, 0 rows affected (0.01 sec)

--------------
TRUNCATE rollback.OffrMap_XXX
--------------

Query OK, 0 rows affected (0.01 sec)

--------------
INSERT IGNORE INTO rollback.OffMap_XXX
SELECT * from chaos.OffMap
WHERE idOffMap >= LAST_INSERT_ID()
AND LAST_INSERT_ID() > 0
--------------

Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

Bye



docker run --network mysql57-docker-gtids_db-network go-gtids -s 172.25.0.3 -t 172.25.0.2
[+] Source -> 172.25.0.3 gtid_executed: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:1-4
[+] server_uuid: 874d7e24-2292-11ef-bc48-0242ac190003
[+] Target -> 172.25.0.2 gtid_executed: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:1-8
[+] server_uuid: c04d4193-2292-11ef-bcdd-0242ac190002
[-] Errant Transactions: c04d4193-2292-11ef-bcdd-0242ac190002:5-8
[-] Errant Transaction Found in Log Name: mysql-bin.000003




mysql --defaults-group-suffix=_replica1 -e "show slave status\G" | awk -v RS='\n ' '
{
    if ($1 ~ /Master_Host|Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master|Retrieved_Gtid_Set|Executed_Gtid_Set/) {
        split($0, a, ": ");
        print a[1] ": " substr($0, index($0, a[2]));
    }
}'
                 Master_Host: 172.25.0.3
            Slave_IO_Running: Yes
           Slave_SQL_Running: Yes
       Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
     Slave_SQL_Running_State: Slave has read all relay log; waiting for more updates
          Retrieved_Gtid_Set: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983
           Executed_Gtid_Set: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:1-8


docker run --network mysql57-docker-gtids_db-network go-gtids -s 172.25.0.3 -t 172.25.0.2 -fix
[+] Source -> 172.25.0.3 gtid_executed: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:1-4
[+] server_uuid: 874d7e24-2292-11ef-bc48-0242ac190003
[+] Target -> 172.25.0.2 gtid_executed: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:1-8
[+] server_uuid: c04d4193-2292-11ef-bcdd-0242ac190002
[-] Errant Transactions: c04d4193-2292-11ef-bcdd-0242ac190002:5-8
[-] Errant Transaction Found in Log Name: mysql-bin.000003
Applied entry: c04d4193-2292-11ef-bcdd-0242ac190002:5
Applied entry: c04d4193-2292-11ef-bcdd-0242ac190002:6
Applied entry: c04d4193-2292-11ef-bcdd-0242ac190002:7
Applied entry: c04d4193-2292-11ef-bcdd-0242ac190002:8



mysql --defaults-group-suffix=_replica1 -e "show slave status\G" | awk -v RS='\n ' '
{
    if ($1 ~ /Master_Host|Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master|Retrieved_Gtid_Set|Executed_Gtid_Set/) {
        split($0, a, ": ");
        print a[1] ": " substr($0, index($0, a[2]));
    }
}'
                 Master_Host: 172.25.0.3
            Slave_IO_Running: Yes
           Slave_SQL_Running: Yes
       Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
     Slave_SQL_Running_State: Slave has read all relay log; waiting for more updates
          Retrieved_Gtid_Set: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:5-8
           Executed_Gtid_Set: 874d7e24-2292-11ef-bc48-0242ac190003:1-3983,
c04d4193-2292-11ef-bcdd-0242ac190002:1-8


</pre>