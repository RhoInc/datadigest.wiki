# Overview

The **datadigest** package provides a simple interactive framework for exploring data. You can:

- Try it out at the [demo site](https://rhoinc.github.io/viz-library/examples/0009-web-codebook-demo/example.html)
- Read more in the [manuscript](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf)
- Get technical details in this wiki 
- Explore common use cases in the [vignette](https://cran.r-project.org/web/packages/datadigest/vignettes/datadigest.html)
- View the R package page on [CRAN](https://cran.r-project.org/web/packages/datadigest/index.html)
- See a screenshot below

![codebook image](https://user-images.githubusercontent.com/14199771/43269882-ccc06a26-90c1-11e8-9026-a91d67a57fcf.png)

## Usage

Installing and using the codebook typically only requires a few lines of code. To summarize a single file: 

```r
install.packages("datadigest")
library("datadigest")
codebook(data = mtcars)
```

Or to explore all of the data loaded in the current R session: 

```r
install.packages("datadigest")
library("datadigest")
explorer(data = NULL, addEnv = TRUE)
```

To use the development version of the package, install using `devtools::install_github("RhoInc/datadigest")` instead of via `install.packages("datadigest")`. Also, note that the name of this repo changed from "rhoinc/codebook" to "rhoinc/datadigest" prior to the release of v1.0 on CRAN. Any links to the codebook repo will automatically redirect.

More detailed information about using the **codebook** package can be found in subsequent pages of the Wiki.

## Technical details

The package serves as an R interface for Rho's [web-codebook](https://github.com/RhoInc/web-codebook) JavaScript library, which depends on [webcharts](https://github.com/RhoInc/Webcharts) and [d3.js](https://d3js.org/) JavaScript libraries.  These 3 libraries are included in the package.  The r version of the codebook has been built using the [htmlwidgets](htmlwidgets.org) framework and consists of two key functions: ```codebook()``` and ```explorer()```.  ```codebook()``` delivers an interactive interface for a single data frame while ```explorer()``` extends this functionality, allowing the user to navigate through multiple data frames. 

While ```codebook()``` and ```explorer()``` can be loaded as HTML widgets using their respective R functions, the package also includes a dedicated Shiny application for each. The shiny applications offer easy access to data currently loaded in the R session, the ability to upload data files, and/or the ability to download a static or interactive data summary. Following package installation, RStudio users may access the two applications via the toolbar as RStudio add-ins.

## Additional information
- Github Repository for the **web-codebook** JavaScript library can be found [here](https://github.com/RhoInc/web-codebook/wiki).
- [Slides](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf) and [Paper](https://phusewiki.org/docs/2018_US%20Connect18/DV%20STREAM/dv12%20final.pdf) from PhUSE Connect 2018



