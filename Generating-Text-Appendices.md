To generate text appendices, one first creates the text appendices as HTML with 
the `text_appendices_table` function. Then, the HTML contents is converted using 
`html_2_pandoc`. The following example makes use of the Survey Flow. 
If you would like to avoid using it, simply 
do not define `flow`, and do not pass it as an argument to `text_appendices_table`. 

```R
get_setup(
  qsf_path='C:/Users/oirera01/Desktop/Sample_Survey.qsf',
  csv_path='C:/Users/oirera01/Desktop/Sample_Survey.csv',
  headerrows=3
)

flow <- flow_from_survey(survey)
output_dir <- 'C:/Users/oirera01/Desktop/'

html_2_pandoc(
  html=c(blocks_header_to_html(blocks),
          text_appendices_table(blocks, original_first_rows, flow)), 
  file_name='sample survey text appendices.docx',
  output_dir=output_dir
)
```