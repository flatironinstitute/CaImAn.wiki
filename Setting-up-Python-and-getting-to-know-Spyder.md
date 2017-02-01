# Set up Anaconda and Spyder

1. Download the [Anaconda Python distribution](https://www.continuum.io/downloads) (I suggest command line  version)
2. Install Anaconda 
3. Follow instructions to install Caiman [here](https://github.com/simonsfoundation/CaImAn#installation)

# Python *environments*

Environments are a very useful Python feature. You are allowed to work with different versions of Python and Packages without interference ([cheatsheet](https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)). 

# Installing packages

One can install packages with either *conda* or with *pip*. My normal workflow is to check if a package exist in anaconda I will use conda, otherwise pip. For instance:

if typing conda install I get: 
```
conda install tifffile
Fetching package metadata .......
Solving package specifications: .
PackageNotFoundError: Package not found: '' Package missing in current osx-64 channels: 
  - tifffile

You can search for packages on anaconda.org with

    anaconda search -t conda tifffile
```

the I would type:

```
pip install tifffile
```
# The PYTHONPATH variable

it is important for Python to understand where to look for packages. 
# Spyder

Spyder is an interactive programming environment resembling MATLAB in many aspects. Spyder has an editor and an interactive shell. Plus various interesting features like debugging control, inspectors for objects and documentation, variable and folder explorers. 

To launch spyder, after activating your environment 



 

