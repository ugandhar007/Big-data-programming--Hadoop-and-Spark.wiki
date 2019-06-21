# Sqoop is a tool designed to transfer data between Hadoop and relational database servers. It is used to import data from relational databases such as MySQL, Oracle to Hadoop HDFS, and export from Hadoop file system to relational databases.
#  Sqoop advantage 
###  Sqoop can execute the data transfer in parallel, so execution can be quick and more cost effective.

 ## step1:Initialize mysql service and list the existing database.![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/1.PNG)

## Use db1 : ![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/2.PNG)

Create Table :- ![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/3.PNG)

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/3.PNG)

## Connecting to mysql service and importing AND exporting table to target-dir in hadoop.![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/5%20Export.PNG)

## Now we have use hive import command to transfer a table to hive warehouse directly.![]
(https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/ICP5_HIVE%20IMPORT1.png)

## we can go into the the hive warehouse directory to confirm.
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/HIVE%20DIRECTORY.png)

## Hive contains some special queries which can be performed on data (analyze table compute statistics is one.
Different information can be obtained by using these quering 
Number of hdfs reads and writes. 2.Number of rows,total size and raw data size.

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/stastics.png)

## Finding word count using nested select query.

(https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/word-count.png)

##  specific patterns can be find using like key word.The output is shown ![](We can also find specific patterns using like key word.The output of the query is:)
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP5/pattern.png)
