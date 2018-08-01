# explorer()

Produces an interactive codebook explorer to explore data frames within the RStudio viewer, a web browser, or an Rmarkdown or HTML document.  

| Param | Type | Description |
| --- | --- | --- |
| data | `data-frame` or `list` | data to be summarized |
| addEnv | `boolean` | specifies whether to load all data-frames in current R environment (default = false)|
| demo | `list` | specifies whether to load sample data sets and ignore other options (default = false) |

## Examples

The code below shows how to initialize explores for several different use cases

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