# DGM Change Logs

## version: 1.4.2
_August 2016_

### DGM module
* new CInfer::getConfidence()
* new CInferTRW (*DGM* **inference** implementation instead of *Microsoft Research* **decoding** implementation)
* new CGraphLayered::marginalize()
* Support of high-dimensional feature spaces (> 256)
* Significant memory usage reduction for CTrainNodeCvGMM and CTrainNodeCvRF classes
* Bug fixing in the Microsoft Sherwood library and enabling the parallel implementation for CTrainNodeMsRF class

### FEX module
* new Hue-Saturation-Value feature
* new [Sparse Coding](Fast Sparse Coding Features) feature

### Other
* documentation style update
* license change