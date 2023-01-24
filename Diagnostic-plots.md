Information about the plots produced by **Extra**

6 different types of plots are produced per cycle of the optimization:
1. [{name}.cluster.{cycle}.png](#cluster) (**Core**)
2. [{name}.mcmc.{cycle}.png](#mcmc) (**MCMC**)
3. [{name}.raw.{cycle}.png](#raw) (**Raw**)
4. [{name}.astrom.{cycle}.png](#astrom) (**Astrometric**)
5. [{name}.tail.{cycle}.png](#tail) (**Full, including tails**)
6. [{name}.isochrone.{cycle}.png](#isochrone) (**Isochrone**)

Note that a Cycle 0 is added by **Extra** as a copy of the cycle with the smallest offset to the field center.

## Cluster<a name="cluster"></a>
Main astrophysical representations and parameters derived from the extracted stellar cluster at a given cycle.
![cluster](https://github.com/bosscha/gaia-shock/blob/master/data/M41-3.0deg.vot.1.cluster.png)
**Parameters**:
* **Vradial disp.**: Radial velocity dispersion, not all stars have a measurements.
* **Vl, Vb disp.**: Velocity dispersion along the galactic l,b projections.
* **X,Y,Z disp.**: Dispersion along the axes X,Y and Z. The orthonormal referential XYZ is built such as X is the axis pointing towards the center of the field ("distance"), YZ is the tangential plane on the sky with Y along the galactic longitude l and Z along the galactic latitude b.
* **Vradial** : Median value of the available radial velocity.
* **Vl, Vb** : Median value of the velocity along the galactic l,b projections.
* **RA, Dec** : Median value of the Right Ascension and Declination.
* **l, b** : Median value of the galactic longitude l and latitude b.
* **Distance** : Distance computed from the median value of the parallax.
* **N stars** : Number of stars in the stellar cluster extracted. (Step1 for the core)
* **XG, YG, ZG** : Galactic coordinates with XG pointing from the galactic center towards us. The Sun is assumed to be at a distance of 8340 pc from the galactic center and at a height of 25 pc above the galactic plane.
* **Edge ratio (m) and (g)**: maximum value and average of the star positions relative to the conesearch limit. It may overpass the value 1.0 because of the approximate computation of the limit of the conesearch.
* **Offset** : offset between the sky position of the stellar cluster and the field center of the Gaia data.
* **Score**: composite score for the stellar cluster.
* **Qc** : Concentration meric of the stellar cluster.
* **Cycle** : Cycle number.
* **Votable** : Name of the votable file.


[Top](#top)


## MCMC<a name="mcmc"></a>
Evolution (Markov chain) of the parameters during the MCMC optimization.
![cluster](https://github.com/bosscha/gaia-shock/blob/master/data/M41-3.0deg.vot.1.mcmc.png)
**Parameters**:
* **Qc** : Evolution of the concentration metric (median,dispersion) along the stellar cluster realizations.
* **Qn** : Evolution of the richness (star number) metric (median,dispersion) along the stellar cluster realizations.
* **Whrd** : Magnitude/Color weight optimized to be applied before the DBSCAN.
* **Wvel** : Velocity weight optimized to be applied before the DBSCAN.
* **W3d** :  Spatial weight optimized to be applied before the DBSCAN. 
* **min_clus** : minimum_cluster parameter optimized for the DBSCAN.
* **min_neigh** : minimum_neighbor parameter optimized for the DBSCAN.
* **ϵ** : epsilon parameter optimized for the DBSCAN.
* **votable** : votable filename with the cycle number extension.
* **Offset** : offset between the sky position of the stellar cluster and the field center of the Gaia data.

[Top](#top)

## Raw<a name="raw"></a>
Comparison of the extracted stellar cluster with the field stars.
![cluster](https://github.com/bosscha/gaia-shock/blob/master/data/M41-3.0deg.vot.1.raw.png)
**Parameters**:
* **PC1, PC2, PC3** : Principal Component eigenvalues  for the first, second and third component. The PCA is done on the 8-fold star coordinates (spatial, velocity, magnitude/color).
* **Edge ratio (m) and (g)**: maximum value and average of the star positions relative to the conesearch limit. It may overpass the value 1.0 because of the approximate computation of the limit of the conesearch.
* **Qc** : Concentration meric of the stellar cluster.
* **Cycle** : Cycle number.
* **N stars in the field** : Number total of stars in the Gaia dataset analyzed.
* **Votable** : Name of the votable file.

[Top](#top)


## Astrom<a name="astrom"></a>
Astrometric plots of a selected candidate cluster (cycle)
![astrom](https://github.com/bosscha/gaia-shock/blob/master/data/M41-3.0deg.vot.1.astrom.png)
[Top](#top)

## Tails<a name="tail"></a>
Plots of a full solution (step1+step2) of a selected candidate cluster (cycle). The step 2 includes isolated stars with specific
criteria to match with the cluster.
![tail](https://github.com/bosscha/gaia-shock/blob/master/data/M41-3.0deg.vot.1.tail.png)

[Top](#top)

## Isochrone<a name="isochrone"></a>
Isochrone fitting  of a selected candidate cluster (cycle).
![isochrone](https://github.com/bosscha/gaia-shock/blob/master/data/M41-3.0deg.vot.1.isochrone.png)
[Top](#top)