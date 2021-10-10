## Linux (ubuntu)

**Create main directory**, gaia e.g. and cd there.
```
> mkdir gaia ; cd gaia <br/>
> export GAIA_ROOT=$(pwd) <br/>
```

**Clone the gaia-shock project**
> git clone https://github.com/bosscha/gaia-shock run <br/>

**Install julia**. [Go there](https://julialang.org/downloads/) if you want to install from the official  Julia  page. **Extra** was tested up to julia version 1.6.2
> sudo apt install julia


**Python module**s: matplotlib, astropy, astroquery, scipy
> python3 -m pip install astropy <br/>
> python3 -m pip install matplotlib <br/>
> python3 -m pip install astroquery <br/>
> python3 -m pip install scipy <br/>

**Install the julia packages** for Extra:
> julia $GAIA_ROOT/run/src/install.jl

