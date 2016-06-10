Using Qualtrics' output for analysis can be difficult, simply because frequently the data is separated from its meaning. To do something about this, this package contains many functions that combine together to help users reshape their data for use with statistical analysis software. Tableau is strongly in mind here. 

To reshape data, have your response set in CSV format and your Qualtrics survey file (QSF file format) on hand. 
We'll start with using the `get_setup()` command. 
![get_setup() asking for csv](https://i.imgur.com/iSYirzz.png)

In Rstudio this will prompt us to choose the survey file, then the response file. If you're using the R console, it will ask you to provide the file path. 
After you upload each, it will tell you that it has made several variables globally available. 
![get_setup() notice of new globally available variables](https://i.imgur.com/y2tv7jc.png)

The `lean_responses()` function defaults to grabbing the blocks and responses from the global scope when none are provided as arguments. Running the command `write.csv(lean_responses(), row.names=FALSE, file="~/Desktop/example.csv")` saves the output data frame from lean_responses() to a file on my desktop. 
![generating the lean responses as a csv](https://i.imgur.com/LfUOwe8.png)

You can see what the output looks like here:
![lean responses csv output in excel](https://i.imgur.com/fbcWNrm.png)

Reshaping the data is certainly helpful, but there's more we can do with `lean_responses()`. If lean_responses is given a list of response column names as an argument, it reshapes the data and then merges those response columns in as panel data. This is useful for giving more context to a response. At Tufts OIRE, a common example is using a respondent's school year as panel data, and then splitting the results by school years to create reports on each year's students and their responses. 

Using a different example survey, I list the names of the response columns to see what my options are. I choose the V10 and Q2_1 columns as examples, where the V10 column is whether a survey respondent finished the survey or not, and the Q2_1 column which is part of a multiple answer question. 
![names of response columns](https://i.imgur.com/RqmwXgQ.png)
![writing the lean responses with V10 and Q2_1 as panel data](https://i.imgur.com/aeYzaCE.png)

Below is what the resulting columns look like in Excel:
![panel data output in excel](https://i.imgur.com/FgsCA1N.png)