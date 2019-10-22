# Lesson Title: Apache Spark II

### Lesson Description: Apache Spark Practice

### Lesson Overview: 
Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing.

## 1. Merge Sort Algorithm

Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.

![](https://cdn.discordapp.com/attachments/623293780837138433/635973489559339028/unknown.png)

Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.

**Sort By Key**
* Sample stage: Sample the data to create a range-partitioner that will result in an even partitioning.
* “Map” stage: Write the data to the destined shuffle bucket for reduce stage.
* “Reduce” stage: Get the related shuffle output and merge/sort on the specific partition of the dataset.



## 2. Depth First Search

Implement Depth First Search in Graph in Apache Spark [Source](https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13)