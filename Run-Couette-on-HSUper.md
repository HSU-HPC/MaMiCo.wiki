1. Clone the MaMiCo GitHub Tutorial
2. Within `~/.../MaMiCo` create a build folder `mkdir build`
3. Generate cmake files `cmake ..`
4. Generate cmake settings `ccmake .` > "c" > "g"
5. Compile configuration `make`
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

6. make sure to load gcc 12.1.0 via `ml gcc`
7. you may check the used gcc version using `gcc --version`
8. you may check the available mpi versions using `module spider openmpi`
9. load the mpi module via `ml openmpi`
10. For using add-ons such as pybind make use to load the corresponding module via `ml USER-SPACK` and subsequently `spack load py-pybind11@2.9.1`. After the first command ideally the following module should be listed 
  > `1) cmake/3.23.1`     `2) gcc/12.1.0`     `3) openmpi/4.1.3-cuda`
11. now compile cmake via `make -j8 mamico_pybind`
12. Make sure to copy the couette.xml.template from the /examples folder to your build folder as couette.xml 
13. At last, a job will need to be submitted, for which a template is available on the [HSU homepage](https://www.hsu-hh.de/hpc/en/hsuper/#prepare)
