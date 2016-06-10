This guide will help with getting setup with the QualtricsAutomation package. Please follow these steps:

Before installing, you must install R or [Rstudio](https://www.rstudio.com/), [devtools](https://github.com/hadley/devtools), and [Pandoc](http://pandoc.org/installing.html). Follow the previous links, and there are directions on each page on how to install them. After installing each of these, run the following commands in R:

1. `devtools::install_github("ctesta01/qualtrics-automation")
2. `library(qualtricsautomation)`
3. `qualtricsautomation::app()`

The QualtricsAutomation Shiny app should now be running! Enjoy!