The conda platform works best for me.

* Ref. https://docs.anaconda.com/anaconda/user-guide/tasks/using-r-language/

Also it is recommended to create a separate environment. 
```base
$ conda create -n r_env r-essentials r-base
$ conda activate r_env
$ conda install r-irkernel
$ conda install jupyterlab
```

You can exit the R environment by `$ conda deactivate`.

PS. Ubuntu package system works OK for R itself, but many CRAN packages are not compatible with it. (for example, I failed to install IRkernel.)
  * Ref. https://cran.r-project.org/bin/linux/ubuntu/
  * Ref. for IRKernel installation. https://irkernel.github.io/installation/

PS2. readline error can be solved as `conda upgrade -c conda-forge readline`.
  * Ref. https://github.com/conda-forge/rpy2-feedstock/issues/1

