Welcome to the Lab1 wiki!

This is the first lab of the this course. In this lab, we do the basic task of counting the number of sentences and displaying the sentences in sorted order using Apache Spark. 
First, we read the textfile using **sc.textfile** and create an RDD. **Flatmap()** transformation is used as we split the sentences using "." as the splitter. We then use **sortBY()** feature provided by spark to sort the string. Once all is done, we can use count() function to count the number of sentences. We can loop the RDD and display the sorted sentences.