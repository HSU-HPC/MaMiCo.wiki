###NOTE: Add module check
1. move to your MaMiCo build folder
2. from `~/.../MaMiCo/examples` copy `kvs.xml.template` to your build folder as `kvs.xml`
3. from `~/.../MaMiCo/examples` copy `kvstest.ini.template` to your build folder as `kvstest.ini`
4. from `~/.../MaMiCo/coupling/tests/kvs-lbmpy` copy `kvstest.py` to your build folder
5. install coloredlogs library via `$ python3 -m pip install --user coloredlogs`
6. via `$ ccmake .` enable pybind11 and MPI, MPI should automatically be enabled upon configuring with 
   pybind11, exit via `c > g`
7. in `kvstest.py` ensure that `import pythonfilters as pf` is not included in the script.
8. execute via `$ python3 kvstest.py`

**Running HSUper**
* clone the MaMiCo-github [[GitHub Setup]]
* create a build folder `$ mkdir build`
* move to build folder `$ cd build`
* from `~/.../MaMiCo/examples` copy `kvs.xml.template` to your build folder as `kvs.xml` e.g. `$ cp ~/git_workspace/MaMiCo/examples/kvs.xml.template kvs.xml`
* from `~/.../MaMiCo/examples` copy `kvstest.ini.template` to your build folder as `kvstest.ini` e.g. `$ cp ~/git_workspace/MaMiCo/examples/kvstest.ini.template kvstest.ini`
* from `~/.../MaMiCo/coupling/tests/kvs-lbmpy` copy `kvstest.py` to your build folder e.g. `$ cp ~/git_workspace/MaMiCo/coupling/tests/kvs-lbmpy/kvstest.py kvstest.py`
* Load spack via `$ ml USER-SPACK`
* Load pybind11 via `$ spack load py-pybind11@2.9.1`
* Load cmake `$ ml cmake`
* Load gcc via `$ ml gcc` and via `$ gcc --version` make sure gcc 12.1.0 is loaded
* Load MPI as pybind11 requires it `$ ml openmpi`
* `$ cmake ..`
* via `$ ccmake .` enable pybind11 and MPI, MPI should automatically be enabled upon configuring with pybind11, exit via "c" > "c" > "g"
* compile MaMiCo via `$ make -j16`
If trying to run tvstest.py on HSUper prints the error message `ModuleNotFoundError: No module named 'mamico'` rebuild MaMiCo as you may have compiled MaMiCo using the wrong python version. Ensure that Python 3.9.12 is used and rebuild MaMiCo.