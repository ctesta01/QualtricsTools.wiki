If you're worried about which questions didn't work, and curious as to why, that information is easily obtained. 

First, please understand that the QualtricsTools project is currently limited to handling Text Entry, Single Answer Multiple Choice, Multiple Answer Multiple Choice, Single Answer Likert Matrix, and Multiple Answer Likert Matrix questions. Others are currently not supported, but perhaps in the future that will change. 

If you'd like to see the details of the questions that were not automatically processed by the QualtricsAutomation, it's only one command away. Run `uncodeable_question_dictionary(blocks)` on a list of blocks that has processed questions inserted into them (this is automatically created by `get_setup()`). 
![uncodeable_question_dictionary viewed in Rstudio](https://i.imgur.com/MPYNL73.png)