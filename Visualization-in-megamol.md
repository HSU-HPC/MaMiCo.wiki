# Megamol
## Installation
* Install the necessary build tools and compilers, as well as CMake and git:

    `sudo apt install build-essential cmake cmake-curses-gui git`

* As prerequisites, following packages from the repository are required:

    `$ sudo apt install curl zip unzip tar xorg-dev libgl1-mesa-dev libglu1-mesa-dev libncurses-dev`
* Clone the megamol repository from GitHub. For the basic features, the latest version of megamol in the [official repository](https://github.com/UniStuttgart-VISUS/megamol) is sufficient. For additional features (visualization of volume data and rendering of animations) use the [experimental repo](https://github.com/reinago/megamol/tree/anim-editor) of Dr. Guido Reina (University of Stuttgart).

    `$ git clone https://github.com/UniStuttgart-VISUS/megamol.git`

    or for experimental features:

    `$ git clone (https://github.com/reinago/megamol.git`

    Change into the main folder

    `$ cd megamol`

* Using the official version, stick to the master branch. For the experimental features checkout the correct branch in the corresponding repo:

   `$ git checkout anim-editor`

* Create a build directory

   `$ mkdir build && cd build`