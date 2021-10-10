## Linux (ubuntu)

**Create main directory**, gaia e.g. and cd there.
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

>Note that this method is working for **Macos** and other flavors of **Linux** by only adapting the Julia installation.