# SimpleMD Checkpoints
SimpleMD checkpoints are plain ASCII files contianing $n+1$ lines for a scenario with $n$ molecules.  
The first line contains the number of molecules and the dimensions of the simulation (`2` or `3`).

__Example:__
```
<molecules> 3
<pos_x> <pos_y> <pos_z> <vel_x> <vel_y> <vel_z> <force_x> <force_y> <force_z>
<pos_x> <pos_y> <pos_z> <vel_x> <vel_y> <vel_z> <force_x> <force_y> <force_z>
...times <molecules>
```

# VTK
VTK files are generated using the [legacy ASCII format](https://docs.vtk.org/en/latest/design_documents/VTKFileFormats.html#simple-legacy-formats).

## Macroscopic Solver
The `coupling::solvers::NumericalSolver` writes to `<solver>Couette_r<rank>_c<timestep>.vtk` where `<solver>` may be either "LB" or "FD".
For $n$ lattice cells the file contains three datasets with $n$ values each:
+ Flag (s. below)
+ Density
+ Velocity (xyz)

__Flags:__
|Value|Flag|Description|
|--:|---|---|
1|FLUID | Normal fluid cell
2|NO_SLIP | Cell on the no slip (non-moving) wall
3|MOVING_WALL | Cell on the moving wall
4|PERIODIC | Cell on a periodic boundary
5|MD_BOUNDARY | Cell on the boundary to md
6|PARALLEL_BOUNDARY | Cell on a inner boundary of a splitted

__Example:__
```
# vtk DataFile Version 2.0
MaMiCo NumericalSolver
ASCII

DATASET STRUCTURED_GRID
DIMENSIONS <x+3> <y+3> <z+3>
POINTS <points> float
<point_x> <point_y> <point_z>
...times <points>

CELL_DATA <cells>
SCALARS flag float 1
LOOKUP_TABLE default
<flag>
...times <cells>

SCALARS density float 1 
LOOKUP_TABLE default
<density>
...times <cells>

VECTORS velocity float
<vel_x> <vel_y> <vel_z>
...times <cells>
```
__Note:__
+ `<cells>` $=(x+2)\times (y+2)\times (z+2)$ includes two boundary cells in every dimension.
+ `<points>` $=(x+3)\times (y+3)\times (z+3)$ defines the grid where each cell has four corners.
