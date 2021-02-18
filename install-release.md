## code installation for version 1.2.0rc1
Almost everything in the doc for v1.1.2: https://jetset.readthedocs.io/en/1.1.2/user_guide/user_guide.html

will work with the version 1.2.0rc1, so you can still use that documentation (for any problem open an issue on the git,
or send a message to FB page https://www.facebook.com/jetsetastro

### get source code:
- move to temporary a directory (different from the one where you have the notebooks or the scripts)
- download  https://github.com/andreatramacere/jetset/archive/1.2.0rc1.tar.gz
- uncompress 1.2.0rc1.tar.gz
- `cd jetset-1.2.0rc1`

### install requirements
- if you use conda:

  `conda install --yes   -c conda-forge emcee">=3.0.0"`

  `conda install --yes   -c astropy --file requirements.txt`

- if you use pip:

  `pip install -r requirements.txt `


### install jetset

  `python setup.py clean`
  
  `python setup.py install`
