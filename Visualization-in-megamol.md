# Writing ADIOS2 output in MaMiCo
To visualize molecule and/or volume data from MaMiCo in Megamol, the data must be written in the [ADIOS2](https://adios2.readthedocs.io/en/latest/#) file format. To do so follow the steps below:

1. Install adios2 as described in the [installation manual](https://adios2.readthedocs.io/en/latest/setting_up/setting_up.html#install-from-source).

2. If not already done, clone this MaMiCo repository. Checkout the branch kvs_adios

   `git checkout kvs_adios`

3. create a build directory in the MaMiCo folder and enter it:

   `mkdir build && cd build`

4. Configure Cmake:

   `ccmake ..`

   Press c to configure, after that you should see the available Cmake flags. Make sure to enable BUILD_WITH_ADIOS2. Configure with c until no new entries are marked, the hit g to generate.

5. Compile:

   `make -j [number of threads]`

6. Open the .xml configuration file. Set the file name and writing interval for the MD data.

   Example: `<adios2-configuration directory-name="filename.bp" write-every-timestep="x"></adios2-configuration>`

   where an output directory with the name [filename].bp is created and the MD data is written every x'th timestep.

The volume data is written independently from the MD data. Currently the volume output is only implemented for the kvs test in kvstest.py (l. 26, l. 286-292, l.342-358) but should be easy to transfer to similar scripts.

To write volume data from the kvs test, open kvstest.ini and set adios2-every-timestep to a number x greater 0. The kvstest will then write volume data to the folder 'kvstest_volume.bp' every x'th timestep.

*Hint: To check if the output was properly written, use the command line tool [BPLS](https://adios2.readthedocs.io/en/latest/ecosystem/utilities.html#bpls-inspecting-data).

# Megamol
## Installation
For the MS Windows installation steps refer to the [official installation manual](https://github.com/UniStuttgart-VISUS/megamol/blob/master/docs/manual.md).
* Install the necessary build tools and compilers, as well as CMake and git:

    `sudo apt install build-essential cmake cmake-curses-gui git`

* As prerequisites, following packages are required:

    `$ sudo apt install curl zip unzip tar xorg-dev libgl1-mesa-dev libglu1-mesa-dev libncurses-dev`

* Clone the megamol repository from GitHub. For the basic features, the latest version of megamol in the [official repository](https://github.com/UniStuttgart-VISUS/megamol) is sufficient. For additional features (visualization of volume data and rendering of animations) use the [experimental repo](https://github.com/reinago/megamol/tree/anim-editor) of Dr. Guido Reina (University of Stuttgart).

    `$ git clone https://github.com/UniStuttgart-VISUS/megamol.git`

    or for experimental features:

    `$ git clone https://github.com/reinago/megamol.git`

    Change into the main folder

    `$ cd megamol`

* Using the official version, stick to the master branch. For the experimental features checkout the 'anim-editor' branch in the corresponding repo:

   `$ git checkout anim-editor`

* Create a build directory

   `$ mkdir build && cd build`

* Open cmake configuration

   `$ ccmake ..`

* Enable MMADIOS plugin (Exact name of the cmake flag depends on the version)
* Press c to configure, until no more changes are marked. Press g to generate.
   - Hint: The generation of the build files might take some time during the first installation, as many dependencies will be downloaded and installed by vcpkg (only valid for experimental version).

* Build and install:

   `$ make -j [number of threads] && make install`

* The executable is located in `build/install/bin/`

* Test the installation with the 'Test spheres' example:

   `$ cd install/bin/`

   `$ ./megamol ../examples/testspheres.lua`

## Using Megamol
This section describes the configuration of megamol to visualize MaMiCo adios2 output. For a more detailed explanation of the configurator read [the megamol manual](https://github.com/UniStuttgart-VISUS/megamol/blob/master/frontend/services/gui/README.md). The navigation the 3D view is explained in [the megamol start guide](https://github.com/UniStuttgart-VISUS/megamol/blob/master/docs/manual.md#view-interaction).

1. Open Megamol

2. Create a new project or open an existing one.

3. Press F11 or click Windows>Configurator.

4. Set the configuration up as seen in the screenshot or open the example file. (Hint: Add nodes to the flow graph by double clicking in the empty space and selecting the wanted node. Connect nodes via Drag'n'Drop at the intake/output bullets.)

5. Select your Input data by clicking on the triangle on the adiosDataSource node. In the expanded menu click on the left icon to browse your files. The volume renderer needs the input folder containing the volume data and the node feeding the sphere renderer must contain the folder with the data of the MD domain.

6. Hit F11 again or close the configurator with the small x to return to the 3D view. Scroll the mouse wheel (zoom) and click and hold mouse wheel (pan) to move in 3D space to locate your visualized data. Rotate around it holding STRG + left mouse button (or ALT instead of STRG to rotate freely, but I highly recommend not to do this).

### Animation rendering
Megamol offers some functionality for video rendering, but it comes with some limitations. The old 'cinematic' plugin had some important advantages with respect to the final video quality but comes with some, for most purposes, unacceptable limitations and is not recommended to animate MaMiCo data. Instead a new version of megamol is used with a rather experimental (and yes, sometimes unstable) built-in animator. It comes with some limitations and bugs as well but unlike the cinematic plugin it might be enhanced in the future.

To create an animation open an existing project in the experimental version of megamol from the branch 'anim-editor' of the alternative repo as described in the installation manual above.

