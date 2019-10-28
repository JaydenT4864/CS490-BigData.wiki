# 1. Film Dataset:
[https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv](https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv)


## Query 1: Using OR operator

To print movie name, director and release date where genre is bollywood or thriller from top 750 records and print in ascending order of movie name.

![](https://cdn.discordapp.com/attachments/623293780837138433/638485274048856068/111.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638485362422972422/112.png)


## Query 2: Range queries

To select the movie name, director and release date which got released before 2006-11-30.

![](https://cdn.discordapp.com/attachments/623293780837138433/638485532170780711/121.png)
![](https://cdn.discordapp.com/attachments/623293780837138433/638485607685029899/122.png)

## Query 3: Boost Queries
To select the movie name, director and release date from top 650 records where series contains "Lee".

![](https://cdn.discordapp.com/attachments/623293780837138433/638485768226078740/131.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638485878104260608/132.png)

## Query 4: Fuzzy search

To do fuzzy search on the word "khjgjvh".
![](https://cdn.discordapp.com/attachments/623293780837138433/638486092827590692/141.png)

Fuzzy Search on the word "Earnhradt".
![](https://cdn.discordapp.com/attachments/623293780837138433/638486249492971530/142.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638486429038542873/143.png)

## Query 5: Proximity Search

A proximity search looks for documents where two or more separately matching term occurrences are within a specified distance

To do proximity search on the words "Crimson" and "Apocalypse" with 1 as distance.
![](https://cdn.discordapp.com/attachments/623293780837138433/638486638955331603/151.png)

To do proximity search on the words "Crimson" and "Apocalypse" with 10 as distance.
![](https://cdn.discordapp.com/attachments/623293780837138433/638486748095053835/152.png)

![](https://media.discordapp.net/attachments/623293780837138433/638486847428755458/153.png)

## 2. Execute 5 queries on the Books Dataset:
# Books Dataset:

[https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv](https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv)

## Query 1: Using AND Operator

To print book name, author name, genre, and price of fantasy books written by George R. R. Martin from the first 5 records and print it in ascending order.

![](https://cdn.discordapp.com/attachments/623293780837138433/638487198374559744/211.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638487263990513764/212.png)

## Query 2: Range Queries

To select the book name, price, and author where its price is between 5$ and 7$.


![](https://cdn.discordapp.com/attachments/623293780837138433/638487514147061801/221.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638487608384815125/222.png)

## Query 3: Boost Queries

To select books from top 10 records where series contains "Chronicles".

![](https://cdn.discordapp.com/attachments/623293780837138433/638487958214672394/231.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638488065299578881/232.png)

## Query 4: Fuzzy Search

To do fuzzy search on the word "hdsin".

![](https://cdn.discordapp.com/attachments/623293780837138433/638488216307236877/240.png)

To do fuzzy search on the word "Georeg".
![](https://cdn.discordapp.com/attachments/623293780837138433/638488326839730176/241.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638488401409998869/242.png)

## Query 5: Proximity Search

A proximity search looks for documents where two or more separately matching term occurrences are within a specified distance
To do proximity search on the words "Nine" and "Amber" with 1 as distance.

![](https://cdn.discordapp.com/attachments/623293780837138433/638488595967115294/250.png)

To do proximity search on the words "Nine" and "Amber" with 2 as distance.
![](https://cdn.discordapp.com/attachments/623293780837138433/638488701877485573/251.png)

![](https://cdn.discordapp.com/attachments/623293780837138433/638488801374896149/252.png)



