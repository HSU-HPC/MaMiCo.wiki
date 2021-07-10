### Introduction
In general, [[Filter Junctions]] are used when multiple input cell data sets are required at once, e.g. when both unfiltered and smoothed MD data is processed. In most cases, these input sets are of identical shape and can be handled using identical indexing.  
For filtering efforts where a Junctor, i.e. a filter that takes more than one input set, asks for input sets of differing shapes, we can thus not store them in a `FilterJunction`.  

### `AsymmetricalFilterJunction`
We thus introduced a novel type of Junction omitting the restriction mentioned above. Such Junctions are restricted to two input partitions unlike regular `FilterJunctions`, which can any number of them.  
The following distinction is made between the two input partitions:  
1. _Primary_: The first set of cell data provided as input is chosen as primary. This means that its output will be used as the Junctions output. 
2. _Secondary_: The other input set is marked as secondary, meaning that it will not contribute to the Junction's output. It is only used in computations within this Junction, i.e. during the application of the Junction's asymmetrical Junctors. It is constant in the sense that such Junctors do not only return filtered versions of the primary input, meaning all Junctors in an asymmetrical Junction receive the same secondary input per coupling cycle.

It is important to separate these two cell data sets with caution at all times, as their mismatch in size can easily cause memory corruption and other severe errors when accidentally interchanged.

### `AsymmetricalFilterJunctor`
**TODO**  
A list of all available asymmetrical Junctors can be found [[here | List of Junctors]].

### Using Asymmetrical Filtering Components
In analogy to how the filtering system automatically deducts from its config whether to create a standard `FilterSequence` or a `FilterJunction`, explicit configuration is not required for asymmetrical Junctions and their Junctors either.  
Instead, the underlying `FilterPipeline` will look for the following:  
* **TODO**

### Future Plans
Supporting more than two input sets would be a possible future expansion of this concept. As there is currently no demand for this feature , this is however not planned to be implemented in the near future. 