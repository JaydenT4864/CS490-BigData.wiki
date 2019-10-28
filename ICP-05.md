# 1. Verifying Sqoop and MySQL installation

**1. Sqoop Verification
`[cloudera@quickstart ~]$ sudo service mysqld start
[cloudera@quickstart ~]$ myql -uroot -pcloudera`

![](https://cdn.discordapp.com/attachments/623293780837138433/638489430994190336/00.png)
** 2. MySQL Verification

`[cloudera@quickstart ~]$ sqoop-version`

![](https://cdn.discordapp.com/attachments/623293780837138433/638489564633366547/01.png)

# 2. Use Sqoop to import and export mySQL Tables to HDFS.

**Import MySQL tables into HDFS: Create a new table and import it to HDFS using sqoop.**
**Step 1: List databases already in MySQL:**
![](https://cdn.discordapp.com/attachments/623293780837138433/638489831642628143/02.png)

**Step 2: Create a new database named ICP_5:**
![](https://cdn.discordapp.com/attachments/623293780837138433/638490030159167499/03.png)

**Step 3: Set the created database as your current database:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638490225999478876/04.png)

**Step 4: Create a new table called student:**


![](https://cdn.discordapp.com/attachments/623293780837138433/638490375501119518/10.png)

**Step 5: Insert some data into the student table:**

NOTE: you will get error if you repeat the studentId because studentId is the primary key and it can't be null.

![](https://cdn.discordapp.com/attachments/623293780837138433/638490548541325312/11.png)

**Step 6: Print the table and make sure the values are inserted:**
![](https://cdn.discordapp.com/attachments/623293780837138433/638490675783925770/12.png)

**Step 7: We have our table in mysql and now, we need to push it to the hdfs using sqoop :**

![](https://cdn.discordapp.com/attachments/623293780837138433/638490829278806026/13.png)
![](https://cdn.discordapp.com/attachments/623293780837138433/638490898317049876/14.png)

**Step 8: Check in the pushed folder in hdfs:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638491037056106516/15.png)


![](https://cdn.discordapp.com/attachments/623293780837138433/638491105935228950/16.png)

**Step 9: Print the content inside the pushed file:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638491220674347028/17.png)


Export tables in HDFS to MySQL: Create a new table and export data in HDFS into MySQL using sqoop.
**Step 10: Create a new table called student_exported_from_hadoop:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638491366774538268/18.png)

**Step 11: Export data from HDFS into MySQL:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638491476510244864/19.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638491554465710100/110.png)


**Step 12: Verify whether the hdfs data is successfully exported to newly created table in MySQL:
**

![](https://cdn.discordapp.com/attachments/623293780837138433/638491709382066221/112.png)

# 3. Create Hive Tables, Use Sqoop to import and export tables to Relational Databases

**Create a table in HIVE**

**Step 1: List existing tables in HIVE:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638491878404128788/201.png)
**Step 2: Create a new table called stocks:**
![](https://cdn.discordapp.com/attachments/623293780837138433/638492041944498186/204.png)

**Step 3: Verify whether table has been created:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638492149767340035/205.png)

**Step 4: Load data from local csv file to the created hive table:
hive> load data l**

![](https://cdn.discordapp.com/attachments/623293780837138433/638492255081988098/206.png)

**Step 5: Verify whether the data has been imported:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638492365761282060/207.png)
**Step 6: Verify the table inside HDFS:**
`[cloudera@quickstart ~]$ hadoop fs -ls /user/hive/warehouse/`
**Create a table in MySQL**
**Step 7: Create a table in MySQL:**
![](https://cdn.discordapp.com/attachments/623293780837138433/638492865340768277/209.png)

**Export hive table into MySQL**
**Step 8: Export hive table into created MySQL table using sqoop:**
![](https://cdn.discordapp.com/attachments/623293780837138433/638493034547380275/211.png)

**Step 9: Verify the exported data from HDFS in MySQL:**

![](https://cdn.discordapp.com/attachments/623293780837138433/638493136842260501/212.png)
# 4. Perform three queries from database
## Query-1: Statistics Queries:
**What is Statistics?**
Statistics is the discipline that concerns the collection, organization, displaying, analysis, interpretation and presentation of data. In applying statistics to a scientific, industrial, or social problem, it is conventional to begin with a statistical population or a statistical model to be studied.

**Statistics Query Example: To select months where the standard deviation of stocks are less than 1.5M.**
![](https://cdn.discordapp.com/attachments/623293780837138433/638493340194701363/q1.png)
# Query-2: WordCount Queries:
**What are WordCount Queries?**
If you want to get the number of words in a column like:

        count the length of the column
        count the spaces in column
**WordCount Query Example: Find months in the year between 1984 and 1986 where several stocks in that month are not recorded for all the days.**
![](https://cdn.discordapp.com/attachments/623293780837138433/638493603110453288/q2.png)

# Query-3: Identifying Pattern Queries:

**What are Identifying Pattern Queries?**

SQL pattern matching allows you to search for patterns in data if you don't know the exact word or phrase you are seeking. This kind of SQL query uses wildcard characters to match a pattern, rather than specifying it exactly. For example, you can use the wildcard "C%" to match any string beginning with a capital C.

**Identifying Pattern Query Example: To find years in the 21st century where the average of stocks is exactly 10M.**

![](https://cdn.discordapp.com/attachments/623293780837138433/638493848376573954/q3.png)