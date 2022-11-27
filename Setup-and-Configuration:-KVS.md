###NOTE: Add module check
1. move to your MaMiCo build folder
2. from `~/.../MaMiCo/examples` copy `kvs.xml.template` to your build folder as `kvs.xml`
3. from `~/.../MaMiCo/examples` copy `kvstest.ini.template` to your build folder as `kvstest.ini`
4. from `~/.../MaMiCo/coupling/tests/kvs-lbmpy` copy `kvstest.py` to your build folder
5. install coloredlogs library via `$ python3 -m pip install --user coloredlogs`
6. via `$ ccmake .` enable pybind11 and MPI, MPI should automatically be enabled upon configuring with 
   pybind11, exit via `c > g`
7. in `kvstest.py` ensure that the line `import pythonfilters as pf` is not included in the script
8. execute via `$ python3 kvstest.py`

**Running HSUper**
1`spack load py-pybind11@2.9.1`. clone the MaMiCo-github [[GitHub Setup]]
2. create a build folder `$ mkdir build`
3. move to build folder `$ cd build`
4. from `~/.../MaMiCo/examples` copy `kvs.xml.template` to your build folder as `kvs.xml` e.g. `$ cp ~/git_workspace/MaMiCo/examples/kvs.xml.template kvs.xml`
5. from `~/.../MaMiCo/examples` copy `kvstest.ini.template` to your build folder as `kvstest.ini` e.g. `$ cp ~/git_workspace/MaMiCo/examples/kvstest.ini.template kvstest.ini`
6. from `~/.../MaMiCo/coupling/tests/kvs-lbmpy` copy `kvstest.py` to your build folder e.g. `$ cp ~/git_workspace/MaMiCo/coupling/tests/kvs-lbmpy/kvstest.py kvstest.py`
7. Load spack via `$ ml USER-SPACK`
8. Load pybind11 via `$ spack load py-pybind11@2.9.1`
9. Load cmake `$ ml cmake`
10. Load gcc via `$ ml gcc` and via `$ gcc --version` make sure gcc 12.1.0 is loaded
11. Load MPI as pybind11 requires it `$ ml openmpi`
12. `$ cmake ..`
13. via `$ ccmake .` enable pybind11 and MPI, MPI should automatically be enabled upon configuring with pybind11, exit via "c" > "c" > "g"
14. Compile MaMiCo via `$ make -j16`
15. In `kvstest.py` ensure that the line `import pythonfilters as pf` is not included in the script
16. At last, a job will need to be submitted, for which a template is available on the [HSU homepage](https://www.hsu-hh.de/hpc/en/hsuper/#prepare); for an example see below...

### Example Job-File
  A working example for a job file can be seen here:
  * Create a file with the `.job`-extension, e.g. `kvstest.job`
  * The content of this file may look like the following:
  ```
  odsifghiuhsigskilhiergiubisfjdvnblhbeigrasbvfgluabgvuiawegbofiboasuebfotibaefi
###############################################################################################################################
  ```
  * Now submit the job via `$ sbatch kvstest.job` 


If trying to run tvstest.py on HSUper prints the error message `ModuleNotFoundError: No module named 'mamico'` rebuild MaMiCo as you may have compiled MaMiCo using the wrong python version. Ensure that Python 3.9.12 is used and rebuild MaMiCo.