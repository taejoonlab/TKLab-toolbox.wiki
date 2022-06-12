The conda platform works best for me.
* Ubuntu package system works OK for R itself, but many CRAN packages are not compatible with it. (for example, I failed to install devtools for IRkernel.)
  * Ref. https://cran.r-project.org/bin/linux/ubuntu/
  * Ref. for devtools installation (Korean). https://medium.com/@shistory02/jupyter-notebook-%EC%97%90%EC%84%9C-r-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-53c738e258ee
  * Ref. for IRKernel installation. https://irkernel.github.io/installation/

* Install R via conda.
  `$ conda install -c r r-base`