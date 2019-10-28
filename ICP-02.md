# Objectives
1. Counting the frequency of words in the given input with MapReduce algorithm.
2. Counting the frequency of words in given text file that starts with letter ‘a’.
3. Bonus Question: Determine the prime number in input and print number only once.

# Concept
We have mapReduce in Hadoop where mapReduce split input files into blocks. By splitting the input files it helps us to process vasts amounts of data in-parallel on large clusters. Usually mapReduce works in key-value pairs and it has Mappers to filter and transform the input data and Reducers to aggregate mappers output as described below in the image.
[https://www.tutorialspoint.com/hadoop/hadoop_mapreduce.htm](https://www.tutorialspoint.com/hadoop/hadoop_mapreduce.htm)
Mapper process the input data and creates several small chunks of them.

Reducer is the combinations of the shuffle and reduce stage. It produces new set of output, which will be stored in the HDFS

##1. Counting the frequency of words in the given input with MapReduce algorithm

**Source Code**
![](https://cdn.discordapp.com/attachments/623293780837138433/638497117928685578/question-1.png)

### Algorithm

for every key:
we keep a variable called sum.
and sum is incremented if the key is repeated.
At last sum is written to a output file.

**Output**
![](https://cdn.discordapp.com/attachments/623293780837138433/638497321478520875/question-1-output.png)

## 2. Counting the frequency of words in given text file that starts with letter ‘a’

Code
![](https://cdn.discordapp.com/attachments/623293780837138433/638497477368217651/question-2.png)

### Algorithm
for every key:
we keep a variable called sum.
and sum is incremented if the key starts with 'a' and is repeated.
At last sum is written to a output file.

### Output
![](https://cdn.discordapp.com/attachments/623293780837138433/638497641784934406/question-2-output.png)

## 3. Extra question

![](https://cdn.discordapp.com/attachments/623293780837138433/638497728523141131/question-3.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638497891643817998/question-3-output.png)