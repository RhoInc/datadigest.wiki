# Overview

The **codebook** package provides a simple interactive framework for exploring data.  The package serves as an R interface for Rho's [web-codebook](https://github.com/RhoInc/web-codebook) JavaScript library. This tool provides a concise summary of every variable in a data frame and includes interactive features such as real-time filters, grouping, and highlighting. The R interface allows the analyst to interactively explore datasets within the typical analysis workflow and working environment.  **codebook** has been built using the [htmlwidgets](htmlwidgets.org) framework.

## Background

The codebook tool was developed to aid in the exploration of clinical trial data.  Any given trial requires vigorous monitoring and exploration of the incoming data.  These technical tasks are imperative for ensuring data quality and proper interpretation of study results. The interactive codebook was designed to streamline data exploration for any data set.

The interactive codebook builds upon the existing use of statistical graphics and data visualization in clinical trials by creating a simple interactive framework for exploring data.  In particular, codebook takes inspiration from Frank Harrell's excellent `describe` method from the [hmisc R package](https://cran.r-project.org/web/packages/Hmisc/Hmisc.pdf), as well as previous work in SAS ([Calatroni, 2007](http://graphics.rhoworld.com/pubs/SCT2007_Calatroni.pdf) and [Rosenbalm, 2017](https://github.com/RhoInc/sas-codebook)) to create concise summaries of every variable in a dataset with minimal user configuration.  Like its static codebook predecessors, the web-codebook includes paneled displays, comprehensive data listings, and charts for each variable type, but it expands on these tools by providing interactivity via dynamic filters, collapsible/expandable sections, across-chart data linking, and customizable controls. The resulting tool is well suited for use in many aspects of clinical trial research, including data exploration, anomaly detection, key end point and safety monitoring surveillance.

## R package
The **codebook** package consists of two key functions: ```codebook()``` and ```explorer()```.  ```codebook()``` delivers an interactive interface for a single data frame. ```explorer()``` extends this functionality, allowing the user to navigate through multiple data frames. While ```codebook()``` and ```explorer()``` can be loaded as HTML widgets using their respective R functions, the package also includes a dedicated Shiny application for each. The shiny applications offer easy access to data currently loaded in the R session, the ability to upload data files, and/or the ability to download a static or interactive data summary. Following package installation, RStudio users may access the two applications via the toolbar as RStudio add-ins.

## Installation  
```r
devtools::install_github("RhoInc/codebook")
```
## Use
More information about using the codebook package can be found in subsequent pages of the Wiki.
