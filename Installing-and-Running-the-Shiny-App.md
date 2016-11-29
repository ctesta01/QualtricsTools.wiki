Please follow these steps to get setup.

Before installing, you must install [R or Rstudio](https://www.rstudio.com/), [devtools](https://github.com/hadley/devtools), [Rtools](https://cran.r-project.org/bin/windows/Rtools/) (if you're on Windows), and [Pandoc](http://pandoc.org/). Follow the previous links, and there are directions on each page on how to install them. For Rtools with Windows, [please make sure Rtools is added to the `Path` environment variable](http://stackoverflow.com/a/29480538/3161979). After installing each of these, run the following commands in R:

    devtools::install_github("ctesta01/QualtricsTools")
    library(QualtricsTools)
    QualtricsTools::app()

The QualtricsTools Shiny app should now be running! Enjoy!

To update, you can always run `devtools::install_github("ctesta01/QualtricsTools")` again. 