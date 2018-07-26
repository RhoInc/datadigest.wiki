```explorer()``` and ```explorerApp()``` produce interactive data summaries of one or more user-specified data frames.  These summaries contain all 5 data summary views described [here](https://github.com/RhoInc/codebook/wiki/Codebook-Data-Summaries).

<img src="https://user-images.githubusercontent.com/14199771/43270013-14607fa6-90c2-11e8-8d8f-5cd654acab77.png" width="220"  align="left" hspace="10"/> <img src="https://user-images.githubusercontent.com/14199771/43270425-0545a34c-90c3-11e8-9c94-54aabc2cf468.png" width="620" align="left"/> 

 
***


## explorer()

Produce an interactive codebook explorer to explore data frames within the RStudio viewer, a web browser, or an Rmarkdown or HTML document.  
```r
### Generate explorer using all data loaded into R session (default).
explorer(data = NULL, addEnv = TRUE)

### Provide a list of (optionally named) data frames.
explorer(data = list(Cars = mtcars, Iris = iris))

### Alternatively, provide data frames currently loaded in R session as a character vector.
explorer(data = c("mtcars","iris"))

### Generate explorer using data from the datasets package.
explorer(demo = TRUE)
```

## explorerApp()

Run the explorer Shiny application*.  The explorer shiny application generates an interactive codebook explorer using all datasets currently loaded in the user's R session.  If no data are available, the app is populated using the data from the ```datasets``` package. The user can upload one or more *.sas7bdat or *.csv files by navigating to a directory and selecting individual file(s).

```r
### Load explorer Shiny app in the browser.
explorerApp()
```

## Shiny bindings

The codebook explorer can be embedded in a Shiny application using the Shiny output and render functions: ```explorerOutput()``` and ```renderExplorer```.

*If you use RStudio, this app will be available to you as an RStudio addin upon package installation. You can access the addin from the RStudio toolbar.