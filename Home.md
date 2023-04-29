# Astronomical Extra tool 

Documentation about **Extra**, the tool to extract stellar clusters in Gaia data. In short, **Extra** uses  8-folded parameters (spatial, velocity, magnitude/color)  of the [Gaia](https://sci.esa.int/web/gaia/) data to select the stellar clusters using a **DBSCAN** clustering algorithm with an optimization of the DBSCAN parameters and the weighting of the data to find stellar clusters in a GAIA dataset. The optimization is performed with a **MCMC approach**, here an Approximate Bayesian Computation with a specific metric on the selected stellar clusters. For computational efficiency **Extra** is written in **[Julia](https://julialang.org/)** with some **[Python](https://www.python.org/)** modules, via [PyCall](https://github.com/JuliaPy/PyCall.jl), mainly for plotting and loading of the Gaia votables, via [matplotlib](https://matplotlib.org/) and [astropy](https://www.astropy.org/).

* [Requirements](Requirements)
* [Installation](Install) of **Extra** or via [Docker](Docker)
* [Quickstart](Quickstart)
* [Optimization](Optimization)
* [Configuration files](Configuration-files) for **extra** and **build**
* [Diagnostic plots](Diagnostic-plots)
* [Issues](Issues)
* [Releases](Releases)
* [Examples](Examples) of stellar clusters extracted with **Extra**.



**Keywords**: stellar clusters, open clusters, globular clusters, Gaia, extraction, 