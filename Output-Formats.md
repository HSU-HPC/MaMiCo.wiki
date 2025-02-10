# Output File Formats

## SimpleMD Checkpoints
SimpleMD checkpoints are plain ASCII files contianing $n+1$ lines for a scenario with $n$ molecules.  
The first line contains the number of molecules and the dimensions of the simulation (`2` or `3`).

Example:
```
<n_molecules> 3
<pos_x> <pos_y> <pos_z> <vel_x> <vel_y> <vel_z> <force_x> <force_y> <force_z>
<pos_x> <pos_y> <pos_z> <vel_x> <vel_y> <vel_z> <force_x> <force_y> <force_z>
...
```
