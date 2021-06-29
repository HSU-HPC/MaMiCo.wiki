### Introduction
One very central data structure in MaMiCo's coupling process are _MacroscopicCells_. These cells build a bridge between the interal storage of physical quantities of the two coupled solver types.  
They can thus be found in many different contexts throughout the entire coupling procedure. To assign them a spatial location, they usually come together with some form of indexing.  
We try to push the following naming conventions for that in order to reduce error and increase code readability.

### Conventions
1. `linear` means one-dimensional indexing using unsigned integer values.    
`vector` means indexing using vectors with one entry per spatial direction of the scenario.
2. `global` means indexing relative to the entire domain on all ranks.  
`local` means indexing corresponding to cells on this rank only.
3. `mamico` means indexing relative to the entire coupled MD domain.  
`md2Macro` or `m2m` means indexing relative to the MD-To-Macro domain. This subdomain of the MD only contains all cells that will be sent to the macro solver.  

Note that generally, indices are nonnegative and are thus represented by unsigned types.

### Future Plans
We plan to introduce a type system implicitly converting indices to always fit the desired use case, which will make this convention obsolete.