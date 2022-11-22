###NOTE: Add module check
1. move to your MaMiCo build folder
2. from `~/.../MaMiCo/examples` copy `kvstest.xml.template` to your build folder as `kvs.xml`
3. from `~/.../MaMiCo/examples` copy `kvstest.ini.template` to your build folder as `kvs.xml`
4. from `~/.../MaMiCo/coupling/tests/kvs-lbmpy` copy `kvstest.py` to your build folder
5. install coloredlogs library via `$ python3 -m pip install --user coloredlogs`
6. via `$ ccmake .` enable pybind11 and MPI, MPI should automatically be enabled upon configuring with 
   pybind11, exit via `c > g`
7. in `kvstest.py` ensure that `import pythonfilters as pf` is not included in the script.
8. execute via `$ python3 kvstest.py`

**Running HSUper**
1. On HSUper ensure pybind is loaded via `module load py-pybind11`
2. Trying to run the python-scipt now will likely print the error message `ModuleNotFoundError: No module named 'mamico'`
**WORK IN PROGRESS**