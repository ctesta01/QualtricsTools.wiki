If you would like to generate a report with certain questions excluded, the following 
code snippet produces results tables and text appendices without question one:

```R
# Load your survey,
# Or use get_setup(already_loaded=TRUE) in an empty environment to load a sample survey.
get_setup()

# We can use find_question_index to find the index of a question 
# in the questions list, or we could reference questions[[7]][['qtSkip']] directly
# to tag it for skipping. We could also look up the index of a 
# question by using its QID through find_question_index_by_qid(questions, "QID1").
questions[[find_question_index(questions, "Q1")]][['qtSkip']] <- TRUE

# We have to update the blocks, since the blocks are the structure everything is 
# consolidated into before rendering results tables and text appendices.
blocks <- questions_into_blocks(questions, blocks)

# Output without QID1
make_results_tables(output_dir='C:/Example/Path/Here/Desktop/')
make_text_appendices(output_dir='C:/Example/Path/Here/Desktop/')
```


Or, for example, if you want to only exclude the text entry component 
of a question, the following code sample shows how to use the 
`verbatimSkip` tag. 
```R
# load a sample survey 
get_setup(already_loaded=TRUE)

# the questions with text entry components can be determined using this command:
sapply(questions, is_text_entry)
# [1]  TRUE FALSE FALSE FALSE FALSE FALSE FALSE

# update the questions in the blocks 
questions[[1]][['verbatimSkip']] = TRUE
blocks <- questions_into_blocks(questions, blocks)

# this output won't have any text entry questions
make_text_appendices(output_dir = 'C:/Users/oirera01/Desktop/Testing/')
```