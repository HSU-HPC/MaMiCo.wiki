### Introduction
In an effort to make MaMiCo more accessible and to increase compatibility to other solvers and analytics modules such as filters, an interface allowing easy integration into Python context is provided. This interface makes use of the open-source binding library pybind11[1], which enables a lightweight and easily expandable user interface to all necessary parts of MaMiCo's coupling system.  
The KVS test scenario makes use of this interface, utilizing it in order to couple SimpleMD to lbmpy [3], a Lattice-Boltzmann macroscopic solver implemented in Python.
### Compilation
In order to compile a version of MaMiCo usable by a Python3 interpreter, follow these simple steps:
1. In MaMiCo's root directory, copy `personal_settings.template` to `personal_settings` and adapt it accordingly to your local machine.
2. From there, go to `coupling/python-bindings/`.
3. Execute `make.sh`.  

You will now find a shared library in your current working directory, which can be imported via python3 interpreter or script. Make sure the location of this library is part of `sys.path` when trying to import it.  
TODO example
### User Interface
We will now list the parts of MaMiCo that are accessible using this interface and provide short code examples to give an idea regarding how to use it as a Python developer.
#### SimpleMD
TODO  
_Example: TODO_  
#### Configurations
TODO  
_Example: TODO_  
#### Coupling Interfaces and Services
TODO  
_Example: TODO_  
### Type Conversions
The C++ implementation of MaMiCo uses both C-Style and standard template library (STL) data structures. To the latter, no implicit conversion exists in Python. This is why the following equivalences were set between types of the two languages' interfaces. This conversion is largely a consequence of the automatic type translation of STL types provided by pybind11[2].    
| C++ | Python |
|-----|--------|
|TODO     |        |
|     |        |
|     |        |
### References
* [1] https://github.com/pybind/pybind11
* [2] https://pybind11.readthedocs.io/en/stable/advanced/cast/stl.html
* [3] https://pypi.org/project/lbmpy/