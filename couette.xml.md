This section explains the xml-tags and values in the `couette.xml` configuration file.

Execute `config-generator/run` in the [examples](https://github.com/HSU-HPC/MaMiCo/tree/master/examples) folder in order to create this file with some basic settings.  
(*Deprecated:* Some template configurations are also provided in the [examples](https://github.com/HSU-HPC/MaMiCo/tree/master/examples) folder.)

In the following (sub)sections, the keys to the corresponding XML tags under `<scenario-configuration>` are explained.

### **couette-test**
### domain
Key|Example Value|Description
---|---|---
`channelheight`|`50`|The distance along the z-axis of the two parallel walls enclosing the domain. The domain is defined as being cubic, thus also the total domain size is dictated by this value.
`wall-init-velocity`|`"0.0 ; 0.0 ; 0.0"`|The initial velocity of the wall, stored in a 3-dimensional double-valued vector. Note that it will only be used when `wall-init-cycles` is unequal to zero.
`wall-init-cycles`|`0`|The number of coupling cycles in which the velocity defined in `wall-init-velocity` instead of `wall-velocity` is to be used. The transition from `wall-init-velocity` to `wall-velocity` will not be interpolated. There is no interpolation between `wall-init-velocity` and `wall-velocity`.
`wall-velocity`|`"0.5 ; 0.0 ; 0.0"`|The velocity of the wall, stored in a 3-dimensional double-valued vector.
`wall-oscilations`|`0`|Can be used to set an oscilating velocity of the wall which is defined by the following formula `wall-velocity * cos(2PI * wall-oscillations * CYCLE / coupling-cycles)`. Thus the value `wall-oscilations` sets the number of periods that are run over during the simulation.
  
### coupling
Key|Example Value|Description
---|---|---
`coupling-cycles`|`50`|The total number of coupling cycles to run during the simulation, where each cycle comprises the defined number of MD time steps. Sensible values range from ~200-5000
`two-way-couping`|`"no"`|If enabled (`"yes"`), MD data is used as boundary conditions for macro solver. Best leave set to `"no"`.
`send-from-md-to-macro`|`"yes"`|If enabled MD data is transferred, merging and communications to macroscopic solver ranks is allowed. This will **NOT** let MD results influence the marco-scale solver but it used for the generation of .csv-files.
`send-from-macro-to-md`|`"yes"`|Enables data extraction from couette solver and communication to MD ranks. Recommended to be set to `"yes"`.
`filter-init-cycles`|`0`|Number of cycles with two-way-coupling and compute-snr disabled at simulation startup, used for initialisation of noise filter.
`write-csv-every-timestep`|`10`|Determines interval in which MD-data is written to generated .csv-files for evaluation after the simulation. Use `0` to disable this feature. 
`compute-snr`|`"no"`|If enabled (`"yes"`), the computed signal-to-noise ratio between filter output and the macroscopic solver is written to stdout. Only use this feature for sequential test!
  
### macroscopic-solver
* type
* viscosity
* number-of-processes
* plot-every-timestep
* init-advance-cycles
* foam-setup-directory
* foam-setup-folder
* boundaries-with-MD

### microscopic-solver
* type
* temperature
* equilibrium-steps
* number-of-simulations
* density  

### mamico
### macroscopic-cell-configuration
* cell-size
* linked-cells-per-macroscopic-cell
* write-every-microscopic-timestep
* microscopic-filename
* write-every-macroscopic-timestep
* macroscopic-filename

### particle-insertion
* type
* maximum-number-of-iterations
* maximum-number-of-restarts
* insert-every-timestep
* tolerance

### momentum-insertion
* type
* outermost-overlap-layer
* innermost-overlap-layer

### tranfer-strategy
* type
* mass-flux-west
* mass-flux-east
* mass-flux-north
* mass-flux-south
* mass-flux-bottom
* mass-flux-top
* shift-by-timesteps

### boundary-force
* type
  >standard value is `zhou-boundary-force`. The Zhou boundary force compensates for the fact that at the boundaries of the MD domains there are no further molecules to effect the 
* west
* east
* north
* south
* bottom
* top
* density
* temperature

### parallel-topology
* type

### thermostat
* type
* number-layers

### **molecular-dynamics**
### molecule-configuration
* mass
* temperature
* sigma
* epsilon
* mean-velocity

### mpi-configuration
* number-of-processes

### simulation-configuration
* dt 
  >time step size within the molecular dynamics solver. Best leave to the standard value of 0.005 to avoid instability<
* number-of-timesteps
* reorganise-memory-every-timesteps
* cumpute-macroscopic-quantities-every-timestep
* fix-seed

### vtk-configuration
* filename
* write-every-timestep

### adios2-configuration
* directory-name
* write-every-timestep

### checkpoint-configuration
* filename
* write-every-timestep

### domain-configuration
* xy____init-from-sequential-checkpoint
* molecules-per-direction
* domain-size
* domain-offset
* cutoff-radius
* linked-cell-size
* k_B
* block-size

*[multiple directions] 

### molecular-dynamics

### filter-pipeline
### per-instance
* output

### post-multi-instance
* output