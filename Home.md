# Overview

The **codebook** package provides a simple interactive framework for exploring data. You can:

- Try it out at the [demo site](https://rhoinc.github.io/viz-library/examples/0009-web-codebook-demo/example.html)
- Read more in the [manuscript](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf)
- Get technical details in this wiki 
- See a screenshot below

![codebook image](https://user-images.githubusercontent.com/14199771/43269882-ccc06a26-90c1-11e8-9026-a91d67a57fcf.png)

## Background

The package serves as an R interface for Rho's [web-codebook](https://github.com/RhoInc/web-codebook) JavaScript library. This tool provides a concise summary of every variable in a data frame and includes interactive features such as real-time filters, grouping, and highlighting. The R interface allows the analyst to interactively explore datasets within the typical analysis workflow and working environment as shown in the screenshot below and more details are available in the associated [manuscript](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf). 

While the codebook works any rectangular data set from any data domain, the tool was developed to aid in the exploration and monitoring of clinical trial data.  Trials requires vigorous monitoring and exploration of the incoming data.  These technical tasks are imperative for ensuring data quality and proper interpretation of study results, but are often time-consuming and awkward using standard static data summaries. The interactive codebook was designed to streamline the process.

The interactive codebook builds upon the existing use of statistical graphics and data visualization in clinical trials by creating a simple interactive framework for exploring data.  In particular, codebook takes inspiration from Frank Harrell's excellent `describe` method from the [hmisc R package](https://cran.r-project.org/web/packages/Hmisc/Hmisc.pdf), as well as previous work in SAS ([Calatroni, 2007](http://graphics.rhoworld.com/pubs/SCT2007_Calatroni.pdf) and [Rosenbalm, 2017](https://github.com/RhoInc/sas-codebook)) to create concise summaries of every variable in a dataset with minimal user configuration.  Like its static codebook predecessors, the web-codebook includes paneled displays, comprehensive data listings, and charts for each variable type, but it expands on these tools by providing interactivity via dynamic filters, collapsible/expandable sections, across-chart data linking, and customizable controls. The resulting tool is well suited for use in many aspects of clinical trial research, including data exploration, anomaly detection, key end point and safety monitoring surveillance.

## R package

**codebook** has been built using the [htmlwidgets](htmlwidgets.org) framework and consists of two key functions: ```codebook()``` and ```explorer()```.  ```codebook()``` delivers an interactive interface for a single data frame. ```explorer()``` extends this functionality, allowing the user to navigate through multiple data frames. While ```codebook()``` and ```explorer()``` can be loaded as HTML widgets using their respective R functions, the package also includes a dedicated Shiny application for each. The shiny applications offer easy access to data currently loaded in the R session, the ability to upload data files, and/or the ability to download a static or interactive data summary. Following package installation, RStudio users may access the two applications via the toolbar as RStudio add-ins.

## Usage

Installing and using the codebook typically only requires a few lines of code: 

```r
devtools::install_github("RhoInc/codebook")
library("codebook")
codebook(data = mtcars)
```

More detailed information about using the **codebook** package can be found in subsequent pages of the Wiki.

## Additional information
- [Slides](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf) and [Paper](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf) from PhUSE Connect 2018
- Documentation of the underlying **web-codebook** JavaScript library can be found [here](https://github.com/RhoInc/web-codebook/wiki).


