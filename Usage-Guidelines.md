There are different usage guidelines and requirements depending on whether or not you will be using the Legacy or Insights Qualtrics platform. There are a lot of specific terms in this document, so there is an appendix included in this document.

- [Guidelines for Insights](https://github.com/ctesta01/QualtricsTools/wiki/Usage-Requirements/#guidelines-for-insights)
- [Guidelines for Legacy](https://github.com/ctesta01/QualtricsTools/wiki/Usage-Requirements/#guidelines-for-legacy)
- [Appendix](https://github.com/ctesta01/QualtricsTools/wiki/Usage-Requirements/#appendix)

# Guidelines for Insights
When a user uploads Insights format data, the Question IDs and Import IDs are used to link the response columns to questions. Many of the guidelines and requirements for Legacy data do not apply to Insights generated data because this method is more consistent and accurate in linking responses to questions. 

#### Guidelines:
- Do not remove the header rows from the response set CSV
- Do not use the same Recode Values for different question options within the same question
- Do not use Data Export Tags or Recode Values including the string "TEXT" in them -- those columns will get processed as text appendices

#### Small Things to Keep in Mind
- Some characters, such as "-" and "#", will get converted to "_" characters in the CSV response set
- If you use negative Recode Values in matrix questions, those answers will be treated as NA-type answers and will be tabled separately


# Guidelines for Legacy
With Legacy data, there are no Import IDs available in the response set, so the method of linking responses to questions is more variable. The response column headers are constructed based on the Data Export Tag and Recode Values of a given question, and the formatting is dependent on the question type. As a result, response columns are linked to based on their Data Export Tags and Recode Values -- so there are more particular rules one must follow in order to avoid causing problems in the process of linking response columns to questions.

#### Guidelines:
- Do not remove the header rows from the response set CSV
- Do not repeat question Data Export Tags
- A response column name cannot start with the Data Export Tag or a Recode Value of another question -- it will be picked up by that question
- Do not use Data Export Tags or Recode Values including the string "TEXT" in them -- those columns will get processed as text appendices
- Do not use the same string as both a question's export tag and as a choice's Recode Value. 

#### Small Things to Keep in Mind
- Some characters, such as "-" and "#", will get converted to "_" characters in the CSV response set
- For certain question types, Legacy generated response columns' names only contain Recode Values without Data Export Tags
- If you use negative Recode Values in matrix questions, those answers will be treated as NA-type answers and will be tabled separately



# Appendix
### Legacy and Insights Data

Below, I am showing the process for exporting data in the Insights platform for use with the QualtricsTools package. In Insights, you should export a CSV complete data set with the "use legacy View Results format" box unchecked to get Insights-formatted data. If the box is checked, or you are using the legacy platform, you will get legacy formatted data. 

[[http://i.imgur.com/Csydpki.png | width=200px]]

[[http://i.imgur.com/DLSC2wc.png | width=400px]]

[[http://i.imgur.com/rAwPHfk.png | width=400px]]

---
### Data Export Tags
Data Export Tags are the user defined names for each question. You can edit them in Qualtrics.

![editing a data export tag](http://i.imgur.com/3X9SJu6.png)

---
### Recode Values
Recode Values are the naming that a user can assign to part of a question. In most cases, Recode Values are numerical, and are used both as a question part's representative in response column headers and in the response data entries. If you want to see more specific examples of how recode values can be used, please feel free to check out [my gist of recode values examples by question type](https://gist.github.com/ctesta01/9763dc35eee5301feb30c4fbfce6d2a0)

[[http://i.imgur.com/80iKEqS.png | width=400px]]

[[http://i.imgur.com/2uczrrW.png | width=400px]]

---
### Question Export Tags
Question Export Tags are a specific kind of Recode Value, available only on some question types through the Recode Values menu option. Question Export Tags can be set as strings, and most of the time correspond to the horizontal question components in more complex question types, like Likert Matrix questions and Side-by-Side questions. 

[[http://i.imgur.com/XxYDWFn.png | width=400px]]

---
### Response Set Header Rows
The header rows are very necessary for many different parts of the program. Generally, they must be present and accurate for the program to work correctly. "Accurate" meaning that they accurately reflect the part of the Qualtrics survey they correspond to, and that they contain the correct information in the question preview row (2nd row) and the import IDs (3rd row, if present). 

[[http://i.imgur.com/EyquDP3.png | width=600px]]

---
### Question IDs and Import IDs
The Question IDs and Import IDs are Qualtrics' internal naming for questions and question parts. The Import IDs are visible in the third row of in the header rows (see above), and optionally you can set the Data Export Tags to reflect the Question IDs in the "tools" menu. 

[[http://i.imgur.com/QHg9ayl.png | width=300px]]