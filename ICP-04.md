# Access to Hive and review the Hive tables
![](https://cdn.discordapp.com/attachments/491430082758311956/623287810597584916/Hive_access.png)


# In Class Exercise PART #1
**1) Hive database**

[https://drive.google.com/open?id=0B1QaXx7tpw3SMTBqLUQwX0lOWnM](https://drive.google.com/open?id=0B1QaXx7tpw3SMTBqLUQwX0lOWnM)

**2) Create Hive table**

create table petrol 
(`distributer_id STRING,distributer_name STRING,amt_IN STRING,amy_OUT STRING,vol_IN INT,vol_OUT INT,year INT`) row format delimited fields terminated by ‘,’ stored as textfile;
load data local inpath ‘/home/acadgild/Downloads/petrol.txt’ into table petrol;

![](https://cdn.discordapp.com/attachments/623293780837138433/623303165592469535/Hive_part1_1.png)

**3) The total amount of petrol in volume sold**

`SELECT distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623308781849411635/HIVE_Part1_2.PNG)
**4) The top 10 distributors ID's of selling petrol**

`SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;`
![](https://cdn.discordapp.com/attachments/623293780837138433/623309644252839947/hive_part1_3.PNG)
**5) Real time of top 10 distributer
`SELECT distributer_id,vol_OUTFROM petrol order by vol_OUT limit 10;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623310370790047744/hive_part1_4.PNG)

**6) The different between volumeIN and volumeOUT is illegal**

List all distributors who have this difference, along with the year and the difference which they have in that year. 
Hint: `(vol_IN-vol_OUT)>500`

`SELECT distributer_id, year FROM petrol where (vol_IN-vol_OUT)>500;`
![](https://cdn.discordapp.com/attachments/623293780837138433/623311794936741899/hive_part1_5.PNG)

# In Class exercise part #2

**1) Data set: Olympic Data analysis using Hive**
[https://drive.google.com/file/d/0B1QaXx7tpw3SaEE3bEFTQTMzNzg/view?usp=sharing](https://drive.google.com/file/d/0B1QaXx7tpw3SaEE3bEFTQTMzNzg/view?usp=sharing)

**2) Create a Hive table and loading data**

create table olympic (`athelete STRING,age INT,countrySTRING,year STRING,closing STRING,sport STRING,gold INT,silverINT,bronzeINT,total INT`) row format delimited fields terminated by ‘\t’ stored as textfile;

load data local inpath /home/acadgild/Downloads/olympic_data.csv’ into table olympic;

![](https://cdn.discordapp.com/attachments/623293780837138433/623312671529500702/hive_part2_1.PNG)

**3) Using the dataset list the total number of medals won by each country in swimming.**

`select country,SUM(total) from olympic where sport = “Swimming” GROUP BY country;
`

![](https://cdn.discordapp.com/attachments/623293780837138433/623313519726690306/hive_part2_2-1.PNG)

![](https://cdn.discordapp.com/attachments/623293780837138433/623313846215507978/hive_part2_2-2.PNG)
**4) Display the real-life number of medals India won year-wise**

`select year,SUM(total) from olympic where country = “India” GROUP BY year`

![](https://cdn.discordapp.com/attachments/623293780837138433/623314490510802954/hive_part2_3.PNG)

**5) Find the total number of medals each country won display the name along with total medals.**

`select country,SUM(total) from olympic GROUP BY country;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623315306831413309/hive_part2_4.PNG)

**6) Find the real-life number of gold medals each country won.**

`select country,SUM(gold) from olympic GROUP BY country;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623315962304921601/hive_part2_5.PNG)

**7) Which country got medals for Shooting, year wise classification?**

`select country, year from olympic where sport="Shooting" and total>0 GROUP BY year, country;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623318968752537637/hive_part2_6.PNG)


# In Class Exercise Part #3

**Data set `https://umkc.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x`**
Three datasets: 
1. Movies 
2. Users 
3. Ratings

**1) Create 3 tables called movies, ratings and users. Load the data into tables.**
### Movies table:
`create table movies (movie_ID INT, movie_Title STRING, genres STRING) row format delimited fields terminated by ',' stored as textfile;`

`load data local inpath '/home/cloudera/Downloads/movies.csv' into table movies;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623328553915908116/hive_part3_1.PNG)


###users table:

`create table users (user_ID INT, gender STRING) row format delimited fields terminated by ',' stored as textfile;`

`load data local inpath '/home/cloudera/Downloads/users.txt' into table users;`


![](https://cdn.discordapp.com/attachments/623293780837138433/623325104880746526/hive_part3_3.PNG)




###ratings table:

`create table ratings (user_ID INT, movie_ID INT, movie_Rating INT, timestamp STRING) row format delimited fields terminated by ',' stored as textfile;`

`load data local inpath '/home/cloudera/Downloads/ratings.csv' into table ratings;`

![](https://cdn.discordapp.com/attachments/623293780837138433/623333141440102401/hive_part3_2.PNG)



**2) For movies table: 
– List all movies with genre of movie is “Action” and “Drama”**

`select movie_title from movies where movie_genres like "%Action%" and movie_genres like "%Drama%";`

![](https://cdn.discordapp.com/attachments/623293780837138433/623331382307061777/hive_part3_4.PNG)

**3) For Rating table:
- List movie ids of all movies with rating equal to 5.**
![](https://cdn.discordapp.com/attachments/623293780837138433/623334046952587264/hive_part3_5.PNG)
`select movie_ID from ratings where movie_rating = 5;`

**4) Find top 11 average rated "Action" movies with descending order of rating.**
– ( Hint: Need to perform join operation on Movies and Ratings table)

`select movies.movie_ID, avg(ratings.movie_rating) avg_rating, movies.movie_title JOIN ratings on (movies.movie_ID = ratings.movie_ID AND movies like '%Action%') GROUP BY movies.movie_ID, movies.title order by avg_rating desc limit 11;`

# Reference

 A.Thusoo et al. Hive: a warehousing solution over a map-reduce framework. Proceedings of VLDB09', 2009. 

 Hadoop 2009: [http://www.slideshare.net/cloudera/hw09-hadoop-development-atfacebook-hive-and-hdfs](http://www.slideshare.net/cloudera/hw09-hadoop-development-atfacebook-hive-and-hdfs) 

 Facebook Data Team: [http://www.slideshare.net/zshao/hive-data-warehousing-analytics-onhadoop-presentation](http://www.slideshare.net/zshao/hive-data-warehousing-analytics-onhadoop-presentation)

Hive Examples: 

[https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5](https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5)

[https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf](https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf)