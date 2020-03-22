# Part 2 (Map Reduce - YoutubeDataset)
## Problem Statement 1
## Input
* Mapper reads every line of the dataset and splits the line by tab ("\t") and creates a sting array called col[]. If the length of the array is greater than 4, so I dont get index out of bound exception, I get the col[3] and set as category and write the output as (category, one). Basically, for each line I get the category and set its value to 1. For example, (Entertainment, 1). 
* Reducer reads all the output from the mapper and sums the result up by category. It writes the output as (key, result), where result is the summation of values for each categories. Basically, it sums up all the values for each key (category). For example, (Entertainment, 908). Main method sets mapper, reducer, input path, output path, output key and output value. 
* To execute my map reduce algorithm, first I created a jar file. I then created a directory BDPLab1/input in my HDFS and put the youtube dataset in there. 
* I ran the mapreduce with below command and it successfully completed and produced the result in the outputProb1 directory. However, the result wasn't sorted by the value.
* As the requirement was to list top 5 categories with maximum number of videos uploaded, I needed the result to be sorted by the values and only display top 5. I executed this command to get the desired result `hadoop fs -cat /user/cloudera/BDPLab1/outputProb1/part-r-00000 | sort -t$'\t' -K2 -nr | head -n5 > result.txt`. This command reads the output from mapreduce, sorts it by values, displays top 5 and writes it to the results.txt file. 

