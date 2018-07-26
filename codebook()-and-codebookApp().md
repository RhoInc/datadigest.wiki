```codebook()``` and ```codebookApp()``` produce interactive data summaries of a user-specified data frame.  These summaries contain the Codebook view, Data Listing view, Settings view, Charts view described [here](https://github.com/RhoInc/codebook/wiki/Codebook-Data-Summaries).

![codebook image](https://user-images.githubusercontent.com/14199771/43269882-ccc06a26-90c1-11e8-9026-a91d67a57fcf.png)

## codebook()

Produce an interactive codebook to explore in the RStudio viewer or an Rmarkdown or HTML document.  The user simply passes a data frame via the ```data``` argument.
```r
### Generate a codebook by specifying a data frame of choice.
codebook(data = mtcars)
```

## codebookApp()

Run the codebook Shiny application*.  The codebook shiny application produces an interactive codebook using data from your R environment or a file upload.  Optionally select to view a static summary of the data using ```Hmisc::describe()```.  The resulting codebook (interactive or static) may be downloaded as an HTML file. 

```r
### Run the codebook Shiny application in the browser.
codebookApp()
```

## Shiny bindings

The codebook can be embedded in a Shiny application using the Shiny output and render functions: ```codebookOutput()``` and ```renderCodebook```.


*If you use RStudio, this app will be available to you as an RStudio addin upon package installation. You can access the addin from the RStudio toolbar.