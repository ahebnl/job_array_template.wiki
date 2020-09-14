# COVID19_software_install
## 1.	Load python:
No need to install Conda/Miniconda, just `module load python`, this defaults to python/3.7-anaconda-2019.10, which gives us conda already. or ‘$ module list’ to check if this module has been loaded before.
```bash
$ module load python
```
## 2.	Create a conda environment from the “nsls2forge” channel 
(conda-forge is needed to provide some other auxiliary packages):
```bash
$ conda create --prefix /global/common/software/m2173/test -c nsls2forge -c conda-forge python=3.7 openbabel autodock
```
## 3.	Activate the new environment: 
```bash
$ source activate /global/common/software/m2173/test
```
## 4.	Install the “openbabel” and “autodock” packages
```bash
$ conda install -c nsls2forge openbabel
$ conda install -c nsls2forge autodock
```
## 5.	Install “mgltools” after those changes. 
We need to do it as a separate step as we want to allow their non-standard installation procedures to overwrite our version of the “python” executable with the Python 2.5 executable. This is the way the package works and provides the “pythonsh” and the utilities (MGLToolsPckgs/AutoDockTools/Utilities24):
```bash
$ conda install -c nsls2forge mgltools
```
## 6.	Check the versions of the software:
```bash
$ conda list | grep 'nsls2'
autodock                  4.2.6                he1b5a44_4    nsls2forge
icu                            64.2                 he1b5a44_1    nsls2forge
mgltools                  1.5.6                         3    nsls2forge
openbabel                 3.0.0.post158    py37h200e996_0    nsls2forge
```
## 7.	Install mpi4py (do it in a temporary folder) 
```bash
$ wget https://bitbucket.org/mpi4py/mpi4py/downloads/mpi4py-3.0.3.tar.gz 
$ tar zxvf mpi4py-3.0.3.tar.gz
$ cd mpi4py-3.0.3
$ module swap PrgEnv-intel PrgEnv-gnu
$ python3 setup.py build --mpicc="$(which cc) -shared"
$ python3 setup.py install
```
## 8.	Check the autodock/openbabel/mgltools installation:
```bash
$ git clone https://github.com/2019-ncovgroup/DataCrunching
$ cd DataCrunching/ProcessingScripts/
./example.sh
```
## 9.	If this new environment is shared by m2173 group members, change the permissions:
```bash
$ chgrp m2173 -R  /global/common/software/m2173/test
```
## 10.	To update the package:
```bash
$ conda install -c nsls2forge openbabel==3.0.0.post158
```

