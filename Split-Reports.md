Splitting reports allows users to create reports specific to 
particular subsets of respondents, namely those with matching
responses in a particular column of response data. This can be used
for studying the breakdown of responses across particular questions,
surveyed demographics information, or other meta-data included
in the Qualtrics response data. The `split_respondents` function 
allows users to create a list of `split_blocks` which contain
lists of blocks including questions and responses, where the 
responses have been filtered and subset into distinct 
respondent groups. `create_merged_response_column` allows users
to create a response column containing the information of 
multiple other columns which can be used to split the respondents
when more than one splitting criterion is necessary.

### Basic Example

```R
# Use get_setup or another method to import survey data into R.

# After importing survey data, use split_respondents to split 
# the blocks containing the survey's questions and responses into
# a list of split_blocks where each block contains respondents
# which all agree in their response in the "column_name" response
# column in the responses data. If 'already_loaded=TRUE' is 
# passed as a parameter, the split_respondents function 
# automatically pulls in data from the global environment such as
# survey, blocks, respondenses, questions, and more. Otherwise,
# those arguments can also be passed directly. Replace "column_name" 
# with the name of the column you would like to split the respondents across. 
split_blocks <- split_respondents(response_column = "column_name", 
                                  already_loaded = TRUE)

# The output_dir can be passed directly as a string representative
# of the path, or the choose.dir() method works on Windows to 
# use an interactive dialog box to choose a directory.
output_dir <- choose.dir()

# Since there are multiple survey structures in the list of 
# split_blocks, each containing a list of blocks with questions 
# and split responses inserted into them, to generate reports 
# we want to reports for each split_block within the split_blocks.
for (i in 1:length(split_blocks)) {
  split_block <- split_blocks[[i]]
  
  # generating split results tables
  html_2_pandoc(html=c(blocks_header_to_html(split_block), 
                       tabelize_blocks(split_block)), 
                file_name=paste0('results tables ', i, '.docx'),
                output_dir=output_dir)
  
  # generating split text appendices
  html_2_pandoc(html=c(blocks_header_to_html(split_block),
                       text_appendices_table(blocks, original_first_rows, flow)),
                file_name=paste0('text appendices ', i, '.docx'),
                output_dir=output_dir)
}
```


![lapply code block](http://i.imgur.com/Ondxcta.png)
![docx no 1](http://i.imgur.com/ptk9niy.png)


### Use with Multiple Columns

If you want to split based on multiple columns, you should use the `create_merged_response_column()` function. 
It takes as arguments a list of response column names that you'd like to use for splitting, the name you'd like to assign the column added to the responses, the question blocks, and the survey responses. If you don't include `question_blocks` or `survey_responses` they'll be automatically grabbed from the global scope. 

These are the parameters to `create_merged_response_column()`:
1. `response_columns` (character vector) [required]
2. `col_name` (string) [optional]
3. `question_blocks` (list) [optional]
4. `survey_responses` (data frame) [optional]

A workflow could look something like this:

```R
library(QualtricsTools)

# import survey and responses, and process them into blocks and questions
get_setup(headerrows=3)

# add a "split-by-program-and-gender" column to the responses, 
# where the respondents' answers to Q2 and Q5 are used to populate the column with 
# values like "Female + Arts and Sciences" if they responded "Female" to Q2 and "Arts and Sciences" to Q5. 
responses <- create_merged_response_column(c("Q2", "Q5"), "split-by-program-and-gender", blocks, responses)

# split the survey based on the new column
split_blocks <- split_respondents("split-by-program-and-gender")
    
# choose the desired output directory and write the split_blocks to reports
output_dir <- choose.dir()
lapply(split_blocks, function(x) html_2_pandoc(c(blocks_header_to_html(x),
    tabelize_blocks(x)), output_dir=output_dir))
```


### A Walkthrough

There are quite a few functions in the QualtricsTools package that can help you to split the respondents into different groups. The function most primarily helpful is the `split_respondents()` function.

The `split_respondents()` function takes three arguments:

1. `response_column` (character) [required] 
2. `already_loaded` (boolean) [optional] 
3. `headerrows` (integer) [optional] 

The `response_column` is the name of the response column that the respondents will be split based on. In the example below, I used "V9". 

The `already_loaded` boolean parameter is for telling function whether the `survey` and `responses` are already loaded into R. If `TRUE` is selected, the data is retrieved from the global scope, and if `FALSE` is chosen, `ask_for_qsf()` and `ask_for_csv()` are used to have the user provide the data. 

The `headerrows` integer parameter is for telling the function how many rows in the CSV response set there are before respondents' responses start. Qualtrics has included 2 in the past, and with their current Insights platform, they include 3. This value will default to 3 if it is not provided. The `headerrows` integer parameter is not used (and therefore not needed) if `already_loaded = TRUE`

Now, to demonstrate the usage. 

I recommend using `get_setup()` followed by `split_respondents()` with the `already_loaded` parameter set to TRUE. This is nicer, because the data can be inspected at after it is imported, rather than immediately being processed after it's imported as `split_respondents()` would do if it were retrieving the data from the user rather than global scope. 

![get_setup()](http://i.imgur.com/QxxfKjC.png)
![View(responses)](http://i.imgur.com/eSCNLGk.png)

After examining my data, it looks like splitting them by their survey finish time is a good candidate for example usage. Two test respondents finished the survey at 41 seconds, and another three finished at 42 seconds. We will split the respondents into these two groups. 

The output of the `split_respondents()` function is list of lists of blocks. Each block corresponds to a survey block. A survey is represented as a list of blocks. The `split_respondents()` output is the same list of blocks (representative of the entire survey) duplicated for each respondent group, but with different respondent groups used as response data for generating the results tables. 

![split_respondents()](http://i.imgur.com/NaMYec3.png)

The `split_respondents()` function will display on the page how the respondents are distributed across the different factors to the response column.

To process these split_blocks into reports we will use `blocks_header_to_html()`, `tabelize_blocks()`, and `html_to_docx()`. Additionally, we will first choose a directory to specify where the output of the `html_to_docx()` function should go. 

Here is the code I ran below, in a little shorter form:

```R
dir <- choose.dir()
lapply(split_blocks, function(x) html_2_pandoc(c(blocks_header_to_html(x), 
    tabelize_blocks(x)), output_dir = dir))
```

`lapply` applies the function defined as the second parameter to each element of the list given as the first parameter. 
`html_to_docx` is using pandoc to convert html to a docx file, and placing the output in the `output_dir`, which I've specified to be my desktop in this example.
I am concatenating the header HTML (generated by `blocks_header_to_html`) and the results tables HTML (generated by `tabelize_blocks`) because even concatenated as a list they are just a character vector of HTML -- just the right kind of input for `html_to_docx`. 

![new docx files](http://i.imgur.com/iyntlRW.png)

This generated two new files on my desktop!

![docx no 1](http://i.imgur.com/ptk9niy.png)
![docx no 2](http://i.imgur.com/AIIDKaN.png)

We've successfully generated some reports by splitting the respondents into different response groups and separately processing their results. Yippee! 🐘