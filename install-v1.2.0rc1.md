## code installation for version 1.2.0rc1

### get source code:
- move to temporary a directory (different from the one where you have the notebooks)
- download  https://github.com/andreatramacere/jetset/archive/1.2.0rc1.tar.gz
- uncompress 1.2.0rc1.tar.gz
- `cd jetset-1.2.0rc1`

### install requirements
- conda:

  `conda install --yes   -c conda-forge emcee">=3.0.0"`

  `conda install --yes   -c astropy --file requirements.txt`

- pip:

  `pip install -r requirements.txt `


### install jetset

  `python setup.py clean`
  
  `python setup.py install`
