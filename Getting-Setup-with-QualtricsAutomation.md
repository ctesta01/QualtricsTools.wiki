Please follow these steps to get setup.

Before installing, you must install R or [Rstudio](https://www.rstudio.com/), [devtools](https://github.com/hadley/devtools), and [Pandoc](http://pandoc.org/installing.html). Follow the previous links, and there are directions on each page on how to install them. After installing each of these, run the following commands in R:

    devtools::install_github("ctesta01/qualtrics-automation")
    library(qualtricsautomation)
    qualtricsautomation::app()

The QualtricsAutomation Shiny app should now be running! Enjoy!