By breaking down the Qualtrics survey responses and survey file and reintegrating them, while we have the data available in R we are able to merge in externally provided or constructed data to supplement our reports. For the OIRE the supplemental information included in our reports usually includes categorization and frequency breakdowns among these categories of text responses to a given question. The "coded comments" data comes in as CSV files which have the following standardized structure:

![Coded Comments Example](http://i.imgur.com/Oahr8tk.png)

Extra columns can come to the left of "varname", but the boolean categorization information must start in the columns 2 to the right of the "varname" column. Further, the "varname" must remain constant for each file. The tab in which the comments are coded must be named (capitalization arbitrary) "Coded". Given a directory full of such comment coding files, we can automatically process a survey which includes them as follows. 

```R
library(QualtricsTools)
generate_coded_comments(qsf_file = "C:/Example/Path/to/SurveyFile.qsf",
                        csv_file = "C:/Example/Path/to/ResponseFile.csv",
                        headerrows = 3,
                        sheets_dir = "Q:\\Example\\Directory\\For\\Coded\\Comments",
                        output_dir = "C:/Example/Path/Output Testing/",
                        filename = "Testing Comment Coding.docx",
                        n_threshold = 5)
```