# Overview

The **codebook** package provides an R interface for Rho's [web-codebook](https://github.com/RhoInc/web-codebook) JavaScript library, which provides a concise summary of every variable in a dataset. This tool includes interactive features such as real-time filters and requires minimal user configuration.  The R interface allows the analyst to interactively explore datasets within the typical analysis workflow and working environment.  **codebook** has been built using the [htmlwidgets](htmlwidgets.org) framework.

## Background

The interactive codebook inspired Frank Harrell's excellent `summarize` method from the [hmisc R package](https://cran.r-project.org/web/packages/Hmisc/Hmisc.pdf). `summarize` creates concise data summaries with minimal user configuration. Further, Agustin Calatroni ([link](http://graphics.rhoworld.com/pubs/SCT2007_Calatroni.pdf)) and Shane Rosanbalm ([link](https://github.com/RhoInc/sas-codebook)) have created SAS data summary methods at Rho in recent years.  Our goal here is to create a web-based data summary that uses the same general principles (concise data display, minimal configuration), but with added interactivity (filters, paneled displays, data listings) that is not possible in the static displays created by hmisc or in SAS. 

## Installation
```r
devtools::install_github("RhoInc/codebook")
```

## Use

1. Produce an interactive codebook to explore in the RStudio viewer or an Rmarkdown or HTML document:
```r
codebook(data = mtcars)
```

2. Run the codebook Shiny app*, which will produce a codebook from data from your R environment or a file upload.  Decide on a format (interactive summary vs. static summary from **Hmisc::describe**) and download the codebook as an HTML file. 
```r
runCodebookApp()
```

*If you use RStudio, this app will be available to you as an RStudio addin upon package installation. You can access the addin from the RStudio toolbar.
