# The Sidebar

[[https://i.imgur.com/mwaXtEA.png|height=400px|alt="sidebar panel"]]

Going down the panel, the corresponding parts' purposes are as follows:
- Uploading the .qsf filetype survey file
- Uploading the .csv filetype survey responses
- Setting the number of header rows before the response data starts
- Downloading a .docx report of the results tables
- Downloading a CSV spreadsheet of the question dictionary 
- Downloading a .docx report of the text appendices
- Downloading a .docx report of the display logic

# Results Tables

![results tables](https://i.imgur.com/b4FwHZQ.png)

The results tables list for each question how the respondents are broken down across each type of response to the question. 

The results tables panel starts with a message indicating which, if any, questions that could not be processed. The results generation functions currently only handle multiple choice single answer, multiple choice multiple answer (check all), matrix single answer, matrix multiple answer, and some side-by-side questions. 

Next, the results tables panel displays the header of the survey, which includes the name of the survey and the number of respondents. 

The results tables are divided into the blocks they were organized into in the Qualtrics survey, and headers for each question block are inserted above each section of questions. 

Each results table lists the choices that were available to survey respondents, the number of respondents who responded to each part of the question, and what percentage of the respondents chose each option. Further, if a question includes options which are coded with negative values, the results generation functions handle these as "not-applicable" type responses. With questions that have negative coded options, it separates the respondents who chose the "not-applicable" type options from those who responded with other choices. 

[[https://i.imgur.com/b8sDutP.png | alt="a results table with 'never tried it' respondents separated" | width=500px]]

# Question Dictionary 

![question dictionary](https://i.imgur.com/g56Q7Vz.png)

The question dictionary lists each response column, the data export tag of the question it corresponds to, the question stem and question choice, the question types, and the response type. 

The question stem refers to the question text field in the Qualtrics survey. The question choice is a column used only when a question has multiple components, and indicates which component of the question that a response column corresponds to. 

The response type describes how the respondent interacts with the question, and is more broad than the question types columns.  

# Text Appendices

![text appendices panel](https://i.imgur.com/6pDyDuY.png)

Each text appendix is accompanied by a header that provides it an alphabetic enumeration, the question text, a note indicating that the responses are unedited, and the number of respondents. 

# Display Logic 

![display logic panel](https://i.imgur.com/SOxGUni.png)

For each question, if it has display logic, this panel details how the display logic affects how a respondent views the survey or parts of the survey. 