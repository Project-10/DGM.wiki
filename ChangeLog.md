# DGM Change Logs

## version: 1.5.1
__December 2016_

## version: 1.5.0
_September 2016_

In this version the physical project structure of the library was deeply revised: now [CMake](https://cmake.org/) is needed to build the project. Moreover, new visualization module __VIS__ is added.

### VIS module
VIS module provides with a variety of tools for visualizing and analyzing used data as well as intermediate and final results. For user interaction capacity, there are functions, which allow for handling the mouse clicks over the figures. Please see our tutorial __Demo Visualization__ for more details.

### DGM module
* new CGraphWeiss class
* class CRandom was deeply reworked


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