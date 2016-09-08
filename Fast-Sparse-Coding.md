# Introduction
The sparse coding approach is based on the estimation of the dictionary words (_bases_) ![](http://quicklatex.com/cache3/4b/ql_2a9ca9ba5e802fed320ee9102370f74b_l3.png), such that arbitrary data vector (_sample_) ![](http://quicklatex.com/cache3/a0/ql_05ac769e452b1b382d659a60d07893a0_l3.png) could be represented via a linear combination:
<p align="center"><img src="http://quicklatex.com/cache3/2a/ql_41ad7d8c4d2cc29535dfe66274206b2a_l3.png"></p>

where ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png) is the sparse dictionary and ![](http://quicklatex.com/cache3/55/ql_26b8f3fa40a513fbbf5182f1c0663655_l3.png) are the weighting coefficients for every word and sample.

The core of the sparse coding approach is the estimation of the the sparse dictionary ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png), that we can use a linear combination of its words ![](http://quicklatex.com/cache3/4b/ql_2a9ca9ba5e802fed320ee9102370f74b_l3.png) to represent any data vector ![](http://quicklatex.com/cache3/a0/ql_05ac769e452b1b382d659a60d07893a0_l3.png). For better capture structures and patterns inherent in the data vectors, we use an over-complete dictionary, moreover, we want the linear combination to be sparse, which means there are only a very small part of the weighting coefficients in it are non-zero.

We turn the problem of the [Sparse Dictionary Learning](https://en.wikipedia.org/wiki/Sparse_dictionary_learning) into the following minimization problem:

<p align="center"><img src="http://quicklatex.com/cache3/be/ql_ced12819d5ea51def19b7aaf593090be_l3.png"></p>

here, for convenience, we designated through ![](http://quicklatex.com/cache3/1d/ql_eb379176601429b6bda7dd02335ed61d_l3.png) the set of all weighting coefficients and through ![](http://quicklatex.com/cache3/0a/ql_38541a0a76726804e7a9782cb5014b0a_l3.png) the set of all samples. These sets and the dictionary ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png) are represented as matrices with the following dimensions:

<p align="center"><img src="http://www.project-10.de/forum/download/file.php?id=148&mode=view" width="80%"></p>

