edit the files meta.yaml and setup.py to eventually change the version tags 
after cloning the repo, go one folder up (cd ..)

run `conda build Constrained_NMF/`

`zip Demo.zip demo.py demoCNMF.ipynb movies/demoMovie.tif and attach the created zip file to the release`

create a test environment

`conda create -n test python`
`source activate test`

test the installation

`conda install Constrained_NMF --use-local`
`ipython`
`import ca_source_extraction`

upload repository to server

`anaconda upload /Users/agiovann/anaconda/conda-bld/osx-64/constrained_nmf-0.1-0.tar.bz2`

the file name might be different, check the output of conda build Constrained_NMF

login to anaconda 


`anaconda upload /Users/agiovann/anaconda/conda-bld/osx-64/constrained_nmf-0.1-0.tar.bz2 --force`



