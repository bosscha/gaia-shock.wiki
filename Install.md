## Linux (ubuntu)

**Create the main directory**
```
mkdir gaia ; cd gaia
export GAIA_ROOT=$(pwd) 
```

**Clone the gaia-shock project**
``` 
git clone https://github.com/bosscha/gaia-shock run 
```

**Install julia**. [Go here](https://julialang.org/downloads/) if you want to install from the official  Julia  page. [Check here](https://github.com/bosscha/gaia-shock/wiki/Requirements) for the julia verson required for **Extra**.
``` 
sudo apt install julia
``` 


**Python module**s: matplotlib, astropy, astroquery, scipy
```
python3 -m pip install astropy 
python3 -m pip install matplotlib 
python3 -m pip install astroquery 
python3 -m pip install scipy 
python3 -m pip install gaiadr3-zeropoint
```
**Note:** The zero point correction for Gaia is installed using https://gitlab.com/icc-ub/public/gaiadr3_zeropoint

**Install the julia packages** for Extra:
```
julia $GAIA_ROOT/run/src/install.jl
``` 

> **Note**: This method is working for **macOS** and different flavors of **Linux** modulo the Julia installation. <br/>

> **Note2**: You may need to repeat the last step if you have a problem with pyimport by editing first **install.jl** in src/ to specify the python path, especially if you use *venv* :<br/>
```
ENV["PYTHON"] = "/usr/bin/python3"
```

To download the isochrone model: [MIST model](https://drive.google.com/file/d/1pOJIuUG2GrVI6WjvrYg0V0FTZHShYNYc/view?usp=share_link)
