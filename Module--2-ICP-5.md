# PROBLEM STATEMENT
### 1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.2.Concatenate chunks into list & convert to DataFrame3.Remove duplicates4.Name Columns5.Output DataFrame6.Create vertices7.Show some vertices8.Show some edges9.Vertex in-Degree10.Vertex out-Degree11.Apply the motif findings.

# Approach
1.Download the 3 jar files that are given 

## Check weather the files are uploaded by using the following command 
2.pyspark2 --packages  graphframes:graphframes:0.5.0-spark2.0-s_2.11
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/spark%20version.PNG)
## Check the version for spark following command 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/spark%20version%202.PNG)
## Next we have to update the build.sbt with the scala  version and dataframes 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/build.sbt.PNG)

Part : 1
## 1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/Import.PNG)
OUTPUT :- 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/1.OUTPUT.PNG)

## 2.Concatenate chunks into list & convert to DataFrame
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/concat.PNG)
oUTPUT

## 3.Now we have to remove the duplicates in order to make the columns unique
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/Drop%20duplicates.PNG)

## 4.Now vertices and edges are needed to be created and change the name columns: Output vertices and edges by using the following commands
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/create%20vertices%20%2C%20edges%20and%20name%20colums.PNG)
OUTPUT:-
## Vertices
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/OUTPUT2.PNG)
## Edges
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/output3.PNG)

## 5.The vertix indegree and out degree 
For a directed graph and a vertex , the Out-Degree of refers to the number of arcs incident from. The In-Degree of refers to the number of arcs incident to . That is, the number of arcs directed towards the vertex 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/Vertix%20in%20degree%20and%20out%20degree.PNG)
OUTPUT
## Indegree
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/indegree1.PNG)
## Out Degree
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/outdegree.PNG)

## 6.Now we need to apply the motif finding 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module%202%20ICP%20-5/motif%20finding.PNG)







