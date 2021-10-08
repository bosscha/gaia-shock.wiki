## Linux (ubuntu)

Create main directory, gaia e.g. and cd there.
> mkdir gaia ; cd gaia


Clone the gaia-shock project
> git clone https://github.com/bosscha/gaia-shock run


- install julia. Go there: [julia](https://julialang.org/downloads/) . The module was tested up to julia version 1.6.2
>  Ubuntu: 

> sudo apt install julia



Python modules: matplotlib, astropy, astroquery

Ubuntu:

> pip3 install astropy

> pip3 install matplotlib

> pip3 install astroquery

> pip3 install scipy



-setup the environment variable

> export GAIA_ROOT= /home/stephane/gaia



- go to GAIA_ROOT

> cd $GAIA_ROOT



- Install the julia packages

> julia $GAIA_ROOT/run/src/install.jl

