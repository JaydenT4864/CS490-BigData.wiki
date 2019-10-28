### **Objectives**

Create a Map-Reduce program to perform the task of matrix multiplication

### **Algorithm**

**1. Concept:**

Let us say we have matrix A (pxq) and matrix B (qxr). A X B is summation of product of ith row in matrix A and ith column in matrix B.

![](https://cdn.discordapp.com/attachments/623293780837138433/638494365194387517/01.png)

### 2. Mapper

![](https://cdn.discordapp.com/attachments/623293780837138433/638494522392838155/02.png)

a. First step is to map all the elements in the matrix. To do that we take the matrix name and row, column information as key.
Format: (matrix name, row number, column number)
b. Second step is to store the matrix value as key.
Therefore key-value pair looks like this
((matrix name, row number, column number), matrix value)
Example: ((M, 0, 0), 1.0), ((M, 2, 1), 3.0)

### Mapper Code


![](https://cdn.discordapp.com/attachments/623293780837138433/638494658602729472/1.png)

### 3. Reducer
![](https://cdn.discordapp.com/attachments/623293780837138433/638494766220443653/03.png)

Coming to reducer part, this is where we are going to calculate the product matrix.

a. before multiply the matrix we need to change the order because order might be changed and we also dont know what has to be multiplied with what.

For Example: we have key-value pair like this for 3x2 and 2x3 matrices.
((A,0,0),1.0); ((A,0,1),2.0); ((A,0,2),2.0); ((B,0,0),1.0); ((B,1,0),2.0);

Now we dont what has to be multiplied. b. so we change the matrix like this.
((A,0,0),1.0); ((A,0,1),2.0); ((A,0,2),2.0); ((B,0,0),1.0); ((B,1,0),2.0); ((B,2,0),0.0);

is changed to
((A,1),1.0); ((A,2),2.0); ((A,3),2.0); ((B,1),1.0); ((B,2),2.0); ((B,3),0.0);

c. Now we can multiply the value where key is same for A and B.

**Reducer Code**
![](https://cdn.discordapp.com/attachments/623293780837138433/638495058752045096/2.png)
### 4. Job and Configuration Setup
a. number of arguments should be exactly 2. one for input and one for output. if it is not of 2 then we can say it is error.
b. configuration setup: set number of rows and number of columns in both the matrices to configuration.
c. set job instance.
d. set mapper class and reducer class.
e. set input and output formats.



![](https://cdn.discordapp.com/attachments/623293780837138433/638495200414531584/3.png)


**5. Run by parameters**
by setting configuration in run setup.
![](https://cdn.discordapp.com/attachments/623293780837138433/638495387354791955/4.png)

**Output**
![](https://cdn.discordapp.com/attachments/623293780837138433/638495518661804042/5.png)
### **6. By creating jar file and using HDFS**

**a. create jar file**

![](https://cdn.discordapp.com/attachments/623293780837138433/638495862838001694/6.png)

** b. Pushing the input file to HDFS**
![](https://cdn.discordapp.com/attachments/623293780837138433/638496122670809109/7.png)
**c. Run the jar file with hdfs file location as its parameter.**

![](https://cdn.discordapp.com/attachments/623293780837138433/638496240862232587/8.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638496310818897941/9.png)

** OUTPUT **

![](https://cdn.discordapp.com/attachments/623293780837138433/638496424811560984/10.png)

