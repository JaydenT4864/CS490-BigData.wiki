# Lesson Title: Apache Spark II

### Lesson Description: Apache Spark Practice

### Lesson Overview: 
Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing.

## 1. Merge Sort Algorithm

Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.

![](https://cdn.discordapp.com/attachments/623293780837138433/635973489559339028/unknown.png)

Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
**Create Random list of integer**

`def randlist(count: Int, max: Int): Seq[Int] =
    for (x <- 1 to count) yield scala.util.Random.nextInt(max)`

**Sort By Key**
* Sample stage: Sample the data to create a range-partitioner that will result in an even partitioning.
* “Map” stage: Write the data to the destined shuffle bucket for reduce stage.
* “Reduce” stage: Get the related shuffle output and merge/sort on the specific partition of the dataset.
**CODE**

![](https://cdn.discordapp.com/attachments/623293780837138433/638482673341300746/unknown.png)

**Out Put**
![](https://cdn.discordapp.com/attachments/623293780837138433/638482243118956589/unknown.png)

## 2. Depth First Search

Implement Depth First Search in Graph in Apache Spark [Source](https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13)

**MAIN FUNCTION**
![](https://cdn.discordapp.com/attachments/623293780837138433/638479178077044766/unknown.png)

**DFS result output code**


`   val dfsresult1 = DFS(1, g)
    println("DFS Output", dfsresult1.mkString(","))

    val dfsresult2 = DFS(2, g)
    println("DFS Output", dfsresult2.mkString(","))

    val dfsresult3 = DFS(3, g)
    println("DFS Output", dfsresult3.mkString(","))

    val dfsresult4 = DFS(4, g)
    println("DFS Output", dfsresult4.mkString(","))`

![](https://cdn.discordapp.com/attachments/623293780837138433/638481136267296787/unknown.png)

