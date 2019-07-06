# why spark 
The advantages of Spark over hadoop is Spark executes much faster by caching data in memory across multiple parallel operations, whereas MapReduce involves more reading and writing from disk, Spark is especially useful for parallel processing of distributed data with iterative algorithms

# Objective of ICP

1.Merge Sort AlgorithmMerge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.
Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
2.Breadth First SearchImplement Breadth First Search in Graph in Apache Spark

# Approach
# input with words 

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-1/module%202%20task%201%20input.PNG)

The code snippet to perform the actions and transformations is seen below 



![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-1/module%202%20task%201%20code.PNG)

In the above code, The text file containing words is taken as the input . Based on the given regular expression, Word wise count is made and is generated as an output.Now transformations are actions are done on the datasets . 

The following is the screenshot for the output

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-1/moduel%202%20task%201%20output.PNG)

# Task 2:- This is to perform Secondary sorting
A secondary sort problem relates to sorting values associated with a key in the reduce phase. Sometimes, it is called value-to-key conversion. The secondary sorting technique will enable us to sort the values (in ascending or descending order) passed to each reducer.
# Our input Data
 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-1/task%202%20module%201%20input.PNG)

The input data is taken as the text file and it is splitted by lines and now applying the actions and transformations on the flatap

# Code snippet :-

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-1/module%202%20task%202%20code.PNG)

# output:-

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-1/module%202%20task2%20output.PNG)

