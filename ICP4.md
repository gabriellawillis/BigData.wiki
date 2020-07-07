# Tasks
## Create Hive Tables and Perform Queries for Use Case based on Petrol Data
**a) CREATE petrol table and load data.**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1a%20create%20petrol%20table.png)

**b) SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT desc limit 10;**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1b%20select%20.png)

**c) SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT limit 10;**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1c.png)

**d) List all distributors who have this difference, along with the year and the difference which they have in that year.**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1d.png)

**e) Sort By**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1e%20Sort%20By.png)

**f) Cluster By**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1f%20Cluster%20By.png)

**g) Distribute By**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part1/1g%20distribute%20by.png)


## Create Hive Tables and Perform Queries for Use Case based on Olympics Data

**a) Create Olympic table and load data:**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2a%20olympic%20load%20data.png)

**b) select country, SUM (total) from olympic where sport = “Swimming” GROUP BY country;**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2b.png)

**c) select year, SUM(total) from olympic where country = “India” GROUP BY year;**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2c.png)

**d) select country, SUM(total) from olympic GROUP BY country;**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2d_1.png)
![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2d_2.png)
![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2d_3.png)

**e) select country, SUM(gold) from olympic GROUP BY country;**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2e_1.png)
![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2e_2.png)
![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2e_3.png)


**f) Which country got medals for Shooting, year wise classification?**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2f_1.png)
![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2f_2.png)
![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part2/2f_3.png)


## Create Hive Tables and Perform Queries for Use Case based on Movielens

**a) Create 3 tables called movies, ratings and users. Load the data into tables**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part3/3a.png)

**b) List all movies with genre of movie is “Action” and “Drama”**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part3/3b.png)

**c) List movie ids of all movies with rating equal to 5.**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part3/3c.png)

**d) Find top 11 average rated "Action" movies with descending order of rating.**

![](https://github.com/gabriellawillis/BigData/blob/master/ICP4/part3/3d.png)

