# Overview

The **codebook** package provides an R interface for Rho's [web-codebook](https://github.com/RhoInc/web-codebook) JavaScript library, which provides a concise summary of every variable in a dataset. The codebook includes interactive features such as real-time filters and requires minimal user configuration.

## Background

The web-codebook is inspired Frank Harrell's excellent `summarize` method from the [hmisc R package](https://cran.r-project.org/web/packages/Hmisc/Hmisc.pdf). `summarize` creates concise data summaries with minimal user configuration. Further, Agustin Calatroni ([link](http://graphics.rhoworld.com/pubs/SCT2007_Calatroni.pdf)) and Shane Rosanbalm ([link](https://github.com/RhoInc/sas-codebook)) have created SAS data summary methods at Rho in recent years.  Our goal here is to create a web-based data summary that uses the same general principles (concise data display, minimal configuration), but with added interactivity (filters, paneled displays, data listings) that is not possible in the static displays created by hmisc or in SAS. 

## Installation

