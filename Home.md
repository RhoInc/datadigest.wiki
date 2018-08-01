# Overview

The **codebook** package provides a simple interactive framework for exploring data.  The package serves as an R interface for Rho's [web-codebook](https://github.com/RhoInc/web-codebook) JavaScript library. This tool provides a concise summary of every variable in a data frame and includes interactive features such as real-time filters, grouping, and highlighting. The R interface allows the analyst to interactively explore datasets within the typical analysis workflow and working environment as shown in the screenshot below.

 

## Background

The codebook tool was developed to aid in the exploration of clinical trial data.  Any given trial requires vigorous monitoring and exploration of the incoming data.  These technical tasks are imperative for ensuring data quality and proper interpretation of study results. The interactive codebook was designed to streamline data exploration for any data set.

The interactive codebook builds upon the existing use of statistical graphics and data visualization in clinical trials by creating a simple interactive framework for exploring data.  In particular, codebook takes inspiration from Frank Harrell's excellent `describe` method from the [hmisc R package](https://cran.r-project.org/web/packages/Hmisc/Hmisc.pdf), as well as previous work in SAS ([Calatroni, 2007](http://graphics.rhoworld.com/pubs/SCT2007_Calatroni.pdf) and [Rosenbalm, 2017](https://github.com/RhoInc/sas-codebook)) to create concise summaries of every variable in a dataset with minimal user configuration.  Like its static codebook predecessors, the web-codebook includes paneled displays, comprehensive data listings, and charts for each variable type, but it expands on these tools by providing interactivity via dynamic filters, collapsible/expandable sections, across-chart data linking, and customizable controls. The resulting tool is well suited for use in many aspects of clinical trial research, including data exploration, anomaly detection, key end point and safety monitoring surveillance.

## R package
 **codebook** has been built using the [htmlwidgets](htmlwidgets.org) framework and consists of two key functions: ```codebook()``` and ```explorer()```.  ```codebook()``` delivers an interactive interface for a single data frame. ```explorer()``` extends this functionality, allowing the user to navigate through multiple data frames. While ```codebook()``` and ```explorer()``` can be loaded as HTML widgets using their respective R functions, the package also includes a dedicated Shiny application for each. The shiny applications offer easy access to data currently loaded in the R session, the ability to upload data files, and/or the ability to download a static or interactive data summary. Following package installation, RStudio users may access the two applications via the toolbar as RStudio add-ins.

## Data summaries for ```codebook()``` and ```explorer()```

Together, the codebook and explorer tools have 5 views that share interactive functionality:

**1. CODEBOOK VIEW:** 
The Codebook view shows a concise summary for each variable in the loaded data set. The summaries are
collapsed by default, with only the variable name, label (if any), distribution and missing data summary (if any) shown.
This view provides a concise summary of the entire data set. 

Users can click any variable to see additional details. Appropriate summary statistics, frequency tables and charts are
provided. Histograms with box plots are drawn for continuous variables and bar charts for
categorical variables. Variable level metadata is also shown beneath the chart if provided by the user.


**2. DATA LISTING VIEW:**
The Data Listing view provides a simple tabular output so that the user can interact with the raw data. The listing is
exportable, sortable and searchable.  


**3. SETTINGS VIEW:**
The Settings view lets users customize labels, hide variables and specify which columns should be used as
interactive groups and filters. 


**4. CHARTS VIEW:**
The Charts view lets users interactively create simple bivariate data visualizations. The system automatically uses an
appropriate visualization based on the types of the x and y variables selected.


**5. FILE EXPLORER VIEW (only available in the explorer tool):**
The optional File Explorer view provides a simple method to load codebooks for multiple files (e.g. all analysis data
sets for a study) from the same web page. Clicking a file name loads the codebook, and the user can also view the
Data Listing and Charts for the selected file as desired.


Interactive features for the tools include:
  - *Navigation Bar*: The navigation bar allows users to easily move between views.  
  - *Grouping*: Any variable can be used to group the data in to strata. When a grouping variable is selected,
one chart per group level is drawn for the detailed charts in the Codebook view and in the Charts section.
  - *Filters*: Filters can be created for any categorical data in the data set. Whenever a user changes the filter it
is applied on the Codebook, Data Listing and Charts Views in real time. 
  - *Status Summary*: A data summary, giving number of columns, rows and highlighted records is given in the
title of the codebook, and is updated whenever filters or highlighting changes.
  - *Highlight a Subpopulation*: Users can click bars in the detail view of the codebook to highlight the
associated records. In particular, the participants are highlighted in other charts in the Codebook view, in the
Data Listing view, and in the Charts view.  

## Installation of R package 
```r
devtools::install_github("RhoInc/codebook")
```
## Use
More information about using the **codebook** package can be found in subsequent pages of the Wiki.

## Additional information
Full documentation of Rho's **web-codebook** JavaScript library can be found [here](https://github.com/RhoInc/web-codebook/wiki).
