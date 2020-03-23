# Part 2 (Map Reduce - YoutubeDataset)
## Contributions
* Maroju, Jagadheesh (ClassId - 12) (Part 1 - MapReduce Facebook)
* Gomes, Paul (ClassId - 6) (Part 2 - MapReduce Youtube)
* Bollepalli, Sai (ClassId - 5) (Part 3 - Hive)
* Poluri, Praveen (ClassId - 14) (Part 4 - Solr)

## Introduction
In this lab, I attempt to solve to MapReduce problem utilizing Java language & MapReduce techniques. For the 1st problem, I figure out top 5 categories with maximum number if videos uploaded. 2nd problem identifies top 10 rated videos on YouTube. 

## Problem Statement 1
Find out what are the top 5 categories with maximum number of videos uploaded.
### Input
* Mapper reads every line of the dataset and splits the line by tab ("\t") and creates a sting array called col[]. If the length of the array is greater than 4, so I dont get index out of bound exception, I get the col[3] and set as category and write the output as (category, one). Basically, for each line I get the category and set its value to 1. For example, (Entertainment, 1). 
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/code1.PNG)
* Reducer reads all the output from the mapper and sums the result up by category. It writes the output as (key, result), where result is the summation of values for each categories. Basically, it sums up all the values for each key (category). For example, (Entertainment, 908). Main method sets mapper, reducer, input path, output path, output key type and output value type. 
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/code2.PNG)
* To execute my map reduce problem, first I created a jar file. I then created a directory BDPLab1/input in my HDFS and put the youtube dataset in there.
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/1.PNG) 
* I ran the mapreduce with the below command and it successfully completed and produced the result in the outputProb1 directory. However, the result wasn't sorted by the value.
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/2.PNG)
* As the requirement was to list top 5 categories with maximum number of videos uploaded, I needed the result to be sorted by the values and only display top 5. I executed this command to get the desired result `hadoop fs -cat /user/cloudera/BDPLab1/outputProb1/part-r-00000 | sort -t$'\t' -k2 -nr | head -n5 > result.txt`. This command reads the output from mapreduce, sorts it by values, displays top 5 and writes it to the results.txt file. 
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/3.PNG)
### Output
* This is the output I got after executing the map-reduce problem. Output has been displayed in Hue and we can observe here that the result is not sorted by value and it displaying all the records.
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/output1.PNG) 
* This is the result after running `hadoop fs -cat /user/cloudera/BDPLab1/outputProb1/part-r-00000 | sort -t$'\t' -k2 -nr | head -n5 > result.txt` command, which gives me top 5 categories with maximum number of videos uploaded.
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/output2.PNG)

## Problem Statement 2
Find the top 10 rated videos on youtube.
### Input
* For this problem, I took similar approach. Mapper reads each line and splits it by tab "\t" and creates an array named col[]. If the length of the array is greater than 7, it sets the 1st col as videoId. Then, I check if the col[6], which should be ratings, matches the regular expression ("//d+.+") (is a floating number). If it matches the regular expression, I convert it to float and set as ratings. I write the output as (videoId, ratings).
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/code3.PNG)
* Reducer reads the output from the mapper, keys as Text & values as FloatWritable. It counts the number of occurrences of each Keys and sums all values(ratings) for each Keys. Eventually, it divides the sum by count and gets the average ratings for each video and writes the output as (key, result).
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/code4.PNG)
* After that, I ran the map reduce with below command and it successfully completed.
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/4.PNG)
* Just like before, the result is not sorted by values. I executed this command to get the top 10 rated movies and saved it in resultProb2.txt. `hadoop fs -cat /user/cloudera/BDPLab1/outputProb1/part-r-00000 | sort -t$'\t' -k2 -nr | head -n10 > result.txt``
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/5.PNG)
### Output
* The result in Hue after executing the map-reduce problem.
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/output3.PNG)
* The final result
![](https://github.com/paul-gmz/BDP-Lab1/blob/master/Documentation/Screenshots/output4.PNG)
## Limitation/Issues
I didn't run into any issues while executing these MapReduce problems. I have done these problems against a youtube dataset but it would be interesting if it can be performed on live youtube  data.