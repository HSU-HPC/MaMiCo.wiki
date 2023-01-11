OpenMPI Source Code Download: https://www.open-mpi.org/software/ompi/v4.1/

Easy Install Instructions: https://www.open-mpi.org/faq/?category=building#easy-build

* Download the .gz of the most recent stable release
* `$ gunzip -c openmpi-4.1.4.tar.gz | tar xf -`
* `$ cd openmpi-4.1.4`
* `$ ./configure --prefix=/usr/local`
  <...lots of output...>
* `$ make all install`