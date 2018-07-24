The codebook tool has 4 views that share interactive functionality:

### CODEBOOK VIEW
The Codebook view shows a concise summary for each variable in the loaded data set. The summaries are
collapsed by default, with only the variable name, label (if any), distribution and missing data summary (if any) shown.
This view provides a concise summary of the entire data set. 

Users can click any variable to see additional details. Appropriate summary statistics, frequency tables and charts are
provided. Histograms with box plots are drawn for continuous variables and bar charts for
categorical variables. Variable level metadata is also shown beneath the chart if provided by the user.

### DATA LISTING VIEW
The Data Listing view provides a simple tabular output so that the user can interact with the raw data. The listing is
exportable, sortable and searchable.  

### SETTINGS VIEW
The Settings view lets users customize labels, hide variables and specify which columns should be used as
interactive groups and filters. 

### CHARTS VIEW
The Charts view lets users interactively create simple bivariate data visualizations. The system automatically uses an
appropriate visualization based on the types of the x and y variables selected.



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
