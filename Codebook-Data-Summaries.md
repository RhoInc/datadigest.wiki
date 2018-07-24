Together, the codebook and explorer tools have 5 views that share interactive functionality:

### 1. CODEBOOK VIEW
The Codebook view shows a concise summary for each variable in the loaded data set. The summaries are
collapsed by default, with only the variable name, label (if any), distribution and missing data summary (if any) shown.
This view provides a concise summary of the entire data set. 

Users can click any variable to see additional details. Appropriate summary statistics, frequency tables and charts are
provided. Histograms with box plots are drawn for continuous variables and bar charts for
categorical variables. Variable level metadata is also shown beneath the chart if provided by the user.

### 2. DATA LISTING VIEW
The Data Listing view provides a simple tabular output so that the user can interact with the raw data. The listing is
exportable, sortable and searchable.  

### 3. SETTINGS VIEW
The Settings view lets users customize labels, hide variables and specify which columns should be used as
interactive groups and filters. 

### 4. CHARTS VIEW
The Charts view lets users interactively create simple bivariate data visualizations. The system automatically uses an
appropriate visualization based on the types of the x and y variables selected.

### 5. FILE EXPLORER VIEW (only available in the explorer tool)
The optional File Explorer view provides a simple method to load codebooks for multiple files (e.g. all analysis data
sets for a study) from the same web page. Clicking a file name loads the codebook, and the user can also view the
Data Listing and Charts for the selected file as desired.

### Interactive Features
Interactive functionality includes:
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

## codebook()

Produce an interactive codebook to explore in the RStudio viewer or an Rmarkdown or HTML document.  The user simply passes a data frame via the ```data``` argument.
```r
codebook(data = mtcars)
```

## codebookApp()

Run the codebook Shiny application*.  The codebook shiny application, which will produce an interactive from data from your R environment or a file upload.  Decide on a format (interactive summary vs. static summary from **Hmisc::describe**) and download the codebook as an HTML file. 
```r
codebookApp()
```

*If you use RStudio, this app will be available to you as an RStudio addin upon package installation. You can access the addin from the RStudio toolbar.
