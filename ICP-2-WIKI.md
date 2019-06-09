## PROBLEM STATEMENT
1.Counting the frequency of words in the given input with MapReduce algorithm. 
2.Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm. 
 
## FEATURES
Technologies like Java, eclipse IDE are used to perform a wordcount program on a text file. The code is written in Java programming language. Also, A java program that categorizes even and odd numbers in a given input file and counts the total number of even and odd numbers.
## CONFIGURATIONS
Eclipse which is already pre-installed in cloudera is used. However, A few external jars are imported. Some of them include mapreduce and commons jar.
## Approach
Question1) This is a wordcount program. Mapper and Reducer classes work is as follows: In mapper class, Strings in the file are tokenized into multiple tokens. Later, these tokens value is assigned as 1 and passed to reducer class. This reducer class aggregates the strings and makes the count of words. 

## **INPUT**
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP2files/input%20a.PNG)

## **OUTPUT**
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP2files/output%20a.PNG)

Question2) In this program, the mapper class splits the numbers in the text file into even and odd category and passed to reducer class. In reducer class, aggregation is done and count is done.

## **INPUT**
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP2files/input%20b.PNG)
## **OUTPUT**
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP2files/Output%20b.PNG)


## REFERENCES
1.	http://www.shabdar.org/hadoop-java/138-how-to-create-and-run-eclipse-project-with-a-mapreduce-sample.html
2.	http://discuss.itversity.com/t/mapreduce-question/5038/2
3.	https://www.ibm.com/developerworks/community/blogs/d9a07ec3-11e2-467d-b758-6861c4cb1d44/entry/Programming_in_hadoop_using_eclipse_WordCount?lang=en
   
