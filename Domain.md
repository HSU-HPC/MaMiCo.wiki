The simulation domain is devided into _macroscopic cells_ in lexicographic ordering. These macroscopic cells are extended by a _ghost layer_ in each direction, effectively making the domain have a size of _GlobalNumberMacroscopicCells_d + 2_.

Every point within the simulation domain can be referenced by _globalCellIndex_, _localCellIndex_.

* _globalCellIndex_ can be expressed in terms of a vector index or a linearised index over the whole domain

* _local_ refers to an index being specific to a rank