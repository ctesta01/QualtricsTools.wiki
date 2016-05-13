This document was started Friday May 13th, 2016.

- New Qualtrics Insights Dashboard
  - What are the changes to QSF/CSV formats?
  - Build in an option to qualtrics-R-package for choosing either
  the new or old Qualtrics format.

- New Question Types
  - Results generation functions need to be written for
  our most frequently used question types. To help with choosing
  which question types need to be supported, here's a list of
  our use of question types for 12 recent surveys from the Tufts
  OIRE office:

    | Question Type         | N   |
    |-----------------------|-----|
    | Multiple Choice       | 312 |
    | Text Entry            | 175 |
    | Matrix                | 115 |
    | Description Box       | 53  |
    | Side By Side          | 21  |
    | Meta                  | 5   |
    | Slider                | 4   |
    | Pick, Group, and Rank | 4   |

  - All the matrix questions were Likert single or multiple answer questions.
  - These are our most used question types within side-by-side questions:

    | Question Type | Question Selector | N  |
    |---------------|-------------------|----|
    | Likert Matrix | Dropdown List     | 43 |
    | Likert Matrix | Single Answer     | 15 |
    | Text Entry    | Long              | 5  |
    | Likert Matrix | Multiple Answer   | 1  |
    | Text Entry    | Short             | 1  |

- Checking Results Generation Functions
  - [ ] Multiple Choice Single Answer
  - [ ] Multiple Choice Single Answer with HTML
  - [ ] Multiple Choice Single Answer with Survey Logic
  - [ ] Multiple Choice Single Answer with Recoded Values
  - [ ] Multiple Choice Single Answer with Text Entry
  - [ ] Multiple Choice Multiple Answer
  - [ ] Multiple Choice Multiple Answer with HTML
  - [ ] Multiple Choice Multiple Answer with Survey Logic
  - [ ] Multiple Choice Multiple Answer with Recoded Values
  - [ ] Multiple Choice Multiple Answer with Text Entry
  - [ ] Likert Matrix Single Answer
  - [ ] Likert Matrix Single Answer with HTML
  - [ ] Likert Matrix Single Answer with Survey Logic
  - [ ] Likert Matrix Single Answer with Recoded Values
  - [ ] Likert Matrix Single Answer with Text Entry
  - [ ] Likert Matrix Dropdown Answer
  - [ ] Likert Matrix Dropdown Answer with HTML
  - [ ] Likert Matrix Dropdown Answer with Survey Logic
  - [ ] Likert Matrix Dropdown Answer with Recoded Values
  - [ ] Likert Matrix Dropdown Answer with Text Entry
  - [ ] Side-by-side with Likert Single Answer and Dropdown
  - [ ] Side-by-side with Likert Single Answer and Dropdown with HTML
  - [ ] Side-by-side with Likert Single Answer and Dropdown with Survey Logic
  - [ ] Side-by-side with Likert Single Answer and Dropdown with Recoded Values
  - [ ] Side-by-side with Likert Single Answer and Dropdown with Text Entry
  - [ ] Side-by-side with Text Entry and Dropdown
  - [ ] Side-by-side with Text Entry and Dropdown with HTML
  - [ ] Side-by-side with Text Entry and Dropdown with Survey Logic
  - [ ] Side-by-side with Text Entry and Dropdown with Recoded Values.
  - [ ] Side-by-side with Text Entry and Dropdown with Text Entry
  - [ ] Text Entry
  - [ ] Text Entry with HTML
  - [ ] Text Entry with Survey Logic
  - [ ] Text Entry with Recoded Values (?)

- `link_responses_to_questions()` in `reorganizing_survey_data.R`
  - [ ] There's some code 
  that matches responses that start with a choice data export tag
  to the question that choice data export tag is from.
  Can a response column really start with a ChoiceDataExportTag? 
  - [ ] There are a bunch of `which` statements -- I'm pretty sure that 
  `which` is really strict about only taking logical vectors, and if there are
  none, I wonder if the code won't throw an "attempt to select less than one column"
  or something like that when there aren't any matching response columns. 
  I need to make sure that fails safely.

- `questions_into_blocks()` in reorganizing_survey_data.R
  - [ ] What about when the QuestionID doesn't match uniquely? When does that happen,
  why would it happen, and what is best to do to recover from that situation?

