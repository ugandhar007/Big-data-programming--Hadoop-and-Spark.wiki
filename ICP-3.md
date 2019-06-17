## Advanced MapReduce Algorithm-MatrixMultiplication.
# 
After completion of basic word count algorithms we have moved on to advanced algorithms.

One such algorithm was to multiply matrices of any dimension.

Algorithm has been applied to emit (i,k) from mapper as keys and values contains matrix name index j and value of given matrix at specific index based on i,j and k.

Java programs by the names Map.java, Reduce.java and MatrixMultiplication1.java

Map.java 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP%20-%203/Java%20code.PNG)

Create input file of form name,i,j,aij--->where aij corresponds to value at i,j. 

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP%20-%203/input.png)

## Output file
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP%20-%203/ICP%20-3%20Capture.PNG)
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/ICP%20-%203/Output.PNG)