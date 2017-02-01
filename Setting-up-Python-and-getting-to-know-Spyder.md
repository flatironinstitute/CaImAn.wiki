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

it is important for Python to understand where to look for packages. There is an environment variable that will let Python know where  to look for packges. For instance, in case of CaImAn, we need to set this variable every time we launch a new shell or terminal:
```
export PYTHONPATH="/path/to/caiman:$PYTHONPATH"
```
this will tell Python where the package is.


# Spyder

Spyder is an interactive programming environment resembling MATLAB in many aspects. Spyder has an editor and an interactive shell. Plus various interesting features like debugging control, inspectors for objects and documentation, variable and folder explorers. 

To launch Spyder, after activating your environment and updating the PYTHONPATH variable, type
```
spyder
```

Spyder will appear. We suggest to change immediately one of the default behavior. Go to Preferences -> IPython Console -> Graphics and select Backend:Qt5. Restart Spyder. This will prevent inline figure plotting.


Once launched, go to the editor and type 

```Python
#%% DEFINES BLOCKS OF CODE
import numpy as np # math library
import scipy # scientific library
import pylab as pl # plotting library
#%% this will output some wisdom
print('Python and Calcium Imaging, a marriage made in heaven')
#%% this creates a random vector
a = np.random.random([10,10])
print(a)
#%% this will plot something
pl.imshow(a)
```

Each of the "#%%" defines a code block, similarly to cells (%%) in MATLAB. In order to run each of the cells press simultaneously CTRL and ENTER. If you want to run and then pass to following cell type simultaneously CTRL and ENTER and SHIFT



 

