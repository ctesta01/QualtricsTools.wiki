# Results Tables on the Command Line

If you would like to write a script, or simply use R rather than the QualtricsTools app, 
then you can use the functions which are built into the QualtricsTools package to process
a Qualtrics Survey File and its response data automatically. The following show two 
different ways to process results tables, where the first uses the `get_setup` function
which automatically sets up the survey data and response data for processing. The second
example uses exactly a subsequence of events performed by `get_setup`, but could be 
modified to handle the importing of survey data in a different way. Additionally,
the following examples makes use of the Survey Flow. If you would like to avoid using it, simply 
do not define `flow`, and do not pass it as an argument to `text_appendices_table`. 


## Generating Results Tables with `get_setup`
```R
# Import Survey Data
get_setup(
  qsf_path='C:/Users/oirera01/Desktop/Sample_Survey.qsf',
  csv_path='C:/Users/oirera01/Desktop/Sample_Survey.csv',
  headerrows=3
)
flow <- flow_from_survey(survey)

# Output Formatted Report
output_dir = 'C:/Users/oirera01/Desktop/'
html_2_pandoc(
  html=c(blocks_header_to_html(blocks), tabelize_blocks(blocks, flow)), 
  file_name='sample survey results tables.docx',
  output_dir=output_dir
)
```

## Generating Results Tables without `get_setup`
```R
qsf_path = 'C:/Users/oirera01/Desktop/Sample_Survey.qsf'
csv_path = 'C:/Users/oirera01/Desktop/Sample_Survey.csv'
headerrows = 3 

blocks <- blocks_from_survey(survey)
questions <- questions_from_survey(survey)
questions <- remove_trash_questions(questions, blocks)
blocks <- remove_trash_blocks(blocks)
questions_and_blocks <- split_side_by_sides(questions, blocks)
questions <- questions_and_blocks[[1]]
blocks <- questions_and_blocks[[2]]
questions <- clean_question_text(questions)
questions <- human_readable_qtype(questions)
questions <- link_responses_to_questions(questions, responses, original_first_rows)
questions <- generate_results(questions, original_first_rows)
blocks <- questions_into_blocks(questions, blocks)
blocks[['header']] <- c(paste0("Survey Name: ",
                               survey[['SurveyEntry']][['SurveyName']]),
                        paste0("Number of Respondents: ",
                               nrow(responses)))
flow <- flow_from_survey(survey)

output_dir = 'C:/Users/oirera01/Desktop/'
html_2_pandoc(
  html=c(blocks_header_to_html(blocks), tabelize_blocks(blocks, flow)), 
  file_name='sample survey results tables.docx',
  output_dir=output_dir
)
```

