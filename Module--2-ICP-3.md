# Problem statement 
1.Import the dataset and create data framesdirectly on import. 2.Save data to file.3.Check for Duplicate records in the dataset.4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 5.Use Groupby Query based ontreatment.Part –2:1.Apply the basic queries related to Joins and aggregate functions (at least 2)2.Write a query to fetch 13th Row in the dataset. 

# Approach :- 

##  1.Data Set is given in the ICP and we have to import the dataset and create a data frame and how it is done shown below 

![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture1.PNG)

##  2.After importing the data set now we have to save the dataset in the data frame and it is shown below
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture2.PNG)

## 3.Checking for thd duplicates is done by using the following query first  dropped the duplicates and check the count i find out the count is same before and after dropping the duplicates so there are no duplicates available in the given data set


![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture3.PNG)
## 4.checking weather the count > 1 to find out duplicates but no duplicates are found as it is shown null
 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture4.PNG)

##  5.The union operation is done on two data frames,I have taken the same data set and created two data frames and performed the union operation on it
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture5.PNG)

##  6.Order by Country for the dataset
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture6.PNG)

# Part 2:-
# Queries related to Aggregate functions
## The Count and Average functions are used for the dataset after first creating a temp view which is survey
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture7.PNG)

## Fetching the 13th row in the dataset for this we use the take function 
![](https://github.com/ugandhar007/Big-data-programming--Hadoop-and-Spark/blob/master/Module-2%20ICP-3/Capture8.PNG)