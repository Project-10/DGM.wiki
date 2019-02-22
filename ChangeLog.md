# DGM Change Logs

## version: 1.7.0
_February 2019_

This is our grand winter release which includes __dense graphical models__, supports __Linux__, __OpenCV v.4.0__, __C++17__ and has many other new features. The library interface has also undergone changes as massive refactoring was performed. The main emphasis of refactoring was on simplifying the user code needed to initialize and use the basic library classes. We have also started to monitor the quality of our code with [CodeFactor](https://www.codefactor.io) and got grade score __A__ (97,6%).

### Release highlights
- DGM is now available for Linux (Ubuntu 18.04) operating system (many thanks to @Genj1n). 
- DGM is now C++17 library and requires C++17-compliant compiler. However the roll-back to C++11 is straightforward.
- DGM now supports recently released OpenCV v.4.0 (many thanks to @TechnikEmpire). The support of OpenCV v.3.4 is still present.
- Two new tutorials:
  - [Demo Dense](http://research.project-10.de/dgmdoc/a01846.html) tutorial, which introduces new dense graphical models.
  - Advanced [Demo Param Estimation](http://research.project-10.de/dgmdoc/a01850.html) tutorial for using Powell search method. 
- Almost 10 new tests were added 

### DGM Module
- Complete (dense) graphical models were added to the model:
  - Graph classes: [CGraphDense](http://research.project-10.de/dgmdoc/a01294.html) and auxiliary [CGraphDenseExt](http://research.project-10.de/dgmdoc/a01298.html) and [CGraphDenseKit](http://research.project-10.de/dgmdoc/a01302.html).
  - Inference for the dense graphs [CInferDense](http://research.project-10.de/dgmdoc/a01366.html)
  - Dense graph edge models [IEdgeModel](http://research.project-10.de/dgmdoc/a01350.html)
- Graph extensions classes derived from [CGraphExt](http://research.project-10.de/dgmdoc/a01306.html), which significantly simplify building and filling the 2D graphical models used for image classification. In addition, with help of the [CGraphPairwiseExt](http://research.project-10.de/dgmdoc/a01330.html) class the training of the graph edges was also simplified in terms of the required user code.
- Factory methods were added, which allow for creating objects of a library in a way such that it doesn’t have tight coupling with the class hierarchy of the library.
  - Graph and dependent objects factory [CGraphKit](http://research.project-10.de/dgmdoc/a01310.html)
  - Node trainer factory [CTrainNode::create()](http://research.project-10.de/dgmdoc/a01478.html#a135c370f3e0494133d2f5f83ab8da474)
  - Edge trainer factory [CTrainEdge::create()](http://research.project-10.de/dgmdoc/a01450.html#a16662e691fa73e9e6566c95c00360511)
- Refactored classes (with subsequent change of the interface). Refactoring mainly included substitution of pointers with references, raw pointers with smart pointers, protected member-variables with private
member-variables and removing friend classes.
  - Added default and optional __group id__ on adding new graph edge or arc
  - [CGraph](http://research.project-10.de/dgmdoc/a01282.html) and [CGraphLayeredExt](http://research.project-10.de/dgmdoc/a01314.html) (renamed from IGraph and CGraphLayered respectively)
  - [CTrainEdge](http://research.project-10.de/dgmdoc/a01450.html)
  - [CDecode](http://research.project-10.de/dgmdoc/a01258.html), [CInfer](http://research.project-10.de/dgmdoc/a01358.html) and [CInferExact](http://research.project-10.de/dgmdoc/a01370.html)
  - [CPowell](http://research.project-10.de/dgmdoc/a01426.html)
- Boost library was removed from the 3rdparty code. Subsequently CGraphBoost was moved to a separate branch.
 
### VIS Module
 - Visualization module now supports recently released glew v.2.1 

## version: 1.6.0
_July 2018_

We are glad to present our next _big_ release of DGM, v.1.6.0, which summarizes the v.1.5.x line with further improvements and bug fixes. This is the first __cross-platform__ release: since now on the DGM library is available also for __MacOS__. 


## version: 1.5.3
_December 2017_

In this update three new unary classifiers appear and the [Google Test](https://github.com/google/googletest) framework is incorporated into the DGM library. In order to use it with Visual Studio please use this [Google Test Adapter](https://marketplace.visualstudio.com/items?itemName=ChristianSoltenborn.GoogleTestAdapter).

### DGM Module
- Three new unary classifiers were added:
    - OpenCV Artificial Neural Network: [CTrainNodeCvANN](http://research.project-10.de/dgmdoc/a00848.html)
    - OpenCV _k_-Nearest Neighbors: [CTrainNodeCvKNN](http://research.project-10.de/dgmdoc/a00868.html)
    - OpenCV Support Vector Machine: [CTrainNodeCvSVM](http://research.project-10.de/dgmdoc/a00884.html) (beta version)
- Unary classifier [CTrainNodeKNN](http://research.project-10.de/dgmdoc/a00904.html) was optimized for speed and now is **2.3** times faster than in v.1.5.2
- Unary classifier [CTrainNodeGMM](http://research.project-10.de/dgmdoc/a00896.html) was deeply revised:
   - Bug [_"CKDGauss: Compound Plus Operator error"_](https://github.com/Project-10/DGM/issues/4) was fixed
   - Bug in CTrainNodeGMM::getDivergence() was fixed
- Bug [_"CTrainNodeCvRF: serialization problem"_](https://github.com/Project-10/DGM/issues/8) was fixed in new OpenCV v.3.4.0
- Documentation for [Average Precision](http://research.project-10.de/dgmdoc/a00622.html#ga4c0da3ced29c7e3b68c8fa645b8f1d4f) was updated



## version: 1.5.2
_June 2017_

The library now has DGMConfig.cmake files to be easily integrated in other projects with CMake

### DGM Module
- New advanced tutorial [_"Demo Random Model"_](http://research.project-10.de/dgmdoc/a00985.html) was added
- Tutorials [_"Demo Train"_](http://research.project-10.de/dgmdoc/a00984.html) and [_"Demo Visualization"_](http://research.project-10.de/dgmdoc/a00988.html) were updated
- New unary classifier [CTrainNodeKNN](http://research.project-10.de/dgmdoc/a00904.html) was added
- Support for partition function in [getNodePotentials(..., __float Z__)](http://research.project-10.de/dgmdoc/a00828.html#a48f7735dec06926cf60d6554eee86990) methods was added
- New namespaces, containing useful in classification functions:
    - [Timer](http://research.project-10.de/dgmdoc/a00619.html) for estimation the efficiency of methods
    - [Serialize](http://research.project-10.de/dgmdoc/a00618.html) for easy saving and loading OpenCV containers
- New undelying classes:
    - [CSamplesAccumulator](http://research.project-10.de/dgmdoc/a00796.html), for accumulating the training samples in memory
    - [CKDTree](http://research.project-10.de/dgmdoc/a00748.html) and [CKDNode](http://research.project-10.de/dgmdoc/a00744.html), implementing k-d tree data structure for efficient search of the nearest neighbors in the feature space
- Parallel implementation of sample sorting algorithm [parallel::sortRows()](http://research.project-10.de/dgmdoc/a00615.html#a475694bfdfef0543e269666ecc7cbab3)
- GPU-based implementation of matrix multiplication calculation
- [CTrainNodeCvRF::calculateNodePotentials()](http://research.project-10.de/dgmdoc/a00828.html#abee770e2b204697090fc37eeb8dfa872) now normalizes potentials
- New block processing (compact notation) for image per-pixel classification: 
    - __CV_32FC(nStates)__ = [CTrainNode::getNodePotentials](http://research.project-10.de/dgmdoc/a00828.html#a2439881e47e912cd672bbe2cf6f688a2)( __CV_8UC(nFeatures)__ ) and
    - [CGraphExt::setNodes](http://research.project-10.de/dgmdoc/a00684.html#a8bd57164c5c5958b1bb7ed49ae3a480e)( __CV_32FC(nStates)__ )
- __CGraphLayered::fillNodes()__ is deprecated

### FEX Module
- Support of the 16-bit data for Sparse Coding features

## version: 1.5.1
_December 2016_

### DGM module
- Support of the Multi-Layer graphical models: [class CGraphLayered](http://research.project-10.de/dgm/doc/a00039.html)
- Block training for the Edges: [CTrainEdge::addFeatureVecs()](http://research.project-10.de/dgm/doc/a00070.html#a33aa8ab68d7596bf10fcc697742c4745) and Links: [CTrainLink::addFeatureVec()](http://research.project-10.de/dgm/doc/a00075.html#aad578576e6fd74adc18fbea0f9918b66)
- Edge groups were introduced: [defineEdgeGroup()](http://research.project-10.de/dgm/doc/a00039.html#ac973d40de9d6d6868c12662b977dcefd), [setGroupPot()](http://research.project-10.de/dgm/doc/a00039.html#a632d0caa7ab9499c5fefc15432d315f2)
- New functions in the [IGraph](http://research.project-10.de/dgm/doc/a00094.html) class interface: [isEdgeExists()](http://research.project-10.de/dgm/doc/a00091.html#adf2e0666a50c6e4d3fab703eb8d0e2f2), [isEdgeArc()](http://research.project-10.de/dgm/doc/a00091.html#ac880f2598cb554113b8b077d4d39f461) and [isArcExists()](http://research.project-10.de/dgm/doc/a00091.html#a8524cf98cabf94ae13db3a8775dded14)
- New tutorial in solving __stereo correspondance__ problem: [Demo Stereo](http://research.project-10.de/dgm/doc/a00010.html)
- The __maxSamples__ functionality is enabled for the CTrainNodeMsRF and CTrainNodeCvGMM classes and deeply revised for the CTrainNodeCvRF class. Memory consumption is reduced
- New flag __doClean__: [ITrain::train(bool __doClean__)](http://research.project-10.de/dgm/doc/a00094.html#a06cc8e7e781de6d80d691677be164f6d), allowing to automatic deletion of the training data after the training
- New [Average Precision](http://research.project-10.de/dgm/doc/a00265.html#ga4c0da3ced29c7e3b68c8fa645b8f1d4f) evaluation method is added
- Bug in parallel::gemm() was fixed
- Bug (memory leakage) in CTrainNode::addFeatureVec() was fixed 
- Bug in destructors of CTrainNodeCvRF and CTrainNodeCvGMM was fixed

### FEX module
- Extraction of the [_global_ features](http://research.project-10.de/dgm/doc/a00268.html) was introduced 
- New [_global_ namespace](http://research.project-10.de/dgm/doc/a00249.html), collecting methods for the global features extraction
- New [_colorspaces_ namespace](http://research.project-10.de/dgm/doc/a00254.html), collecting methods for color representation in different color spaces
- New [SIFT feature](http://research.project-10.de/dgm/doc/a00065.html) extractor
- New [CCommonFeatureExtractor::autoContrast()](http://research.project-10.de/dgm/doc/a00026.html#ac3366b1e1e84860b2272968658e41879) and [CCommonFeatureExtractor::thresholding()](http://research.project-10.de/dgm/doc/a00026.html#ad11e278608cbbd0e149062507817666b) auxiliary functions

### VIS module
- OpenGL 3D Graph Visualizer: [showGraph3D()](http://research.project-10.de/dgm/doc/a00269.html#ga43f69d462451d11e272710f37fb7db61) with user interaction
- The user interaction was also added to the histogram viewer: [CMarkerHistogram::showHistogram()](http://research.project-10.de/dgm/doc/a00052.html#ae88b6ea840eb7e785b42d81fc59a9a37)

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