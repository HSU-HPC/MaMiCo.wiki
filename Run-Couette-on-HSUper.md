* Clone the MaMiCo GitHub Tutorial
* Within `~/.../MaMiCo` create a build folder `mkdir build`
* Generate cmake files `cmake ..`
* Generate cmake settings `ccmake .` > "c" > "g"
* Compile configuration `make`
  If you get the error ...
  ```
  /beegfs/home/e/USER_ID/ ... /MaMiCo/coupling/python-binding/mamico.cpp: In lambda function:
  /beegfs/home/e/USER_ID/ ... /MaMiCo/coupling/python-binding/mamico.cpp:599:122: error: cast to pointer from integer of different size [-Werror=int-to-pointer-cast]
  [](const tarch::utils::MultiMDService<3>& s) { return (void*)(s.getLocalCommunicator()); });
                                                                                        ^
  compilation terminated due to -Wfatal-errors.
  cc1plus: all warnings being treated as errors
  make[2]: *** [CMakeFiles/mamico_pybind.dir/build.make:118: CMakeFiles/mamico_pybind.dir/coupling/python-binding/mamico.cpp.o] Error 1
  make[1]: *** [CMakeFiles/Makefile2:199: CMakeFiles/mamico_pybind.dir/all] Error 2
  make: *** [Makefile:91: all] Error 2
   ```
  ... the wrong MPI-version may be used, which is determined by the currently active g++ compiler version.
* make sure to load gcc 12.1.0 via `ml gcc`
* you may check the used gcc version using `gcc --version`
* you may check the available mpi versions using `module spider openmpi`
* load the mpi module via `ml openmpi`
* For using add-ons such as pybind make use to load the corresponding module via `ml USER-SPACK` and subsequently `spack load py-pybind11@2.9.1`. After the first command ideally the following module should be listed 
  `1) cmake/3.23.1`     
  `2) gcc/12.1.0`     
  `3) openmpi/4.1.3-cuda`
* now compile cmake via `make -j32 mamico_pybind`
* Ad last, a job will need to be submitted, for which a template is available on the [HSU homepage](https://www.hsu-hh.de/hpc/en/hsuper/#prepare)
