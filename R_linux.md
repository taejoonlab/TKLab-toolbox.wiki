The conda platform works best for me.
* Ubuntu package system works OK for R itself, but many CRAN packages are not compatible with it. (for example, I failed to install IRkernel.)
  * Ref. https://cran.r-project.org/bin/linux/ubuntu/
  * Ref. for IRKernel installation. https://irkernel.github.io/installation/

* Install R via conda.
  * The 'conda-forge' channel has a more 'stable' R package (RECOMMENDED).
  `$ conda install -c conda-forge r-base`
  * The 'r' channel has an up-to-date R package. But sometimes it is not compatible with other package (i.e. readline). 
  `$ conda install -c r r-base`

* readline error can be solved as `conda upgrade -c conda-forge readline`.
  * Ref. https://github.com/conda-forge/rpy2-feedstock/issues/1
  