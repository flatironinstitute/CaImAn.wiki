```
conda install numpydoc
pip install autodoc 
```
go to docs/ folder 
type make html

inspect the log and double click on docs/build/html/index.html and verify that there are no issues

if build fail try to force the use of the right path with PYTHONPATH (especially SPGL1)
export PYTHONPATH='/path/to/Constrained_NMF'

temporarily move the build folder outside of the repo

type
git checkout gh-pages

make sure you are on the right branch 
git branch

move SPGL1_python_port out of repo and ca_soure_extraction

move the build/html content into the branch 
git add*
git commit ...
git push ....


THIS IS VERY PAINFUL!!!