## CSV Files

The mapper algorithm can be run in browser or an existing mapper object can be loaded from a previous tdaview or R session. All workflows require the original data and metadata CSV files in order to match sample names, since the metadata row names may be an unordered subset of the original data column names. Points within the mapper object refer to row indices within this data file. 

Both CSV files should be:
* Rectangular
* Begin with an empty cell
* Include both column and row names

Alternatively, examples can be selected from the dropdown to overwrite all file fields. Example files may be large, but are cached after the first graph generation. Raw files can be found in /Resources/Data/.

## Running Mapper

While the Mapper algorithm is quite fast, generating distance matrices and running some filter functions can take time. For large datasets, using an R session to generate the mapper object and then using tdaview for visualisation is suggested.

See https://cran.r-project.org/web/packages/TDAmapper/index.html for information on parameters. One difference is tdaview's mapper2D uses the same number of intervals for both dimensions.

## Loading Mapper Object

If further filter functions are required, tdaview accepts JSON serialised Mapper files. Inside R, run

```R
    library(jsonlite)
    write_json(mapper_object, outfile_path, force=TRUE)
```
  and then navigate to this file in the Load tab.

# Technical Notes
Due to the PCA library used, Firefox can become prohibitively slow for calculating filter values. Chrome is recommended.