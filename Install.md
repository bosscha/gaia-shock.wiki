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

**Install julia**. [Go here](https://julialang.org/downloads/) if you want to install from the official  Julia  page. **Extra** was tested up to julia version 1.6.2
``` 
sudo apt install julia
``` 


**Python module**s: matplotlib, astropy, astroquery, scipy
```
python3 -m pip install astropy 
python3 -m pip install matplotlib 
python3 -m pip install astroquery 
python3 -m pip install scipy <br/>
```

**Install the julia packages** for Extra:
```
julia $GAIA_ROOT/run/src/install.jl
``` 

> **Note**: This method is working for **macOS** and different flavors of **Linux** modulo the Julia installation. <br/>
> **Note2**: You may need to repeat the last step if you have a problem of pyimport by editing install.jl in src/ to specify the python path as following:<br/>
```
ENV["PYTHON"] = "/usr/bin/python3"
```