# Lesson Title: Data Frame and SQL 
 
## Lesson Description: Distributed Collection of Data 

## Lesson Overview:  

* • Data frames 
* • Construction of Data Frames 
* • SparkSQL 
* • Transformation 
* • Laziness 
* • Actions 
* • Basic Commands on Data frames 
* • Basic commands of SQL on Data frames 

**Dataset:** [ https://umkc.box.com/s/tg08jqi9circsjpycwxoujnux85kbxw6 ]( https://umkc.box.com/s/tg08jqi9circsjpycwxoujnux85kbxw6 )

## DataFrames & SQL in Scala/Pyspark 

Consider the dataset attached above: 
References:
[https://stackoverflow.com/questions/51689460/select-specific-columns-fromspark-dataframe ](https://stackoverflow.com/questions/51689460/select-specific-columns-fromspark-dataframe )
[https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-aggregatefunctions.html ](https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-aggregatefunctions.html )

[Howt o read CSV into datafram](https://stackoverflow.com/questions/29704333/spark-load-csv-file-as-dataframe )


## Part 1:
##

1) Import the dataset and create data frames directly on import.
![](https://cdn.discordapp.com/attachments/623293780837138433/638547833024151553/unknown.png)
OUTPUT
![](https://cdn.discordapp.com/attachments/623293780837138433/638548383178424332/unknown.png)

2) Save data to file.
` df.write.csv("output")`

OUTPUT
![](https://cdn.discordapp.com/attachments/623293780837138433/638548939527815189/unknown.png)

3) Check for Duplicate Records in the dataset.

![](https://cdn.discordapp.com/attachments/623293780837138433/638549464788893716/unknown.png)
OUTPUT: They shows empty because there is no duplicate in the survey table.
![](https://cdn.discordapp.com/attachments/623293780837138433/638549753520586753/unknown.png)

4) Apply Union operation on the dataset and order the output by Country Name alphabetically.  

The way we do this is split the survey table to 2 table by Gender. 

![](https://cdn.discordapp.com/attachments/623293780837138433/638550574224113665/unknown.png)


OUTPUT:
![](https://cdn.discordapp.com/attachments/623293780837138433/638550217729245194/unknown.png)


5) Use Groupby Query based on treatment.
![](https://cdn.discordapp.com/attachments/623293780837138433/641050159475720195/unknown.png)

OUTPUT:
![](https://cdn.discordapp.com/attachments/623293780837138433/641049948460417029/unknown.png)



## Part 2:
##

1. Apply the basic queries related to Joins and aggregate functions (at least 2) 
![](https://cdn.discordapp.com/attachments/623293780837138433/641053873926045706/unknown.png)

Output
![](https://cdn.discordapp.com/attachments/623293780837138433/641053588902117376/unknown.png)




## Part 3: Bonus
1. Write a parseLine method to split the comma-delimited row and create a Data frame. 

I use pyspark to solve this problem.

![](https://cdn.discordapp.com/attachments/623293780837138433/641056229770133537/unknown.png)


