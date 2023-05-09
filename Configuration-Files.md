Configuration fields used by **extra** for the extraction of stellar clusters. Extraction with and without optimization use the same configuration file.

The script **build** uses a configuration file ([TOML syntax](https://toml.io/en/)) to perform various tasks.

Hereafter are shown examples of different kind to use etra or build.

**Extra**

Here is the meaning of the fields which can be used in a configuration file for the extraction (option -m). The default values are set in that [example file](https://github.com/bosscha/gaia-shock/blob/master/template/default.ext).

1. [Standard](#standard)
2. [Fast](#fast)
3. [No optimization](#no-optimization)

**Build**

1. [Reprocessing](#reprocess)
2. [Random fields](#random)
3. [Gridding](#grid)
4. [Merge](#merge)

### Reprocessing<a name="reprocess"></a>

To reprocess a result file of Extra, typically to recenter the extraction of offset clusters by downloading the Gaia data on top of the cluster position. The reprocessing can be fully parameterized through the extra configuration file.
```
build reprocess.bld
```
Example for reprocess.bld file (name is free)
```
## example of build parameter files
## TOML syntax

## General settings
[general]
optimization = "yes"            # optimization or not needed. Acordingly information is provided.
getvot = "yes"                  # download the votable
rmvot = "yes"                   # remove or not the votable

wdir = "./test"                  # working directory
# votdir = "pathtovotdirectory"  # optional


## reprocess settings
[reprocess]
optsol = "optsol-tot.csv"        # optimization solutions to be applied with the necessary fields
extrafile = "reprocess.ext"      # configuration file for extra
radius = 2.0                     # radius size in degree for the Gaia field
tol = 0.2                        # tolerance value for the Gaia data
```

[Top](#top)

### Random fields<a name="random"></a>

### Grid fields<a name="grid"></a>

### Merging<a name="merge"></a>
