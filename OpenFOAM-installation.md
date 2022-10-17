### Installation for OpenFOAM Version 2206 (Oct '22)

1. Download Source Code from https://dl.openfoam.com/source/v2206/OpenFOAM-v2206.tgz
2. Unzip OpenFOAM-v2206.tgz `$ gunzip OpenFOAM-v2206.tgz`
3. Create a folder for the build environment, e.g. in `home` do `$ mkdir openfoam` and paste source code files into the new directory
4. Source the build environment, e.g. `$ source ~/openfoam/OpenFOAM-v2206/etc/bashrc`
5. Check for system compatibility `$ foamSystemCheck`
6. Move into the OpenFOAM-v2206 folder and do `$ foam`
7. Start compilation process `$ ./Allwmake -s -l` (`-s` reduces output, `-l` records output into a log file) * This Process may take upwards of 4 hours to complete. You may chose to stop the compilation process and continue later with `$ ./Allwmake`

### Test validity of installation
1. To check the installation move into the build folder and again source the build OpenFOAM environment like before
2. let OpenFOAM run installation tests by `$ foamInstallationTest`and then `$ foamTestTutorial -full incompressible/simpleFoam/pitzDaily`

### Test OpenFOAM compatibility with MaMiCo via the CouetteTest case
1. create build folder in MaMiCo directory `$ mkdir build$` and move into it `$ cd build`
2. `$ cmake ..`
3. `$ ccmake .`
4. Move to the `BUILD_WITH_OPENFOAM OFF` option with the `arrow keys` and change it to `ON` via the `enter` key, then configure and generate via `c` `g`
5. If error `The OpenFOAM bashrc is not sourced or OpenFOAM is not installed` is thrown, do `$ source ~/openfoam/OpenFOAM-v2206/etc/bashrc` again, the configuration files should now generate