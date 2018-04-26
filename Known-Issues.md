This is a list of known installation related errors and possible fixes:

**Python 3 and Spyder**
If spyder crashes on MacOS run 
```
brew install --upgrade openssl
brew unlink openssl && brew link openssl --force
```

**SCS**:

If you get errors compiling scs when installing cvxpy you probably need to create a link to openblas or libgfortran in
/usr/local/lib/, for instance:

`sudo ln -s  /Library/Frameworks/R.framework/Libraries/libgfortran.3.dylib  /usr/local/lib/libgfortran.2.dylib`


**Debian fortran compiler problems:**
If you get the error  gcc: error trying to exec 'cc1plus': execvp: No such file or directory in Ubuntu run
or issues related to SCS type

 ```
 sudo apt-get install g++ libatlas-base-dev gfortran  libopenblas-dev
 conda install openblas atlas
 ```

 If there are still issues try

  `export LD_LIBRARY_PATH=/path_to_your_home/anaconda2/lib/`

 If that does not help, try 

 ```
 conda install  atlas (only Ubuntu)
 pip install 'tifffile>=0.7'
 conda install accelerate
 conda install openblas 
 ```