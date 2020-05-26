Problem: Crashed at Meshing

Solution: try to reduce the value of maxPoints on the Meshing node to avoid using too much RAM & SWAP

Problem: An error happened in Meshing with unknown "17EPartitioningMode" and "16ERepartitionMode"

Solution: Do not change the default Partitioning and Repartition modes. The other ones are experimental.
If the process use too much RAM it is killed by the OS.

[#243](https://github.com/alicevision/meshroom/issues/243) [#303](https://github.com/alicevision/meshroom/issues/303)
[#876](https://github.com/alicevision/meshroom/issues/876)