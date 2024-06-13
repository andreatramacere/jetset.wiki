for any problem open an issue on the git, or send a message to FB page https://www.facebook.com/jetsetastro

### 1 get the binary package:
- move to a temporary directory (different from the one where you have the notebooks or the scripts)
- download  the release version you want from https://github.com/andreatramacere/jetset/releases
- choose the conda-binary file for your architecture (Mac OS or ubuntu for linux)  and the python version= that of your environment
- download the file in your current directory
- uncompress

### 2 install the package

cd to the uncompressed directory 

##### with conda
   
  
  `conda install  --use-local jetset-*.tar.bz2`

  `conda update  -c conda-forge -c astropy jetset`


#### with pip

  `pip install  jetset-*.whl`


