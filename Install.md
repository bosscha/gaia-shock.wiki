## Linux (ubuntu)

**Create main directory**, gaia e.g. and cd there.
> mkdir gaia ; cd gaia


**Clone the gaia-shock project**
> git clone https://github.com/bosscha/gaia-shock run <br/>

**Install julia**. [Go there](https://julialang.org/downloads/) if you want to install from the official  Julia  page. **Extra** was tested up to julia version 1.6.2
> sudo apt install julia


**Python module**s: matplotlib, astropy, astroquery, scipy
> pip3 install astropy <br/>
> pip3 install matplotlib <br/>
> pip3 install astroquery <br/>
> pip3 install scipy <br/>


**Setup the environment variable**
> export GAIA_ROOT= /home/stephane/gaia

**Go to GAIA_ROOT**
> cd $GAIA_ROOT

**Install the julia packages** for Extra:
> julia $GAIA_ROOT/run/src/install.jl

