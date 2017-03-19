# Introduction
The sparse coding approach is based on the estimation of the dictionary words (_bases_) ![](http://quicklatex.com/cache3/4b/ql_2a9ca9ba5e802fed320ee9102370f74b_l3.png), such that arbitrary data vector (_sample_) ![](http://quicklatex.com/cache3/a0/ql_05ac769e452b1b382d659a60d07893a0_l3.png) could be represented via a linear combination:
<p align="center"><img src="http://quicklatex.com/cache3/2a/ql_41ad7d8c4d2cc29535dfe66274206b2a_l3.png"></p>

where ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png) is the sparse dictionary and ![](http://quicklatex.com/cache3/55/ql_26b8f3fa40a513fbbf5182f1c0663655_l3.png) are the weighting coefficients (features) for every word and sample.

The core of the sparse coding approach is the estimation of the the sparse dictionary ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png), that we can use a linear combination of its words ![](http://quicklatex.com/cache3/4b/ql_2a9ca9ba5e802fed320ee9102370f74b_l3.png) to represent any data vector ![](http://quicklatex.com/cache3/a0/ql_05ac769e452b1b382d659a60d07893a0_l3.png). For better capture structures and patterns inherent in the data vectors, we use an over-complete dictionary, moreover, we want the linear combination to be sparse, which means there are only a very small part of the weighting coefficients in it are non-zero.

We turn the problem of the [Sparse Dictionary Learning](https://en.wikipedia.org/wiki/Sparse_dictionary_learning) into the following minimization problem:

<p align="center"><img src="http://quicklatex.com/cache3/be/ql_ced12819d5ea51def19b7aaf593090be_l3.png"></p>

here, for convenience, we designated through ![](http://quicklatex.com/cache3/1d/ql_eb379176601429b6bda7dd02335ed61d_l3.png) the set of all weighting coefficients and through ![](http://quicklatex.com/cache3/0a/ql_38541a0a76726804e7a9782cb5014b0a_l3.png) the set of all data vectors. The first term of our objective function ![](http://quicklatex.com/cache3/36/ql_493a84999c0775f02a4cc9c21bcc8a36_l3.png) is the error in reconstructing the data from the features using the basis; the second term ![](http://quicklatex.com/cache3/ca/ql_a38b5329f9d3b4f3de2718f7ca36eaca_l3.png) is a _sparsity_ penalty term to encourage the learned features to be sparse and the third term ![](http://quicklatex.com/cache3/7f/ql_03a362aec48059ed4c6e097a68370d7f_l3.png) is the _weight decay_ term, designed to keep the entries of ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png) small. 

Please note, that the sets ![](http://quicklatex.com/cache3/1d/ql_eb379176601429b6bda7dd02335ed61d_l3.png), ![](http://quicklatex.com/cache3/0a/ql_38541a0a76726804e7a9782cb5014b0a_l3.png) and the dictionary ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png) are represented as matrices with the following dimensions:

<p align="center"><img src="http://www.project-10.de/forum/download/file.php?id=149&mode=view"></p>

# Method

As the minimization problem described above can be solved with respect to either dictionary ![](http://quicklatex.com/cache3/f5/ql_8d3dc7b17da5b6389f52e0cd0da3f5f5_l3.png) or features ![](http://quicklatex.com/cache3/55/ql_26b8f3fa40a513fbbf5182f1c0663655_l3.png) while the other one of the two is fixed, most of the algorithms are based on the idea of iteratively updating one and the other:

<p align="center"><img src="http://quicklatex.com/cache3/db/ql_327336bc8b31ffe1279d0a53d754d6db_l3.png"></p>

There has been developed a number of algorithms to solve it, but let us concentrate on the [Gradient descent](https://en.wikipedia.org/wiki/Gradient_descent) algorithm, implemented in the DGM C++ library: 
* [SparseDictionary.h](https://github.com/Project-10/DGM/blob/master/modules/FEX/SparseDictionary.h)
* [SparseDictionary.cpp](https://github.com/Project-10/DGM/blob/master/modules/FEX/SparseDictionary.cpp) 

## Gradient Descent

# Code
## Dictionary training
```c++
using namespace DirectGraphicalModels;
using namespace DirectGraphicalModels::fex;

	...
	Mat img = imread("D:\\Data\\SparseCoding\\test_img_org_00.jpg", 0);
	CSparseCoding sc(img);

	Mat X;
	char  fileName[256];

	for (int i = 0; i < 100 /*438*/; i++) {
		printf("%d\n", i);
		sprintf(fileName, "D:\\Data\\SparseCoding\\test_img_org_%02d.jpg", i);
		Mat _img = imread(fileName, 0);
		if (_img.empty()) continue;
		Mat _X = CSparseDictionary::img2data(_img, 15);
		if (!_X.empty()) {
			if (X.empty()) _X.copyTo(X);
			X.push_back(Mat(_X));
		}
	} // i

	//X = CSparseDictionary::img2data(img, 7);
	printf("nSamples = %d\n", X.rows);
	parallel::shuffleRows(X);					
	sc.train(X, 1024, 2000, 1000);
	sc.save("D:\\Dictionaries\\dictionary_1024.dic");
	...
```

## Feature Extraction
```c++
	char str[256];

	CSparseDictionary sDictionary;
	sDictionary.load("D:\\Projects\\DGM\\etc\\scdictionaries\\dictionary_256_7.dic");
	Mat dictionary = sDictionary.getDictionary();
	int r = (sDictionary.getBlockSize() - 1) / 2;

	for (int m = 20; m <= 21; m++) {
		for (int i = 1; i <= 10; i++) {
			for (int a = 1; a < 12; a++) {
				int angle = a * 30;

				sprintf(str, "D:\\Data\\EMDS4\\Original_EM_Images\\t4-g%02d-%02d-%d.png", m, i, angle);
				printf("%s\n", str);
				Mat img = imread(str);

				vec_mat_t vFeatures = CSparseCoding::get_v(img, dictionary, sqNeighbourhood(r));

				Mat empty(img.size(), CV_8UC1, Scalar(0));
				while (vFeatures.size() % 3 != 0) vFeatures.push_back(empty);

				sprintf(str, "D:\\Data\\EMDS4\\Original_EM_Images\\t4-g%02d-%02d-%d_256", m, i, angle);
				_mkdir(str);

				int j = 0;
				for (size_t f = 0; f < vFeatures.size(); f += 3) {
					vec_mat_t::const_iterator first = vFeatures.begin() + f;
					vec_mat_t::const_iterator last = vFeatures.begin() + f + 3;
					vec_mat_t tmpVec(first, last);
					Mat tmpImg;
					merge(tmpVec, tmpImg);

					sprintf(str, "D:\\Data\\EMDS4\\Original_EM_Images\\t4-g%02d-%02d-%d_256\\t4-g%02d-%02d-fv%04d.bmp", m, i, angle, m, i, j);
					imwrite(str, tmpImg);
					j++;
				}
			} // a
		} // i
	} // m
```