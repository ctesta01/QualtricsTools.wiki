If you want this package to work well with your data, follow these guidelines:

- Do not remove the header rows from the response CSV
- Do not repeat question data export tags!
- Don't put "TEXT" into any of your variables, it will cause my program to consider the corresponding response column as a text entry column of data. 
- Do not use the same string as both a question's export tag and as a choice's export tag. 
- Keep in mind that any "-" characters in variable names will be converted to "_" in the response column names.