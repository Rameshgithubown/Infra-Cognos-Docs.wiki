# **Error Summary:**
Unable to start cognos and content manage failed testing and db2InitTest_db2 failed initializing.

**Actual Error:**

[Content Manager database connection]

[ ERROR ] The database connection failed.

[ ERROR ] Content Manager is unable to initialize the content store by using the initialization file "/opt/ibm/cognos/analytics/configuration/schemas/content/db2/dbInitTest_db2.sql". Review the configuration for the content store database in IBM Cognos Configuration to ensure that the settings are correct. Verify that the account used to access the content store is still valid by checking the status of the password and account permissions. Verify that the account that Content Manager uses has sufficient permissions to create, to connect to, and to initialize the file contents in the database.

Content Manager database connection]

[ ERROR ] The database connection failed.

[ ERROR ] Content Manager is unable to connect to the content store. Verify that the database connection properties in the configuration tool are correct and that when you test the connection, the test is successful

![cogconfig-error](https://github.ibm.com/Infra-Support-Help/Infra-Cognos-Docs/blob/master/Screenshot01.png)

No use of replacing new db2initTest_db2.sql file from other server and no use of delete and it won’t recreate instead lead to give another new error. 
Tried multiple restart both server and cognos, no luck

**Cause:**

Finally realized the issue is in content store tablesize is full. 

**Fix/Solution:**

Archiving the old report is the best solution for this above error.

So decided to alter and reindex the content store DB (CMBURST) as per below guide.  Refer point (g) convert to a LARGE table space

**Reference Links:**

https://www.ibm.com/support/pages/db2-how-can-i-solve-table-space-full-situation

https://knowledge.broadcom.com/external/article/155826/how-to-check-the-usage-of-the-db2-table.html

https://www.ibm.com/support/pages/database-connection-failed-content-manager-unable-initialize-dbinittestoraclesql-when-testing-content-store-connection-inside-cognos-configuration

# a) Alter the tablespace from Regular to Large using the below command

db2 alter tablespace dmstbsp2 convert to large

Re check the tablespace is now changed from Regular to Large using the below command

db2 connect to CMBURST

db2 get database configuration

db2 get db config for cmburst | grep -i logfilsiz

db2 list tablespaces show detail

db2 list tablespace containers for 5 show detail

df -k /home/db2inst1/db2inst1/NODE0000/CMBURST/T0000005/C0000000.USR

db2 quiesce db immediate

db2 unquiesce db immediate

db2 connect to CMBURST

db2 alter tablespace TSN_REG_CMBURST convert to large

db2 list tablespaces show detail

# b) Now do the reindex using the below command.

This command will create file > reorg_index.db2

db2 -x "SELECT 'REORG INDEXES ALL FOR TABLE '||TRIM(TABSCHEMA)||'.'||TRIM(TABNAME)||';' from SYSCAT.TABLES where TBSPACE='TSN_REG_CMBURST' and TYPE='T'" > reorg_index.db2

tablespace name – TSN_REG_CMBURST

more reorg_index.db2

db2 -svtf reorg_index.db2

db2 -vtf reorg_index.db2   → correct command 

db2 terminate   →  without fail

Now try check form cognos and check able to start and able to connect content manager without failing.

db2 list active databases

db2 activate database CMBURST

db2 UNQUIESCE DB CMBURST

Try connect content store from cognos server from db2 client using user cognos and password 

=============================== END ================================
