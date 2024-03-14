Presuming a decomp has 
 
# Torch Modes
Torch has three modes; code, binary, and header.

### Code
Generates C code for use in decomps

### Binary
Generates binary used in otr/o2r formats for use in ports.

### Header
Generates headers.

# Running Torch

`./torch code baserom.z64`
`./torch otr baserom.z64`
`./torch binary baserom.z64`
`./torch header baserom.z64`

Optional commands: `-v` `--verbose` adds offsets and sizes as comments to the C output to help match files.

# Basic Configuration
Place a `config.yml` in the root of the working directory. Explanation [here](wiki/Config-Yaml)


# Extraction
Torch extracts data on a per file basis; one code file per yaml file. The yaml contains a list of assets and specifies how to extract them. For instance, a compressed segmented file containing many vertices, displaylists, textures, and other data arrays are exported as a C file using a Torch yaml file. Torch outputs textures as their one .inc.c files that are included in the main file. These resources including the final code file are neatly placed into a folder.

Torch outputs simple debugging information as comments containing sizes and offsets to help decompers match files.