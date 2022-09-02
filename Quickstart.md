Once you have [installed the Extra package](Install) you can test it on a votable included in the package towards the **open cluster NGC 2682**

It can be very handy to create aliases:
```
alias getgaia='julia $GAIA_ROOT/run/scripts/getgaia.jl' 
alias extra='julia $GAIA_ROOT/run/scripts/extra.jl'  
alias build='julia $GAIA_ROOT/run/scripts/build.jl' 
```

To get an help on these commands you can use:
```
getgaia -h 
extra -h   
```

**getgaia** is a wrapper to download easily Gaia data using sky coordinates (RA, Dec or l,b) or a name resolver. <br/>
**extra** is a wrapper to extract the stellar cluster candidates from a Gaia votable (DR3). <br/>
**build** is a wrapper to perform various tasks with extra: reprocessing, merging and field extraction (grid, random). <br/>

To extract the stellar clusters towards **NGC 2682** (off-centered for testing) we use the votable included in the Extra package.
```
extra $GAIA_ROOT/run/data/ngc2682.vot -o
```

If you want to download the Gaia data (DR3) in a conesearch of 3 degrees towards **NGC 188** and then extract the stellar clusters:
```
getgaia -f "NGC 188" --resolv --rad 3
extra "NGC 188-3.0deg.vot" -o
```

Example of build for reprocessing extra results:
```
build reprocess.bld
```

See [here](https://github.com/bosscha/gaia-shock/wiki/Configuration-files) for an example of reprocess.bld configuration file.