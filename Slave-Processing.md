The steps below are performed by the slave.

> import Masking as ma
> import PrepareInputs as pi
> import BoundaryRegularizationV2 as br

1. Prepare inputs - `pi.prepareInputs()`
2. Generate initial mask -  `ma.generateInitialMask()`
3. Generate markers for watershed segmentation - `ma.generateInitialMarkers()`
4. Perform Watershed segmentation - `ma.watershed2()`
5. Region merging - `ma.mergeRegionsBasicV2()` 
6. Basic boundary regularization - - `br.performBoundaryRegularizationV2()`
7. Build final mask - `ma.buildFinalMask()`