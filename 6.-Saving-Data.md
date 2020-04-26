# Import Settings
Opens a file dialog to select a previously saved JSON settings file. These files store everything from colors and gradients to the UI state. If the variable in the settings file does not exist in the current metadata, uniform is set as a fallback.

# Export Settings
Downloads a JSON settings file based on the current UI state. 

# Export Mapper
Downloads a JSON mapper object compatible with R. To import it into R, use
```R
    library(jsonlite)
    mapper_object <- read_json(input_path)
```

# Export Graph
### Background
Used to adjust the background color.
### Format
Used to adjust the output file format. While PNG and JPEG use the WebGL canvas, PDF files are vectorised and hence editable.

# Technical Notes
Settings files may not be safe to use between versions. Undefined behaviour results from forcing invalid/unsupported mapper parameters by manually editing settings files. 

Since PDF files are written from the ground up during export, slight differences in font persist. Furthermore, because arc paths are used to draw nodes, readers with poor support may only display edges (for example, older versions of Preview on MacOS)