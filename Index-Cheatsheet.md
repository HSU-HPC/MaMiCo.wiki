For the following (default / template configuration):

* an MD30 domain
* cell size 2.5 (i.e. linked cell size and macroscopic cell size)
* outermost-overlap-layer="2"
* innermost-overlap-layer="3"

you will yield this structure:

| 0  | 1 | 2   | 3   | 4    | 5    | 6    | 7    | 8    | 9    | 10  | 11  | 12 | 13 |
|----|---|-----|-----|------|------|------|------|------|------|-----|-----|----|----|
| GL | M | VEL | VEL | MD2M | MD2M | MD2M | MD2M | MD2M | MD2M | VEL | VEL | M  | GL |

where the upper row contains the global index of the macroscopic cell (in one of the spatial dimensions, i.e. one of the components of a vector index), and the lower row contains the type of the cell:

* **GL** = ghost layer, i.e. macroscopic cell outside the MD domain
* **M** = mass transfer, cell where USHER is active, if enabled
* **VEL** = velocity transfer cell, macro -> MD
* **MD2M** = 'MD -> Macro' domain = i.e. filtering domain = 'inner' MD domain

# Indexing refactoring cheatsheet

| Legacy                                                |     | New System                                    |
|-------------------------------------------------------|-----|-----------------------------------------------|
| `indexConversion.getRank()`                           | = > | `IDXS.getRank()`                              |
| `indexConversion.getLocalNumberCouplingCells()`       | = > | `I11::numberCellsInDomain`                    |
| `TransferStrategy::getLocalNumberCouplingCells()`     | = > | `I02::linearNumberCellsInDomain`              |
| `indexConversion.getCouplingCellSize()`               | = > | `IDXS.getCouplingCellSize()`                  |
| `_indexConversion->getRanksForCouplingCell()`         | = > | `IDXS.getRanksForGlobalIndex(idx)`            |
| `_indexConversion->getUniqueRankForCouplingCell(idx)` | = > | `IDXS.getUniqueRankForCouplingCell(idx)`      |
