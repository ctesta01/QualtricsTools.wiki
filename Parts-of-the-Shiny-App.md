# QualtricsTools App Components

![Gif of All App Views](https://github.com/ctesta01/QualtricsTools/blob/master/pics/animation.gif?raw=true)

The QualtricsTools app is composed primarily of four components: 
the sidebar, the processed results, the include/exclude responses
page, and the more options view. The sidebar allows
users to upload their Qualtrics data and download the reports
as a zip. In processed results, reports of the different survey 
components are presented in four tabs. In the include/exclude responses
page, users can control which questions are processed and included
in the processed results. Under more options, users can download
their data in a variety of formats, split respondents across response
fields to view and download reports on subsets of the respondents,
and also indicate if the survey's flow should be ignored (for reasons
such as the survey using randomized or particularly convoluted flow).

## Sidebar

The sidebar contains a file uploader for the QSF and CSV file, 
a checkbox to indicate the Qualtrics version used to create the data, 
three tabs for "Processed Results," "Include/Exclude Responses," and "More
Options," a download button to download docx versions of the results tables, 
question dictionary, text appendices, and display logic, and a stop button 
to close the app. 

## Processed Results

The Processed Results panel includes results tables, question dictionaries, 
text appendices, and display logic. 

### Results Tables

![Results Tables](https://github.com/ctesta01/QualtricsTools/blob/master/pics/results%20tables.png?raw=true)

The results tables list for each question how the respondents are broken down across each type of response to the question. 

The results tables panel starts with a message indicating which, if any, questions that could not be processed. The results generation functions currently only handle multiple choice single answer, multiple choice multiple answer (check all), matrix single answer, matrix multiple answer, and some side-by-side questions. 

Next, the results tables panel displays the header of the survey, which includes the name of the survey and the number of respondents. 

The results tables are divided into the blocks they were organized into in the Qualtrics survey, and headers for each question block are inserted above each section of questions. 

Each results table lists the choices that were available to survey respondents, the number of respondents who responded to each part of the question, and what percentage of the respondents chose each option. Further, if a question includes options which are coded with negative values, the results generation functions handle these as "not-applicable" type responses. With questions that have negative coded options, it separates the respondents who chose the "not-applicable" type options from those who responded with other choices. 

### Question Dictionary

![Question Dictionary](https://github.com/ctesta01/QualtricsTools/blob/master/pics/question%20dictionary.png?raw=true)

The question dictionary lists each response column, the data export tag of the question it corresponds to, the question stem and question choice, the question types, and the response type. 

The question stem refers to the question text field in the Qualtrics survey. The question choice is a column used only when a question has multiple components, and indicates which component of the question that a response column corresponds to. 

The response type describes how the respondent interacts with the question, and is more broad than the question types columns.  

### Text Appendices

![Text Appendices](https://github.com/ctesta01/QualtricsTools/blob/master/pics/text%20appendices.png?raw=true)

Each text appendix is accompanied by a header that provides it an alphabetic enumeration, the question text, a note indicating that the responses are unedited, and the number of respondents. 


### Display Logic

![Display Logic](https://github.com/ctesta01/QualtricsTools/blob/master/pics/display%20logic.png?raw=true)

For each question, if it has display logic, this panel details how the display logic affects how a respondent views the survey or parts of the survey. 

## Include/Exclude Responses

![Include/Exclude Responses](https://github.com/ctesta01/QualtricsTools/blob/master/pics/include%20exclude%20questions.png?raw=true)

Users are able to specify which exact questions they would like to appear in the processed results, including the output results tables, text appendices, 
etc. This is useful for excluding questions which are not intended for reporting purposes, like gathered browser information, or sensitive data not
meant to be included in anonymized reports. After selecting and unselecting the appropriate checkboxes, be sure to click "Apply" to have the changes
made take effect.

## More Options

![More Options](https://github.com/ctesta01/QualtricsTools/blob/master/pics/more%20options.png?raw=true)

### Downloads

In the More Options panel, an interface for users to select the download filetype is provided to allow users
to download their reports in a multitude of formats. The interface is supported with Pandoc, a programmatic 
document converter. 

### Ignore Survey Flow

Users may also choose to specify that QualtricsTools should not use the Survey Flow data included in the QSF 
to reorganize the processed results. Usually the Survey Flow is a good indicator of how the report should be 
formatted, and it is used by default in QualtricsTools. However, there are cases, such as when a survey's 
logic is overly complicated or its flow involves randomized blocks, when QualtricsTools creates a better report
without using the Survey Flow.  

### Splitting Respondents

The splitting respondents panel allows users to select columns of the response data 
that was uploaded and split the respondents into respondent groups. Intended applications of this functionality 
include examples such as splitting across continuing or graduating students in different programs or departments. 
Similarly, other student demographics surveyed can be used to study simple comparative frequencies across student
demographics on campus.
