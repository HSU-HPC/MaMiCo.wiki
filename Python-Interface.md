## Introduction
In an effort to make MaMiCo more accessible and to increase the compatibility to other solvers and analytics modules such as filters, an interface allowing easy integration into Python context is provided. This interface makes use of the open-source binding library pybind11[1], which enables a lightweight and easily expandable user interface to all necessary parts of MaMiCo's coupling system.  
The KVS test scenario makes use of this interface, utilizing it in order to couple SimpleMD to lbmpy [3], a Lattice-Boltzmann macroscopic solver implemented in Python.
This page will first give compilation instructions and then go over to providing a list containing parts of MaMiCo that are accessible using this interface and provide short code examples to give an idea regarding how to use it as a Python developer.  

## Compilation
In order to compile a version of MaMiCo usable by a Python3 interpreter, follow these simple steps:
1. In MaMiCo's root directory, copy `personal_settings.template` to `personal_settings` and adapt it accordingly to your local machine.
2. From there, go to `coupling/python-bindings/`.
3. Execute `make.sh`.  

You will now find a shared library in your current working directory, which can be imported via a python3 interpreter or script. Make sure the location of this library is part of `sys.path` when trying to import it.  

```python 
sys.path.append('../../python-binding')  
import mamico.tarch.configuration 
import mamico.tarch.utils
import mamico.coupling
```

You can also compile this Python library for testing purposes using CMake via MaMiCo's [[Compilation Testing]] module. Note that it is planned to make CMake the primary build system, replacing the `make.sh` script mentioned above in the future.

## Code Examples
This section will contain code examples from the Kahrman-Vortex-Street test scenario, which is implemented in Python exclusively by the use of this interface. Following the examples, one can get a good understanding of how to create all parts relevant to a coupled scenario in Python.
### `initSolvers`
### `runOneCouplingCycle`
### `advanceMicro` and `advanceMacro`

## Type Conversions
The C++ implementation of MaMiCo uses both C-Style and standard template library (STL) data structures. To the latter, no implicit conversion exists in Python. The conversion between types of the two languages is therefore largely a consequence of the automatic type translation of STL types provided by pybind11. Further details on this can be found in [2].    
## References
* [1] https://github.com/pybind/pybind11
* [2] https://pybind11.readthedocs.io/en/stable/advanced/cast/stl.html
* [3] https://pypi.org/project/lbmpy/