## Linux (ubuntu)

**Create main directory**, gaia e.g. and cd there.
> mkdir gaia ; cd gaia


**Clone the gaia-shock project**
> git clone https://github.com/bosscha/gaia-shock run <br/>

If you use another name for your repository add a symbolic link : <br/>
> ln -s your_name run


**Install julia**. Go there: [julia](https://julialang.org/downloads/) . **Extra** was tested up to julia version 1.6.2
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

