# scikit-learn class inventory

- Scope: top-level classes defined under `sklearn/` in installed `scikit-learn 1.8.0`.
- Coverage: Python (`.py`) and Cython (`.pyx`) source files.
- Excluded: `tests/` directories.
- Total classes: **582**

## Class counts by top-level directory

| 디렉토리 | 클래스 수 |
|---|---:|
| `utils` | 76 |
| `externals` | 67 |
| `(root)` | 64 |
| `linear_model` | 57 |
| `ensemble` | 37 |
| `model_selection` | 37 |
| `tree` | 36 |
| `cluster` | 23 |
| `gaussian_process` | 21 |
| `preprocessing` | 20 |
| `_loss` | 19 |
| `decomposition` | 18 |
| `neighbors` | 16 |
| `metrics` | 15 |
| `feature_selection` | 13 |
| `covariance` | 9 |
| `svm` | 9 |
| `feature_extraction` | 8 |
| `neural_network` | 7 |
| `manifold` | 6 |
| `cross_decomposition` | 5 |
| `impute` | 5 |
| `semi_supervised` | 4 |
| `compose` | 3 |
| `mixture` | 3 |
| `inspection` | 2 |
| `datasets` | 1 |
| `frozen` | 1 |

## Full table

| 경로 | 클래스 | 클래스 설명 |
|---|---|---|
| `sklearn/_loss/link.py` | `BaseLink` | Abstract base class for differentiable, invertible link functions. |
| `sklearn/_loss/link.py` | `HalfLogitLink` | Half the logit link function g(x)=1/2 * logit(x). |
| `sklearn/_loss/link.py` | `IdentityLink` | The identity link function g(x)=x. |
| `sklearn/_loss/link.py` | `Interval` | Simple interval object used to validate numeric bounds. |
| `sklearn/_loss/link.py` | `LogitLink` | The logit link function g(x)=logit(x). |
| `sklearn/_loss/link.py` | `LogLink` | The log link function g(x)=log(x). |
| `sklearn/_loss/link.py` | `MultinomialLogit` | The symmetric multinomial logit function. |
| `sklearn/_loss/loss.py` | `AbsoluteError` | Absolute error with identity link, for regression. |
| `sklearn/_loss/loss.py` | `BaseLoss` | Base class for a loss function of 1-dimensional targets. |
| `sklearn/_loss/loss.py` | `ExponentialLoss` | Exponential loss with (half) logit link, for binary classification. |
| `sklearn/_loss/loss.py` | `HalfBinomialLoss` | Half Binomial deviance loss with logit link, for binary classification. |
| `sklearn/_loss/loss.py` | `HalfGammaLoss` | Half Gamma deviance loss with log-link, for regression. |
| `sklearn/_loss/loss.py` | `HalfMultinomialLoss` | Categorical cross-entropy loss, for multiclass classification. |
| `sklearn/_loss/loss.py` | `HalfPoissonLoss` | Half Poisson deviance loss with log-link, for regression. |
| `sklearn/_loss/loss.py` | `HalfSquaredError` | Half squared error with identity link, for regression. |
| `sklearn/_loss/loss.py` | `HalfTweedieLoss` | Half Tweedie deviance loss with log-link, for regression. |
| `sklearn/_loss/loss.py` | `HalfTweedieLossIdentity` | Half Tweedie deviance loss with identity link, for regression. |
| `sklearn/_loss/loss.py` | `HuberLoss` | Huber loss, for regression. |
| `sklearn/_loss/loss.py` | `PinballLoss` | Quantile loss aka pinball loss, for regression. |
| `sklearn/base.py` | `_UnstableArchMixin` | Mark estimators that are non-determinstic on 32bit or PowerPC |
| `sklearn/base.py` | `BaseEstimator` | Base class for all estimators in scikit-learn. |
| `sklearn/base.py` | `BiclusterMixin` | Mixin class for all bicluster estimators in scikit-learn. |
| `sklearn/base.py` | `ClassifierMixin` | Mixin class for all classifiers in scikit-learn. |
| `sklearn/base.py` | `ClassNamePrefixFeaturesOutMixin` | Mixin class for transformers that generate their own names by prefixing. |
| `sklearn/base.py` | `ClusterMixin` | Mixin class for all cluster estimators in scikit-learn. |
| `sklearn/base.py` | `DensityMixin` | Mixin class for all density estimators in scikit-learn. |
| `sklearn/base.py` | `MetaEstimatorMixin` | Mixin class for all meta estimators in scikit-learn. |
| `sklearn/base.py` | `MultiOutputMixin` | Mixin to mark estimators that support multioutput. |
| `sklearn/base.py` | `OneToOneFeatureMixin` | Provides get_feature_names_out for simple transformers. |
| `sklearn/base.py` | `OutlierMixin` | Mixin class for all outlier detection estimators in scikit-learn. |
| `sklearn/base.py` | `RegressorMixin` | Mixin class for all regression estimators in scikit-learn. |
| `sklearn/base.py` | `TransformerMixin` | Mixin class for all transformers in scikit-learn. |
| `sklearn/calibration.py` | `_CalibratedClassifier` | Pipeline-like chaining a fitted classifier and its fitted calibrators. |
| `sklearn/calibration.py` | `_SigmoidCalibration` | Sigmoid regression model. |
| `sklearn/calibration.py` | `_TemperatureScaling` | Temperature scaling model. |
| `sklearn/calibration.py` | `CalibratedClassifierCV` | Calibrate probabilities using isotonic, sigmoid, or temperature scaling. |
| `sklearn/calibration.py` | `CalibrationDisplay` | Calibration curve (also known as reliability diagram) visualization. |
| `sklearn/cluster/_affinity_propagation.py` | `AffinityPropagation` | Perform Affinity Propagation Clustering of data. |
| `sklearn/cluster/_agglomerative.py` | `AgglomerativeClustering` | Agglomerative Clustering. |
| `sklearn/cluster/_agglomerative.py` | `FeatureAgglomeration` | Agglomerate features. |
| `sklearn/cluster/_bicluster.py` | `BaseSpectral` | Base class for spectral biclustering. |
| `sklearn/cluster/_bicluster.py` | `SpectralBiclustering` | Spectral biclustering (Kluger, 2003) [1]_. |
| `sklearn/cluster/_bicluster.py` | `SpectralCoclustering` | Spectral Co-Clustering algorithm (Dhillon, 2001) [1]_. |
| `sklearn/cluster/_birch.py` | `_CFNode` | Each node in a CFTree is called a CFNode. |
| `sklearn/cluster/_birch.py` | `_CFSubcluster` | Each subcluster in a CFNode is called a CFSubcluster. |
| `sklearn/cluster/_birch.py` | `Birch` | Implements the BIRCH clustering algorithm. |
| `sklearn/cluster/_bisect_k_means.py` | `_BisectingTree` | Tree structure representing the hierarchical clusters of BisectingKMeans. |
| `sklearn/cluster/_bisect_k_means.py` | `BisectingKMeans` | Bisecting K-Means clustering. |
| `sklearn/cluster/_dbscan.py` | `DBSCAN` | Perform DBSCAN clustering from vector array or distance matrix. |
| `sklearn/cluster/_feature_agglomeration.py` | `AgglomerationTransform` | A class for feature agglomeration via the transform interface. |
| `sklearn/cluster/_hdbscan/_tree.pyx` | `TreeUnionFind` | Union-find data structure specialized for HDBSCAN tree construction. |
| `sklearn/cluster/_hdbscan/hdbscan.py` | `HDBSCAN` | Cluster data using hierarchical density-based clustering. |
| `sklearn/cluster/_hierarchical_fast.pyx` | `UnionFind` | Union-find data structure used to maintain cluster merges. |
| `sklearn/cluster/_hierarchical_fast.pyx` | `WeightedEdge` | Weighted edge structure used in hierarchical clustering. |
| `sklearn/cluster/_kmeans.py` | `_BaseKMeans` | Base class for KMeans and MiniBatchKMeans |
| `sklearn/cluster/_kmeans.py` | `KMeans` | K-Means clustering. |
| `sklearn/cluster/_kmeans.py` | `MiniBatchKMeans` | Mini-Batch K-Means clustering. |
| `sklearn/cluster/_mean_shift.py` | `MeanShift` | Mean shift clustering using a flat kernel. |
| `sklearn/cluster/_optics.py` | `OPTICS` | Estimate clustering structure from vector array. |
| `sklearn/cluster/_spectral.py` | `SpectralClustering` | Apply clustering to a projection of the normalized Laplacian. |
| `sklearn/compose/_column_transformer.py` | `ColumnTransformer` | Applies transformers to columns of an array or pandas DataFrame. |
| `sklearn/compose/_column_transformer.py` | `make_column_selector` | Create a callable to select columns to be used with ColumnTransformer. |
| `sklearn/compose/_target.py` | `TransformedTargetRegressor` | Meta-estimator to regress on a transformed target. |
| `sklearn/covariance/_elliptic_envelope.py` | `EllipticEnvelope` | An object for detecting outliers in a Gaussian distributed dataset. |
| `sklearn/covariance/_empirical_covariance.py` | `EmpiricalCovariance` | Maximum likelihood covariance estimator. |
| `sklearn/covariance/_graph_lasso.py` | `BaseGraphicalLasso` | Internal base class for Graphical Lasso covariance estimators. |
| `sklearn/covariance/_graph_lasso.py` | `GraphicalLasso` | Sparse inverse covariance estimation with an l1-penalized estimator. |
| `sklearn/covariance/_graph_lasso.py` | `GraphicalLassoCV` | Sparse inverse covariance w/ cross-validated choice of the l1 penalty. |
| `sklearn/covariance/_robust_covariance.py` | `MinCovDet` | Minimum Covariance Determinant (MCD): robust estimator of covariance. |
| `sklearn/covariance/_shrunk_covariance.py` | `LedoitWolf` | LedoitWolf Estimator. |
| `sklearn/covariance/_shrunk_covariance.py` | `OAS` | Oracle Approximating Shrinkage Estimator. |
| `sklearn/covariance/_shrunk_covariance.py` | `ShrunkCovariance` | Covariance estimator with shrinkage. |
| `sklearn/cross_decomposition/_pls.py` | `_PLS` | Partial Least Squares (PLS) |
| `sklearn/cross_decomposition/_pls.py` | `CCA` | Canonical Correlation Analysis, also known as "Mode B" PLS. |
| `sklearn/cross_decomposition/_pls.py` | `PLSCanonical` | Partial Least Squares transformer and regressor. |
| `sklearn/cross_decomposition/_pls.py` | `PLSRegression` | PLS regression. |
| `sklearn/cross_decomposition/_pls.py` | `PLSSVD` | Partial Least Square SVD. |
| `sklearn/datasets/_openml.py` | `OpenMLError` | HTTP 412 is a specific OpenML error code, indicating a generic error |
| `sklearn/decomposition/_base.py` | `_BasePCA` | Base class for PCA methods. |
| `sklearn/decomposition/_dict_learning.py` | `_BaseSparseCoding` | Base class from SparseCoder and DictionaryLearning algorithms. |
| `sklearn/decomposition/_dict_learning.py` | `DictionaryLearning` | Dictionary learning. |
| `sklearn/decomposition/_dict_learning.py` | `MiniBatchDictionaryLearning` | Mini-batch dictionary learning. |
| `sklearn/decomposition/_dict_learning.py` | `SparseCoder` | Sparse coding. |
| `sklearn/decomposition/_factor_analysis.py` | `FactorAnalysis` | Factor Analysis (FA). |
| `sklearn/decomposition/_fastica.py` | `FastICA` | FastICA: a fast algorithm for Independent Component Analysis. |
| `sklearn/decomposition/_incremental_pca.py` | `IncrementalPCA` | Incremental principal components analysis (IPCA). |
| `sklearn/decomposition/_kernel_pca.py` | `KernelPCA` | Kernel Principal component analysis (KPCA). |
| `sklearn/decomposition/_lda.py` | `LatentDirichletAllocation` | Latent Dirichlet Allocation with online variational Bayes algorithm. |
| `sklearn/decomposition/_nmf.py` | `_BaseNMF` | Base class for NMF and MiniBatchNMF. |
| `sklearn/decomposition/_nmf.py` | `MiniBatchNMF` | Mini-Batch Non-Negative Matrix Factorization (NMF). |
| `sklearn/decomposition/_nmf.py` | `NMF` | Non-Negative Matrix Factorization (NMF). |
| `sklearn/decomposition/_pca.py` | `PCA` | Principal component analysis (PCA). |
| `sklearn/decomposition/_sparse_pca.py` | `_BaseSparsePCA` | Base class for SparsePCA and MiniBatchSparsePCA |
| `sklearn/decomposition/_sparse_pca.py` | `MiniBatchSparsePCA` | Mini-batch Sparse Principal Components Analysis. |
| `sklearn/decomposition/_sparse_pca.py` | `SparsePCA` | Sparse Principal Components Analysis (SparsePCA). |
| `sklearn/decomposition/_truncated_svd.py` | `TruncatedSVD` | Dimensionality reduction using truncated SVD (aka LSA). |
| `sklearn/discriminant_analysis.py` | `DiscriminantAnalysisPredictionMixin` | Mixin class for QuadraticDiscriminantAnalysis and NearestCentroid. |
| `sklearn/discriminant_analysis.py` | `LinearDiscriminantAnalysis` | Linear Discriminant Analysis. |
| `sklearn/discriminant_analysis.py` | `QuadraticDiscriminantAnalysis` | Quadratic Discriminant Analysis. |
| `sklearn/dummy.py` | `DummyClassifier` | DummyClassifier makes predictions that ignore the input features. |
| `sklearn/dummy.py` | `DummyRegressor` | Regressor that makes predictions using simple rules. |
| `sklearn/ensemble/_bagging.py` | `BaggingClassifier` | A Bagging classifier. |
| `sklearn/ensemble/_bagging.py` | `BaggingRegressor` | A Bagging regressor. |
| `sklearn/ensemble/_bagging.py` | `BaseBagging` | Base class for Bagging meta-estimator. |
| `sklearn/ensemble/_base.py` | `_BaseHeterogeneousEnsemble` | Base class for heterogeneous ensemble of learners. |
| `sklearn/ensemble/_base.py` | `BaseEnsemble` | Base class for all ensemble classes. |
| `sklearn/ensemble/_forest.py` | `BaseForest` | Base class for forests of trees. |
| `sklearn/ensemble/_forest.py` | `ExtraTreesClassifier` | An extra-trees classifier. |
| `sklearn/ensemble/_forest.py` | `ExtraTreesRegressor` | An extra-trees regressor. |
| `sklearn/ensemble/_forest.py` | `ForestClassifier` | Base class for forest of trees-based classifiers. |
| `sklearn/ensemble/_forest.py` | `ForestRegressor` | Base class for forest of trees-based regressors. |
| `sklearn/ensemble/_forest.py` | `RandomForestClassifier` | A random forest classifier. |
| `sklearn/ensemble/_forest.py` | `RandomForestRegressor` | A random forest regressor. |
| `sklearn/ensemble/_forest.py` | `RandomTreesEmbedding` | An ensemble of totally random trees. |
| `sklearn/ensemble/_gb.py` | `BaseGradientBoosting` | Abstract base class for Gradient Boosting. |
| `sklearn/ensemble/_gb.py` | `GradientBoostingClassifier` | Gradient Boosting for classification. |
| `sklearn/ensemble/_gb.py` | `GradientBoostingRegressor` | Gradient Boosting for regression. |
| `sklearn/ensemble/_gb.py` | `VerboseReporter` | Reports verbose output to stdout. |
| `sklearn/ensemble/_hist_gradient_boosting/binning.py` | `_BinMapper` | Transformer that maps a dataset into integer-valued bins. |
| `sklearn/ensemble/_hist_gradient_boosting/gradient_boosting.py` | `BaseHistGradientBoosting` | Base class for histogram-based gradient boosting estimators. |
| `sklearn/ensemble/_hist_gradient_boosting/gradient_boosting.py` | `HistGradientBoostingClassifier` | Histogram-based Gradient Boosting Classification Tree. |
| `sklearn/ensemble/_hist_gradient_boosting/gradient_boosting.py` | `HistGradientBoostingRegressor` | Histogram-based Gradient Boosting Regression Tree. |
| `sklearn/ensemble/_hist_gradient_boosting/grower.py` | `TreeGrower` | Tree grower class used to build a tree. |
| `sklearn/ensemble/_hist_gradient_boosting/grower.py` | `TreeNode` | Tree Node class used in TreeGrower. |
| `sklearn/ensemble/_hist_gradient_boosting/histogram.pyx` | `HistogramBuilder` | A Histogram builder... used to build histograms. |
| `sklearn/ensemble/_hist_gradient_boosting/predictor.py` | `TreePredictor` | Tree class used for predictions. |
| `sklearn/ensemble/_hist_gradient_boosting/splitting.pyx` | `SplitInfo` | Pure data class to store information about a potential split. |
| `sklearn/ensemble/_hist_gradient_boosting/splitting.pyx` | `Splitter` | Splitter used to find the best possible split at each node. |
| `sklearn/ensemble/_iforest.py` | `IsolationForest` | Isolation Forest Algorithm. |
| `sklearn/ensemble/_stacking.py` | `_BaseStacking` | Base class for stacking method. |
| `sklearn/ensemble/_stacking.py` | `StackingClassifier` | Stack of estimators with a final classifier. |
| `sklearn/ensemble/_stacking.py` | `StackingRegressor` | Stack of estimators with a final regressor. |
| `sklearn/ensemble/_voting.py` | `_BaseVoting` | Base class for voting. |
| `sklearn/ensemble/_voting.py` | `VotingClassifier` | Soft Voting/Majority Rule classifier for unfitted estimators. |
| `sklearn/ensemble/_voting.py` | `VotingRegressor` | Prediction voting regressor for unfitted estimators. |
| `sklearn/ensemble/_weight_boosting.py` | `AdaBoostClassifier` | An AdaBoost classifier. |
| `sklearn/ensemble/_weight_boosting.py` | `AdaBoostRegressor` | An AdaBoost regressor. |
| `sklearn/ensemble/_weight_boosting.py` | `BaseWeightBoosting` | Base class for AdaBoost estimators. |
| `sklearn/exceptions.py` | `ConvergenceWarning` | Custom warning to capture convergence problems |
| `sklearn/exceptions.py` | `DataConversionWarning` | Warning used to notify implicit data conversions happening in the code. |
| `sklearn/exceptions.py` | `DataDimensionalityWarning` | Custom warning to notify potential issues with data dimensionality. |
| `sklearn/exceptions.py` | `EfficiencyWarning` | Warning used to notify the user of inefficient computation. |
| `sklearn/exceptions.py` | `EstimatorCheckFailedWarning` | Warning raised when an estimator check from the common tests fails. |
| `sklearn/exceptions.py` | `FitFailedWarning` | Warning class used if there is an error while fitting the estimator. |
| `sklearn/exceptions.py` | `InconsistentVersionWarning` | Warning raised when an estimator is unpickled with an inconsistent version. |
| `sklearn/exceptions.py` | `NotFittedError` | Exception class to raise if estimator is used before fitting. |
| `sklearn/exceptions.py` | `PositiveSpectrumWarning` | Warning raised when the eigenvalues of a PSD matrix have issues |
| `sklearn/exceptions.py` | `SkipTestWarning` | Warning class used to notify the user of a test that was skipped. |
| `sklearn/exceptions.py` | `UndefinedMetricWarning` | Warning used when the metric is invalid |
| `sklearn/exceptions.py` | `UnsetMetadataPassedError` | Exception class to raise if a metadata is passed which is not explicitly requested (metadata=True) or not requested (metadata=False). |
| `sklearn/externals/_arff.py` | `_DataListMixin` | Mixin to return a list from decode_rows instead of a generator |
| `sklearn/externals/_arff.py` | `ArffDecoder` | An ARFF decoder. |
| `sklearn/externals/_arff.py` | `ArffEncoder` | An ARFF encoder. |
| `sklearn/externals/_arff.py` | `ArffException` | Base exception for ARFF parsing and serialization errors. |
| `sklearn/externals/_arff.py` | `BadAttributeFormat` | Error raised when some attribute declaration is in an invalid format. |
| `sklearn/externals/_arff.py` | `BadAttributeName` | Error raised when an attribute name is provided twice the attribute declaration. |
| `sklearn/externals/_arff.py` | `BadAttributeType` | Error raised when some invalid type is provided into the attribute declaration. |
| `sklearn/externals/_arff.py` | `BadDataFormat` | Error raised when some data instance is in an invalid format. |
| `sklearn/externals/_arff.py` | `BadLayout` | Error raised when the layout of the ARFF file has something wrong. |
| `sklearn/externals/_arff.py` | `BadNominalFormatting` | Error raised when a nominal value with space is not properly quoted. |
| `sklearn/externals/_arff.py` | `BadNominalValue` | Error raised when a value in used in some data instance but is not declared into it respective attribute declaration. |
| `sklearn/externals/_arff.py` | `BadNumericalValue` | Error raised when and invalid numerical value is used in some data instance. |
| `sklearn/externals/_arff.py` | `BadObject` | Error raised when the object representing the ARFF file has something wrong. |
| `sklearn/externals/_arff.py` | `BadRelationFormat` | Error raised when the relation declaration is in an invalid format. |
| `sklearn/externals/_arff.py` | `BadStringValue` | Error raise when a string contains space but is not quoted. |
| `sklearn/externals/_arff.py` | `COOData` | ARFF sparse data handler for COO-style sparse matrices. |
| `sklearn/externals/_arff.py` | `Data` | Dense/list-backed ARFF data container built on the generic dense decoder. |
| `sklearn/externals/_arff.py` | `DenseGeneratorData` | Internal helper class to allow for different matrix types without making the code a huge collection of if statements. |
| `sklearn/externals/_arff.py` | `EncodedNominalConversor` | Converts nominal ARFF values to integer-encoded values. |
| `sklearn/externals/_arff.py` | `LODData` | List-backed ARFF sparse data container for list-of-dicts layouts. |
| `sklearn/externals/_arff.py` | `LODGeneratorData` | Generator-based ARFF sparse data handler for list-of-dicts layouts. |
| `sklearn/externals/_arff.py` | `NominalConversor` | Validates and decodes nominal ARFF values back to string labels. |
| `sklearn/externals/_numpydoc/docscrape.py` | `ClassDoc` | Representation of a class docstring parsed in numpydoc format. |
| `sklearn/externals/_numpydoc/docscrape.py` | `FunctionDoc` | Representation of a function docstring parsed in numpydoc format. |
| `sklearn/externals/_numpydoc/docscrape.py` | `NumpyDocString` | Parses a numpydoc string to an abstract representation |
| `sklearn/externals/_numpydoc/docscrape.py` | `ObjDoc` | Representation of a generic object docstring parsed in numpydoc format. |
| `sklearn/externals/_numpydoc/docscrape.py` | `ParseError` | Exception raised while parsing NumPy-style docstrings. |
| `sklearn/externals/_numpydoc/docscrape.py` | `Reader` | A line-based string reader. |
| `sklearn/externals/_packaging/_structures.py` | `InfinityType` | Sentinel object representing positive infinity in version comparisons. |
| `sklearn/externals/_packaging/_structures.py` | `NegativeInfinityType` | Sentinel object representing negative infinity in version comparisons. |
| `sklearn/externals/_packaging/version.py` | `_BaseVersion` | Internal base class for version objects in vendored packaging. |
| `sklearn/externals/_packaging/version.py` | `InvalidVersion` | An invalid version was found, users should refer to PEP 440. |
| `sklearn/externals/_packaging/version.py` | `LegacyVersion` | Legacy version object for non-PEP-440 version strings. |
| `sklearn/externals/_packaging/version.py` | `Version` | PEP 440-compliant version object. |
| `sklearn/externals/array_api_compat/common/_aliases.py` | `UniqueAllResult` | Named tuple containing the full result of a unique-all operation. |
| `sklearn/externals/array_api_compat/common/_aliases.py` | `UniqueCountsResult` | Named tuple containing unique values and their counts. |
| `sklearn/externals/array_api_compat/common/_aliases.py` | `UniqueInverseResult` | Named tuple containing unique values and inverse indices. |
| `sklearn/externals/array_api_compat/common/_helpers.py` | `_dask_device` | Sentinel-like helper representing the Dask device in array API compatibility helpers. |
| `sklearn/externals/array_api_compat/common/_linalg.py` | `EighResult` | Named tuple containing eigenvalues and eigenvectors from an eigh decomposition. |
| `sklearn/externals/array_api_compat/common/_linalg.py` | `QRResult` | Named tuple containing the Q and R matrices from a QR decomposition. |
| `sklearn/externals/array_api_compat/common/_linalg.py` | `SlogdetResult` | Named tuple containing the sign and log-absolute-determinant. |
| `sklearn/externals/array_api_compat/common/_linalg.py` | `SVDResult` | Named tuple containing the U, S, and Vh matrices from an SVD. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesAll` | TypedDict describing all supported dtype categories for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesBool` | TypedDict describing supported boolean dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesComplex` | TypedDict describing supported complex dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesIntegral` | TypedDict describing supported integral dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesNumeric` | TypedDict describing supported numeric dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesReal` | TypedDict describing supported real-valued dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesSigned` | TypedDict describing supported signed integer dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `DTypesUnsigned` | TypedDict describing supported unsigned integer dtypes for an array namespace. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `HasShape` | Protocol for array-like objects exposing `shape`. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `JustComplex` | Protocol for values restricted to complex scalars. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `JustFloat` | Protocol for values restricted to floating-point scalars. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `JustInt` | Protocol for values restricted to integer scalars. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `NestedSequence` | Protocol describing nested sequence-like array inputs. |
| `sklearn/externals/array_api_compat/common/_typing.py` | `SupportsArrayNamespace` | Protocol for objects exposing `__array_namespace__`. |
| `sklearn/externals/array_api_compat/cupy/_info.py` | `__array_namespace_info__` | Get the array API inspection namespace for CuPy. |
| `sklearn/externals/array_api_compat/dask/array/_info.py` | `__array_namespace_info__` | Get the array API inspection namespace for Dask. |
| `sklearn/externals/array_api_compat/numpy/_info.py` | `__array_namespace_info__` | Get the array API inspection namespace for NumPy. |
| `sklearn/externals/array_api_compat/torch/_info.py` | `__array_namespace_info__` | Get the array API inspection namespace for PyTorch. |
| `sklearn/externals/array_api_extra/_lib/_at.py` | `_AtOp` | Operations for use in xpx.at. |
| `sklearn/externals/array_api_extra/_lib/_at.py` | `at` | Update operations for read-only arrays. |
| `sklearn/externals/array_api_extra/_lib/_at.py` | `Undef` | Sentinel for undefined values. |
| `sklearn/externals/array_api_extra/_lib/_backends.py` | `Backend` | All array library backends explicitly tested by array-api-extra. |
| `sklearn/externals/array_api_extra/_lib/_utils/_helpers.py` | `_AutoJITWrapper` | Helper of jax_autojit. |
| `sklearn/externals/array_api_extra/testing.py` | `CountingDaskScheduler` | Dask scheduler that counts how many times dask.compute is called. |
| `sklearn/externals/array_api_extra/testing.py` | `Deprecated` | Unique type for deprecated parameters. |
| `sklearn/feature_extraction/_dict_vectorizer.py` | `DictVectorizer` | Transforms lists of feature-value mappings to vectors. |
| `sklearn/feature_extraction/_hash.py` | `FeatureHasher` | Implements feature hashing, aka the hashing trick. |
| `sklearn/feature_extraction/image.py` | `PatchExtractor` | Extracts patches from a collection of images. |
| `sklearn/feature_extraction/text.py` | `_VectorizerMixin` | Provides common code for text vectorizers (tokenization logic). |
| `sklearn/feature_extraction/text.py` | `CountVectorizer` | Convert a collection of text documents to a matrix of token counts. |
| `sklearn/feature_extraction/text.py` | `HashingVectorizer` | Convert a collection of text documents to a matrix of token occurrences. |
| `sklearn/feature_extraction/text.py` | `TfidfTransformer` | Transform a count matrix to a normalized tf or tf-idf representation. |
| `sklearn/feature_extraction/text.py` | `TfidfVectorizer` | Convert a collection of raw documents to a matrix of TF-IDF features. |
| `sklearn/feature_selection/_base.py` | `SelectorMixin` | Transformer mixin that performs feature selection given a support mask |
| `sklearn/feature_selection/_from_model.py` | `SelectFromModel` | Meta-transformer for selecting features based on importance weights. |
| `sklearn/feature_selection/_rfe.py` | `RFE` | Feature ranking with recursive feature elimination. |
| `sklearn/feature_selection/_rfe.py` | `RFECV` | Recursive feature elimination with cross-validation to select features. |
| `sklearn/feature_selection/_sequential.py` | `SequentialFeatureSelector` | Transformer that performs Sequential Feature Selection. |
| `sklearn/feature_selection/_univariate_selection.py` | `_BaseFilter` | Initialize the univariate feature selection. |
| `sklearn/feature_selection/_univariate_selection.py` | `GenericUnivariateSelect` | Univariate feature selector with configurable strategy. |
| `sklearn/feature_selection/_univariate_selection.py` | `SelectFdr` | Filter: Select the p-values for an estimated false discovery rate. |
| `sklearn/feature_selection/_univariate_selection.py` | `SelectFpr` | Filter: Select the pvalues below alpha based on a FPR test. |
| `sklearn/feature_selection/_univariate_selection.py` | `SelectFwe` | Filter: Select the p-values corresponding to Family-wise error rate. |
| `sklearn/feature_selection/_univariate_selection.py` | `SelectKBest` | Select features according to the k highest scores. |
| `sklearn/feature_selection/_univariate_selection.py` | `SelectPercentile` | Select features according to a percentile of the highest scores. |
| `sklearn/feature_selection/_variance_threshold.py` | `VarianceThreshold` | Feature selector that removes all low-variance features. |
| `sklearn/frozen/_frozen.py` | `FrozenEstimator` | Estimator that wraps a fitted estimator to prevent re-fitting. |
| `sklearn/gaussian_process/_gpc.py` | `_BinaryGaussianProcessClassifierLaplace` | Binary Gaussian process classification based on Laplace approximation. |
| `sklearn/gaussian_process/_gpc.py` | `GaussianProcessClassifier` | Gaussian process classification (GPC) based on Laplace approximation. |
| `sklearn/gaussian_process/_gpr.py` | `GaussianProcessRegressor` | Gaussian process regression (GPR). |
| `sklearn/gaussian_process/kernels.py` | `CompoundKernel` | Kernel which is composed of a set of other kernels. |
| `sklearn/gaussian_process/kernels.py` | `ConstantKernel` | Constant kernel. |
| `sklearn/gaussian_process/kernels.py` | `DotProduct` | Dot-Product kernel. |
| `sklearn/gaussian_process/kernels.py` | `Exponentiation` | The Exponentiation kernel takes one base kernel and a scalar parameter :math:p and combines them via |
| `sklearn/gaussian_process/kernels.py` | `ExpSineSquared` | Exp-Sine-Squared kernel (aka periodic kernel). |
| `sklearn/gaussian_process/kernels.py` | `GenericKernelMixin` | Mixin for kernels which operate on generic objects such as variable- length sequences, trees, and graphs. |
| `sklearn/gaussian_process/kernels.py` | `Hyperparameter` | A kernel hyperparameter's specification in form of a namedtuple. |
| `sklearn/gaussian_process/kernels.py` | `Kernel` | Base class for all kernels. |
| `sklearn/gaussian_process/kernels.py` | `KernelOperator` | Base class for all kernel operators. |
| `sklearn/gaussian_process/kernels.py` | `Matern` | Matern kernel. |
| `sklearn/gaussian_process/kernels.py` | `NormalizedKernelMixin` | Mixin for kernels which are normalized: k(X, X)=1. |
| `sklearn/gaussian_process/kernels.py` | `PairwiseKernel` | Wrapper for kernels in sklearn.metrics.pairwise. |
| `sklearn/gaussian_process/kernels.py` | `Product` | The Product kernel takes two kernels :math:k_1 and :math:k_2 and combines them via |
| `sklearn/gaussian_process/kernels.py` | `RationalQuadratic` | Rational Quadratic kernel. |
| `sklearn/gaussian_process/kernels.py` | `RBF` | Radial basis function kernel (aka squared-exponential kernel). |
| `sklearn/gaussian_process/kernels.py` | `StationaryKernelMixin` | Mixin for kernels which are stationary: k(X, Y)= f(X-Y). |
| `sklearn/gaussian_process/kernels.py` | `Sum` | The Sum kernel takes two kernels :math:k_1 and :math:k_2 and combines them via |
| `sklearn/gaussian_process/kernels.py` | `WhiteKernel` | White kernel. |
| `sklearn/impute/_base.py` | `_BaseImputer` | Base class for all imputers. |
| `sklearn/impute/_base.py` | `MissingIndicator` | Binary indicators for missing values. |
| `sklearn/impute/_base.py` | `SimpleImputer` | Univariate imputer for completing missing values with simple strategies. |
| `sklearn/impute/_iterative.py` | `IterativeImputer` | Multivariate imputer that estimates each feature from all the others. |
| `sklearn/impute/_knn.py` | `KNNImputer` | Imputation for completing missing values using k-Nearest Neighbors. |
| `sklearn/inspection/_plot/decision_boundary.py` | `DecisionBoundaryDisplay` | Decisions boundary visualization. |
| `sklearn/inspection/_plot/partial_dependence.py` | `PartialDependenceDisplay` | Partial Dependence Plot (PDP) and Individual Conditional Expectation (ICE). |
| `sklearn/isotonic.py` | `IsotonicRegression` | Isotonic regression model. |
| `sklearn/kernel_approximation.py` | `AdditiveChi2Sampler` | Approximate feature map for additive chi2 kernel. |
| `sklearn/kernel_approximation.py` | `Nystroem` | Approximate a kernel map using a subset of the training data. |
| `sklearn/kernel_approximation.py` | `PolynomialCountSketch` | Polynomial kernel approximation via Tensor Sketch. |
| `sklearn/kernel_approximation.py` | `RBFSampler` | Approximate a RBF kernel feature map using random Fourier features. |
| `sklearn/kernel_approximation.py` | `SkewedChi2Sampler` | Approximate feature map for "skewed chi-squared" kernel. |
| `sklearn/kernel_ridge.py` | `KernelRidge` | Kernel ridge regression. |
| `sklearn/linear_model/_base.py` | `LinearClassifierMixin` | Mixin for linear classifiers. |
| `sklearn/linear_model/_base.py` | `LinearModel` | Base class for Linear Models |
| `sklearn/linear_model/_base.py` | `LinearRegression` | Ordinary least squares Linear Regression. |
| `sklearn/linear_model/_base.py` | `SparseCoefMixin` | Mixin for converting coef_ to and from CSR format. |
| `sklearn/linear_model/_bayes.py` | `ARDRegression` | Bayesian ARD regression. |
| `sklearn/linear_model/_bayes.py` | `BayesianRidge` | Bayesian ridge regression. |
| `sklearn/linear_model/_coordinate_descent.py` | `ElasticNet` | Linear regression with combined L1 and L2 priors as regularizer. |
| `sklearn/linear_model/_coordinate_descent.py` | `ElasticNetCV` | Elastic Net model with iterative fitting along a regularization path. |
| `sklearn/linear_model/_coordinate_descent.py` | `Lasso` | Linear Model trained with L1 prior as regularizer (aka the Lasso). |
| `sklearn/linear_model/_coordinate_descent.py` | `LassoCV` | Lasso linear model with iterative fitting along a regularization path. |
| `sklearn/linear_model/_coordinate_descent.py` | `LinearModelCV` | Base class for iterative model fitting along a regularization path. |
| `sklearn/linear_model/_coordinate_descent.py` | `MultiTaskElasticNet` | Multi-task ElasticNet model trained with L1/L2 mixed-norm as regularizer. |
| `sklearn/linear_model/_coordinate_descent.py` | `MultiTaskElasticNetCV` | Multi-task L1/L2 ElasticNet with built-in cross-validation. |
| `sklearn/linear_model/_coordinate_descent.py` | `MultiTaskLasso` | Multi-task Lasso model trained with L1/L2 mixed-norm as regularizer. |
| `sklearn/linear_model/_coordinate_descent.py` | `MultiTaskLassoCV` | Multi-task Lasso model trained with L1/L2 mixed-norm as regularizer. |
| `sklearn/linear_model/_glm/_newton_solver.py` | `NewtonCholeskySolver` | Cholesky based Newton solver. |
| `sklearn/linear_model/_glm/_newton_solver.py` | `NewtonSolver` | Newton solver for GLMs. |
| `sklearn/linear_model/_glm/glm.py` | `_GeneralizedLinearRegressor` | Regression via a penalized Generalized Linear Model (GLM). |
| `sklearn/linear_model/_glm/glm.py` | `GammaRegressor` | Generalized Linear Model with a Gamma distribution. |
| `sklearn/linear_model/_glm/glm.py` | `PoissonRegressor` | Generalized Linear Model with a Poisson distribution. |
| `sklearn/linear_model/_glm/glm.py` | `TweedieRegressor` | Generalized Linear Model with a Tweedie distribution. |
| `sklearn/linear_model/_huber.py` | `HuberRegressor` | L2-regularized linear regression model that is robust to outliers. |
| `sklearn/linear_model/_least_angle.py` | `Lars` | Least Angle Regression model a.k.a. LAR. |
| `sklearn/linear_model/_least_angle.py` | `LarsCV` | Cross-validated Least Angle Regression model. |
| `sklearn/linear_model/_least_angle.py` | `LassoLars` | Lasso model fit with Least Angle Regression a.k.a. Lars. |
| `sklearn/linear_model/_least_angle.py` | `LassoLarsCV` | Cross-validated Lasso, using the LARS algorithm. |
| `sklearn/linear_model/_least_angle.py` | `LassoLarsIC` | Lasso model fit with Lars using BIC or AIC for model selection. |
| `sklearn/linear_model/_linear_loss.py` | `LinearModelLoss` | General class for loss functions with raw_prediction = X @ coef + intercept. |
| `sklearn/linear_model/_logistic.py` | `LogisticRegression` | Logistic Regression (aka logit, MaxEnt) classifier. |
| `sklearn/linear_model/_logistic.py` | `LogisticRegressionCV` | Logistic Regression CV (aka logit, MaxEnt) classifier. |
| `sklearn/linear_model/_omp.py` | `OrthogonalMatchingPursuit` | Orthogonal Matching Pursuit model (OMP). |
| `sklearn/linear_model/_omp.py` | `OrthogonalMatchingPursuitCV` | Cross-validated Orthogonal Matching Pursuit model (OMP). |
| `sklearn/linear_model/_passive_aggressive.py` | `PassiveAggressiveClassifier` | Passive Aggressive Classifier. |
| `sklearn/linear_model/_passive_aggressive.py` | `PassiveAggressiveRegressor` | Passive Aggressive Regressor. |
| `sklearn/linear_model/_perceptron.py` | `Perceptron` | Linear perceptron classifier. |
| `sklearn/linear_model/_quantile.py` | `QuantileRegressor` | Linear regression model that predicts conditional quantiles. |
| `sklearn/linear_model/_ransac.py` | `RANSACRegressor` | RANSAC (RANdom SAmple Consensus) algorithm. |
| `sklearn/linear_model/_ridge.py` | `_BaseRidge` | Internal base class for ridge-based linear models. |
| `sklearn/linear_model/_ridge.py` | `_BaseRidgeCV` | Internal base class for cross-validated ridge estimators. |
| `sklearn/linear_model/_ridge.py` | `_IdentityClassifier` | Fake classifier which will directly output the prediction. |
| `sklearn/linear_model/_ridge.py` | `_IdentityRegressor` | Fake regressor which will directly output the prediction. |
| `sklearn/linear_model/_ridge.py` | `_RidgeClassifierMixin` | Mixin with shared classification behavior for ridge classifiers. |
| `sklearn/linear_model/_ridge.py` | `_RidgeGCV` | Ridge regression with built-in Leave-one-out Cross-Validation. |
| `sklearn/linear_model/_ridge.py` | `_X_CenterStackOp` | Behaves as centered and scaled X with an added intercept column. |
| `sklearn/linear_model/_ridge.py` | `_XT_CenterStackOp` | Behaves as transposed centered and scaled X with an intercept column. |
| `sklearn/linear_model/_ridge.py` | `Ridge` | Linear least squares with l2 regularization. |
| `sklearn/linear_model/_ridge.py` | `RidgeClassifier` | Classifier using Ridge regression. |
| `sklearn/linear_model/_ridge.py` | `RidgeClassifierCV` | Ridge classifier with built-in cross-validation. |
| `sklearn/linear_model/_ridge.py` | `RidgeCV` | Ridge regression with built-in cross-validation. |
| `sklearn/linear_model/_stochastic_gradient.py` | `_ValidationScoreCallback` | Callback for early stopping based on validation score |
| `sklearn/linear_model/_stochastic_gradient.py` | `BaseSGD` | Base class for SGD classification and regression. |
| `sklearn/linear_model/_stochastic_gradient.py` | `BaseSGDClassifier` | Internal base class for SGD-based linear classifiers. |
| `sklearn/linear_model/_stochastic_gradient.py` | `BaseSGDRegressor` | Internal base class for SGD-based linear regressors. |
| `sklearn/linear_model/_stochastic_gradient.py` | `SGDClassifier` | Linear classifiers (SVM, logistic regression, etc.) with SGD training. |
| `sklearn/linear_model/_stochastic_gradient.py` | `SGDOneClassSVM` | Solves linear One-Class SVM using Stochastic Gradient Descent. |
| `sklearn/linear_model/_stochastic_gradient.py` | `SGDRegressor` | Linear model fitted by minimizing a regularized empirical loss with SGD. |
| `sklearn/linear_model/_theil_sen.py` | `TheilSenRegressor` | Theil-Sen Estimator: robust multivariate regression model. |
| `sklearn/manifold/_classical_mds.py` | `ClassicalMDS` | Classical multidimensional scaling (MDS). |
| `sklearn/manifold/_isomap.py` | `Isomap` | Isomap Embedding. |
| `sklearn/manifold/_locally_linear.py` | `LocallyLinearEmbedding` | Locally Linear Embedding. |
| `sklearn/manifold/_mds.py` | `MDS` | Multidimensional scaling. |
| `sklearn/manifold/_spectral_embedding.py` | `SpectralEmbedding` | Spectral embedding for non-linear dimensionality reduction. |
| `sklearn/manifold/_t_sne.py` | `TSNE` | T-distributed Stochastic Neighbor Embedding. |
| `sklearn/metrics/_pairwise_distances_reduction/_dispatcher.py` | `ArgKmin` | Compute the argkmin of row vectors of X on the ones of Y. |
| `sklearn/metrics/_pairwise_distances_reduction/_dispatcher.py` | `ArgKminClassMode` | Compute the argkmin of row vectors of X on the ones of Y with labels. |
| `sklearn/metrics/_pairwise_distances_reduction/_dispatcher.py` | `BaseDistancesReductionDispatcher` | Abstract base dispatcher for pairwise distance computation & reduction. |
| `sklearn/metrics/_pairwise_distances_reduction/_dispatcher.py` | `RadiusNeighbors` | Compute radius-based neighbors for two sets of vectors. |
| `sklearn/metrics/_pairwise_distances_reduction/_dispatcher.py` | `RadiusNeighborsClassMode` | Compute radius-based class modes of row vectors of X using the those of Y. |
| `sklearn/metrics/_plot/confusion_matrix.py` | `ConfusionMatrixDisplay` | Confusion Matrix visualization. |
| `sklearn/metrics/_plot/det_curve.py` | `DetCurveDisplay` | Detection Error Tradeoff (DET) curve visualization. |
| `sklearn/metrics/_plot/precision_recall_curve.py` | `PrecisionRecallDisplay` | Precision Recall visualization. |
| `sklearn/metrics/_plot/regression.py` | `PredictionErrorDisplay` | Visualization of the prediction error of a regression model. |
| `sklearn/metrics/_plot/roc_curve.py` | `RocCurveDisplay` | ROC Curve visualization. |
| `sklearn/metrics/_scorer.py` | `_BaseScorer` | Base scorer that is used as scorer(estimator, X, y_true). |
| `sklearn/metrics/_scorer.py` | `_CurveScorer` | Scorer taking a continuous response and output a score for each threshold. |
| `sklearn/metrics/_scorer.py` | `_MultimetricScorer` | Callable for multimetric scoring used to avoid repeated calls to predict_proba, predict, and decision_function. |
| `sklearn/metrics/_scorer.py` | `_PassthroughScorer` | Internal scorer that forwards estimator scores through metadata routing. |
| `sklearn/metrics/_scorer.py` | `_Scorer` | Internal scorer wrapper that calls an estimator and scoring function. |
| `sklearn/mixture/_base.py` | `BaseMixture` | Base class for mixture models. |
| `sklearn/mixture/_bayesian_mixture.py` | `BayesianGaussianMixture` | Variational Bayesian estimation of a Gaussian mixture. |
| `sklearn/mixture/_gaussian_mixture.py` | `GaussianMixture` | Gaussian Mixture. |
| `sklearn/model_selection/_classification_threshold.py` | `BaseThresholdClassifier` | Base class for binary classifiers that set a non-default decision threshold. |
| `sklearn/model_selection/_classification_threshold.py` | `FixedThresholdClassifier` | Binary classifier that manually sets the decision threshold. |
| `sklearn/model_selection/_classification_threshold.py` | `TunedThresholdClassifierCV` | Classifier that post-tunes the decision threshold using cross-validation. |
| `sklearn/model_selection/_plot.py` | `_BaseCurveDisplay` | Internal base class for model-selection curve display objects. |
| `sklearn/model_selection/_plot.py` | `LearningCurveDisplay` | Learning Curve visualization. |
| `sklearn/model_selection/_plot.py` | `ValidationCurveDisplay` | Validation Curve visualization. |
| `sklearn/model_selection/_search.py` | `BaseSearchCV` | Abstract base class for hyper parameter search with cross-validation. |
| `sklearn/model_selection/_search.py` | `GridSearchCV` | Exhaustive search over specified parameter values for an estimator. |
| `sklearn/model_selection/_search.py` | `ParameterGrid` | Grid of parameters with a discrete number of values for each. |
| `sklearn/model_selection/_search.py` | `ParameterSampler` | Generator on parameters sampled from given distributions. |
| `sklearn/model_selection/_search.py` | `RandomizedSearchCV` | Randomized search on hyper parameters. |
| `sklearn/model_selection/_search_successive_halving.py` | `_SubsampleMetaSplitter` | Splitter that subsamples a given fraction of the dataset |
| `sklearn/model_selection/_search_successive_halving.py` | `BaseSuccessiveHalving` | Implements successive halving. |
| `sklearn/model_selection/_search_successive_halving.py` | `HalvingGridSearchCV` | Search over specified parameter values with successive halving. |
| `sklearn/model_selection/_search_successive_halving.py` | `HalvingRandomSearchCV` | Randomized search on hyper parameters. |
| `sklearn/model_selection/_split.py` | `_BaseKFold` | Base class for K-Fold cross-validators and TimeSeriesSplit. |
| `sklearn/model_selection/_split.py` | `_CVIterableWrapper` | Wrapper class for old style cv objects and iterables. |
| `sklearn/model_selection/_split.py` | `_RepeatedSplits` | Repeated splits for an arbitrary randomized CV splitter. |
| `sklearn/model_selection/_split.py` | `_UnsupportedGroupCVMixin` | Mixin for splitters that do not support Groups. |
| `sklearn/model_selection/_split.py` | `BaseCrossValidator` | Base class for all cross-validators. |
| `sklearn/model_selection/_split.py` | `BaseShuffleSplit` | Base class for *ShuffleSplit. |
| `sklearn/model_selection/_split.py` | `GroupKFold` | K-fold iterator variant with non-overlapping groups. |
| `sklearn/model_selection/_split.py` | `GroupsConsumerMixin` | A Mixin to groups by default. |
| `sklearn/model_selection/_split.py` | `GroupShuffleSplit` | Shuffle-Group(s)-Out cross-validation iterator. |
| `sklearn/model_selection/_split.py` | `KFold` | K-Fold cross-validator. |
| `sklearn/model_selection/_split.py` | `LeaveOneGroupOut` | Leave One Group Out cross-validator. |
| `sklearn/model_selection/_split.py` | `LeaveOneOut` | Leave-One-Out cross-validator. |
| `sklearn/model_selection/_split.py` | `LeavePGroupsOut` | Leave P Group(s) Out cross-validator. |
| `sklearn/model_selection/_split.py` | `LeavePOut` | Leave-P-Out cross-validator. |
| `sklearn/model_selection/_split.py` | `PredefinedSplit` | Predefined split cross-validator. |
| `sklearn/model_selection/_split.py` | `RepeatedKFold` | Repeated K-Fold cross validator. |
| `sklearn/model_selection/_split.py` | `RepeatedStratifiedKFold` | Repeated class-wise stratified K-Fold cross validator. |
| `sklearn/model_selection/_split.py` | `ShuffleSplit` | Random permutation cross-validator. |
| `sklearn/model_selection/_split.py` | `StratifiedGroupKFold` | Class-wise stratified K-Fold iterator variant with non-overlapping groups. |
| `sklearn/model_selection/_split.py` | `StratifiedKFold` | Class-wise stratified K-Fold cross-validator. |
| `sklearn/model_selection/_split.py` | `StratifiedShuffleSplit` | Class-wise stratified ShuffleSplit cross-validator. |
| `sklearn/model_selection/_split.py` | `TimeSeriesSplit` | Time Series cross-validator. |
| `sklearn/multiclass.py` | `_ConstantPredictor` | Helper predictor to be used when only one class is present. |
| `sklearn/multiclass.py` | `OneVsOneClassifier` | One-vs-one multiclass strategy. |
| `sklearn/multiclass.py` | `OneVsRestClassifier` | One-vs-the-rest (OvR) multiclass strategy. |
| `sklearn/multiclass.py` | `OutputCodeClassifier` | (Error-Correcting) Output-Code multiclass strategy. |
| `sklearn/multioutput.py` | `_BaseChain` | Internal base class for chained multi-output estimators such as classifier or regressor chains. |
| `sklearn/multioutput.py` | `_MultiOutputEstimator` | Internal base meta-estimator for fitting one estimator per target in multi-output settings. |
| `sklearn/multioutput.py` | `ClassifierChain` | A multi-label model that arranges binary classifiers into a chain. |
| `sklearn/multioutput.py` | `MultiOutputClassifier` | Multi target classification. |
| `sklearn/multioutput.py` | `MultiOutputRegressor` | Multi target regression. |
| `sklearn/multioutput.py` | `RegressorChain` | A multi-label model that arranges regressions into a chain. |
| `sklearn/naive_bayes.py` | `_BaseDiscreteNB` | Abstract base class for naive Bayes on discrete/categorical data |
| `sklearn/naive_bayes.py` | `_BaseNB` | Abstract base class for naive Bayes estimators |
| `sklearn/naive_bayes.py` | `BernoulliNB` | Naive Bayes classifier for multivariate Bernoulli models. |
| `sklearn/naive_bayes.py` | `CategoricalNB` | Naive Bayes classifier for categorical features. |
| `sklearn/naive_bayes.py` | `ComplementNB` | The Complement Naive Bayes classifier described in Rennie et al. (2003). |
| `sklearn/naive_bayes.py` | `GaussianNB` | Gaussian Naive Bayes (GaussianNB). |
| `sklearn/naive_bayes.py` | `MultinomialNB` | Naive Bayes classifier for multinomial models. |
| `sklearn/neighbors/_base.py` | `KNeighborsMixin` | Mixin for k-neighbors searches. |
| `sklearn/neighbors/_base.py` | `NeighborsBase` | Base class for nearest neighbors estimators. |
| `sklearn/neighbors/_base.py` | `RadiusNeighborsMixin` | Mixin for radius-based neighbors searches. |
| `sklearn/neighbors/_classification.py` | `KNeighborsClassifier` | Classifier implementing the k-nearest neighbors vote. |
| `sklearn/neighbors/_classification.py` | `RadiusNeighborsClassifier` | Classifier implementing a vote among neighbors within a given radius. |
| `sklearn/neighbors/_graph.py` | `KNeighborsTransformer` | Transform X into a (weighted) graph of k nearest neighbors. |
| `sklearn/neighbors/_graph.py` | `RadiusNeighborsTransformer` | Transform X into a (weighted) graph of neighbors nearer than a radius. |
| `sklearn/neighbors/_kde.py` | `KernelDensity` | Kernel Density Estimation. |
| `sklearn/neighbors/_lof.py` | `LocalOutlierFactor` | Unsupervised Outlier Detection using the Local Outlier Factor (LOF). |
| `sklearn/neighbors/_nca.py` | `NeighborhoodComponentsAnalysis` | Neighborhood Components Analysis. |
| `sklearn/neighbors/_nearest_centroid.py` | `NearestCentroid` | Nearest centroid classifier. |
| `sklearn/neighbors/_partition_nodes.pyx` | `IndexComparator` | C++ comparator used to partition neighbor-search node indices along a split dimension. |
| `sklearn/neighbors/_quad_tree.pyx` | `_QuadTree` | Array-based representation of a QuadTree. |
| `sklearn/neighbors/_regression.py` | `KNeighborsRegressor` | Regression based on k-nearest neighbors. |
| `sklearn/neighbors/_regression.py` | `RadiusNeighborsRegressor` | Regression based on neighbors within a fixed radius. |
| `sklearn/neighbors/_unsupervised.py` | `NearestNeighbors` | Unsupervised learner for implementing neighbor searches. |
| `sklearn/neural_network/_multilayer_perceptron.py` | `BaseMultilayerPerceptron` | Base class for MLP classification and regression. |
| `sklearn/neural_network/_multilayer_perceptron.py` | `MLPClassifier` | Multi-layer Perceptron classifier. |
| `sklearn/neural_network/_multilayer_perceptron.py` | `MLPRegressor` | Multi-layer Perceptron regressor. |
| `sklearn/neural_network/_rbm.py` | `BernoulliRBM` | Bernoulli Restricted Boltzmann Machine (RBM). |
| `sklearn/neural_network/_stochastic_optimizers.py` | `AdamOptimizer` | Stochastic gradient descent optimizer with Adam |
| `sklearn/neural_network/_stochastic_optimizers.py` | `BaseOptimizer` | Base (Stochastic) gradient descent optimizer |
| `sklearn/neural_network/_stochastic_optimizers.py` | `SGDOptimizer` | Stochastic gradient descent optimizer with momentum |
| `sklearn/pipeline.py` | `FeatureUnion` | Concatenates results of multiple transformer objects. |
| `sklearn/pipeline.py` | `Pipeline` | A sequence of data transformers with an optional final predictor. |
| `sklearn/preprocessing/_data.py` | `Binarizer` | Binarize data (set feature values to 0 or 1) according to a threshold. |
| `sklearn/preprocessing/_data.py` | `KernelCenterer` | Center an arbitrary kernel matrix :math:K. |
| `sklearn/preprocessing/_data.py` | `MaxAbsScaler` | Scale each feature by its maximum absolute value. |
| `sklearn/preprocessing/_data.py` | `MinMaxScaler` | Transform features by scaling each feature to a given range. |
| `sklearn/preprocessing/_data.py` | `Normalizer` | Normalize samples individually to unit norm. |
| `sklearn/preprocessing/_data.py` | `PowerTransformer` | Apply a power transform featurewise to make data more Gaussian-like. |
| `sklearn/preprocessing/_data.py` | `QuantileTransformer` | Transform features using quantiles information. |
| `sklearn/preprocessing/_data.py` | `RobustScaler` | Scale features using statistics that are robust to outliers. |
| `sklearn/preprocessing/_data.py` | `StandardScaler` | Standardize features by removing the mean and scaling to unit variance. |
| `sklearn/preprocessing/_discretization.py` | `KBinsDiscretizer` | Bin continuous data into intervals. |
| `sklearn/preprocessing/_encoders.py` | `_BaseEncoder` | Base class for encoders that includes the code to categorize and transform the input features. |
| `sklearn/preprocessing/_encoders.py` | `OneHotEncoder` | Encode categorical features as a one-hot numeric array. |
| `sklearn/preprocessing/_encoders.py` | `OrdinalEncoder` | Encode categorical features as an integer array. |
| `sklearn/preprocessing/_function_transformer.py` | `FunctionTransformer` | Constructs a transformer from an arbitrary callable. |
| `sklearn/preprocessing/_label.py` | `LabelBinarizer` | Binarize labels in a one-vs-all fashion. |
| `sklearn/preprocessing/_label.py` | `LabelEncoder` | Encode target labels with value between 0 and n_classes-1. |
| `sklearn/preprocessing/_label.py` | `MultiLabelBinarizer` | Transform between iterable of iterables and a multilabel format. |
| `sklearn/preprocessing/_polynomial.py` | `PolynomialFeatures` | Generate polynomial and interaction features. |
| `sklearn/preprocessing/_polynomial.py` | `SplineTransformer` | Generate univariate B-spline bases for features. |
| `sklearn/preprocessing/_target_encoder.py` | `TargetEncoder` | Target Encoder for regression and classification targets. |
| `sklearn/random_projection.py` | `BaseRandomProjection` | Base class for random projections. |
| `sklearn/random_projection.py` | `GaussianRandomProjection` | Reduce dimensionality through Gaussian random projection. |
| `sklearn/random_projection.py` | `SparseRandomProjection` | Reduce dimensionality through sparse random projection. |
| `sklearn/semi_supervised/_label_propagation.py` | `BaseLabelPropagation` | Base class for label propagation module. |
| `sklearn/semi_supervised/_label_propagation.py` | `LabelPropagation` | Label Propagation classifier. |
| `sklearn/semi_supervised/_label_propagation.py` | `LabelSpreading` | LabelSpreading model for semi-supervised learning. |
| `sklearn/semi_supervised/_self_training.py` | `SelfTrainingClassifier` | Self-training classifier. |
| `sklearn/svm/_base.py` | `BaseLibSVM` | Base class for estimators that use libsvm as backing library. |
| `sklearn/svm/_base.py` | `BaseSVC` | ABC for LibSVM-based classifiers. |
| `sklearn/svm/_classes.py` | `LinearSVC` | Linear Support Vector Classification. |
| `sklearn/svm/_classes.py` | `LinearSVR` | Linear Support Vector Regression. |
| `sklearn/svm/_classes.py` | `NuSVC` | Nu-Support Vector Classification. |
| `sklearn/svm/_classes.py` | `NuSVR` | Nu Support Vector Regression. |
| `sklearn/svm/_classes.py` | `OneClassSVM` | Unsupervised Outlier Detection. |
| `sklearn/svm/_classes.py` | `SVC` | C-Support Vector Classification. |
| `sklearn/svm/_classes.py` | `SVR` | Epsilon-Support Vector Regression. |
| `sklearn/tree/_classes.py` | `BaseDecisionTree` | Base class for decision trees. |
| `sklearn/tree/_classes.py` | `DecisionTreeClassifier` | A decision tree classifier. |
| `sklearn/tree/_classes.py` | `DecisionTreeRegressor` | A decision tree regressor. |
| `sklearn/tree/_classes.py` | `ExtraTreeClassifier` | An extremely randomized tree classifier. |
| `sklearn/tree/_classes.py` | `ExtraTreeRegressor` | An extremely randomized tree regressor. |
| `sklearn/tree/_criterion.pyx` | `ClassificationCriterion` | Abstract criterion for classification. |
| `sklearn/tree/_criterion.pyx` | `Criterion` | Interface for impurity criteria. |
| `sklearn/tree/_criterion.pyx` | `Entropy` | Cross Entropy impurity criterion. |
| `sklearn/tree/_criterion.pyx` | `FriedmanMSE` | Mean squared error impurity criterion with improvement score by Friedman. |
| `sklearn/tree/_criterion.pyx` | `Gini` | Gini Index impurity criterion. |
| `sklearn/tree/_criterion.pyx` | `MAE` | Mean absolute error impurity criterion. |
| `sklearn/tree/_criterion.pyx` | `MSE` | Mean squared error impurity criterion. |
| `sklearn/tree/_criterion.pyx` | `Poisson` | Half Poisson deviance as impurity criterion. |
| `sklearn/tree/_criterion.pyx` | `RegressionCriterion` | Abstract regression criterion. |
| `sklearn/tree/_export.py` | `_BaseTreeExporter` | Internal base class for exporting decision trees. |
| `sklearn/tree/_export.py` | `_DOTTreeExporter` | Internal decision-tree exporter that emits Graphviz DOT. |
| `sklearn/tree/_export.py` | `_MPLTreeExporter` | Internal decision-tree exporter that renders trees with Matplotlib. |
| `sklearn/tree/_export.py` | `Sentinel` | Internal sentinel object used to represent special export states or defaults. |
| `sklearn/tree/_partitioner.pyx` | `DensePartitioner` | Partitioner specialized for dense data. |
| `sklearn/tree/_partitioner.pyx` | `SparsePartitioner` | Partitioner specialized for sparse CSC data. |
| `sklearn/tree/_reingold_tilford.py` | `DrawTree` | Internal node wrapper used when computing tidy tree layouts. |
| `sklearn/tree/_reingold_tilford.py` | `Tree` | Internal tree structure used by the Reingold–Tilford layout algorithm. |
| `sklearn/tree/_splitter.pyx` | `BestSparseSplitter` | Splitter for finding the best split, using the sparse data. |
| `sklearn/tree/_splitter.pyx` | `BestSplitter` | Splitter for finding the best split on dense data. |
| `sklearn/tree/_splitter.pyx` | `RandomSparseSplitter` | Splitter for finding the best random split, using the sparse data. |
| `sklearn/tree/_splitter.pyx` | `RandomSplitter` | Splitter for finding the best random split on dense data. |
| `sklearn/tree/_splitter.pyx` | `Splitter` | Abstract splitter class. |
| `sklearn/tree/_tree.pyx` | `_AlphaPruner` | Use alpha to control when to stop pruning. |
| `sklearn/tree/_tree.pyx` | `_CCPPruneController` | Base class used by build_pruned_tree_ccp and ccp_pruning_path to control pruning. |
| `sklearn/tree/_tree.pyx` | `_PathFinder` | Record metrics used to return the cost complexity path. |
| `sklearn/tree/_tree.pyx` | `BestFirstTreeBuilder` | Build a decision tree in best-first fashion. |
| `sklearn/tree/_tree.pyx` | `DepthFirstTreeBuilder` | Build a decision tree in depth-first fashion. |
| `sklearn/tree/_tree.pyx` | `Tree` | Array-based representation of a binary decision tree. |
| `sklearn/tree/_tree.pyx` | `TreeBuilder` | Interface for different tree building strategies. |
| `sklearn/tree/_utils.pyx` | `PytestWeightedFenwickTree` | Used for testing only |
| `sklearn/tree/_utils.pyx` | `WeightedFenwickTree` | Fenwick tree (Binary Indexed Tree) specialized for maintaining: - prefix sums of weights - prefix sums of weight * target (y) |
| `sklearn/utils/_available_if.py` | `_AvailableIfDescriptor` | Implements a conditional property using the descriptor protocol. |
| `sklearn/utils/_bunch.py` | `Bunch` | Container object exposing keys as attributes. |
| `sklearn/utils/_encode.py` | `_NaNCounter` | Counter with support for nan values. |
| `sklearn/utils/_encode.py` | `_nandict` | Dictionary with support for nans. |
| `sklearn/utils/_encode.py` | `MissingValues` | Data class for missing data information |
| `sklearn/utils/_fast_dict.pyx` | `IntFloatDict` | Low-level dictionary mapping integer keys to float values for fast sparse operations. |
| `sklearn/utils/_metadata_requests.py` | `_MetadataRequester` | Mixin class for adding metadata request functionality. |
| `sklearn/utils/_metadata_requests.py` | `_RoutingNotSupportedMixin` | A mixin to be used to remove the default get_metadata_routing. |
| `sklearn/utils/_metadata_requests.py` | `MetadataRequest` | Contains the metadata request info of a consumer. |
| `sklearn/utils/_metadata_requests.py` | `MetadataRouter` | Coordinates metadata routing for a router object. |
| `sklearn/utils/_metadata_requests.py` | `MethodMapping` | Stores the mapping between caller and callee methods for a router. |
| `sklearn/utils/_metadata_requests.py` | `MethodMetadataRequest` | Container for metadata requests associated with a single method. |
| `sklearn/utils/_metadata_requests.py` | `RequestMethod` | Descriptor for defining set_{method}_request methods in estimators. |
| `sklearn/utils/_mocking.py` | `_MockEstimatorOnOffPrediction` | Estimator for which we can turn on/off the prediction methods. |
| `sklearn/utils/_mocking.py` | `ArraySlicingWrapper` | Helper wrapper that mimics array slicing behavior in tests and examples. |
| `sklearn/utils/_mocking.py` | `CheckingClassifier` | Dummy classifier to test pipelining and meta-estimators. |
| `sklearn/utils/_mocking.py` | `MockDataFrame` | Minimal DataFrame-like wrapper used to emulate pandas behavior in tests. |
| `sklearn/utils/_mocking.py` | `NoSampleWeightWrapper` | Wrap estimator which will not expose sample_weight. |
| `sklearn/utils/_param_validation.py` | `_ArrayLikes` | Constraint representing array-likes |
| `sklearn/utils/_param_validation.py` | `_Booleans` | Constraint representing boolean likes. |
| `sklearn/utils/_param_validation.py` | `_Callables` | Constraint representing callables. |
| `sklearn/utils/_param_validation.py` | `_Constraint` | Base class for the constraint objects. |
| `sklearn/utils/_param_validation.py` | `_CVObjects` | Constraint representing cv objects. |
| `sklearn/utils/_param_validation.py` | `_InstancesOf` | Constraint representing instances of a given type. |
| `sklearn/utils/_param_validation.py` | `_IterablesNotString` | Constraint representing iterables that are not strings. |
| `sklearn/utils/_param_validation.py` | `_NanConstraint` | Constraint representing the indicator np.nan. |
| `sklearn/utils/_param_validation.py` | `_NoneConstraint` | Constraint representing the None singleton. |
| `sklearn/utils/_param_validation.py` | `_PandasNAConstraint` | Constraint representing the indicator pd.NA. |
| `sklearn/utils/_param_validation.py` | `_RandomStates` | Constraint representing random states. |
| `sklearn/utils/_param_validation.py` | `_SparseMatrices` | Constraint representing sparse matrices. |
| `sklearn/utils/_param_validation.py` | `_VerboseHelper` | Helper constraint for the verbose parameter. |
| `sklearn/utils/_param_validation.py` | `HasMethods` | Constraint representing objects that expose specific methods. |
| `sklearn/utils/_param_validation.py` | `Hidden` | Class encapsulating a constraint not meant to be exposed to the user. |
| `sklearn/utils/_param_validation.py` | `Interval` | Constraint representing a typed interval. |
| `sklearn/utils/_param_validation.py` | `InvalidParameterError` | Custom exception to be raised when the parameter of a class/method/function does not have a valid type or value. |
| `sklearn/utils/_param_validation.py` | `MissingValues` | Helper constraint for the missing_values parameters. |
| `sklearn/utils/_param_validation.py` | `Options` | Constraint representing a finite set of instances of a given type. |
| `sklearn/utils/_param_validation.py` | `RealNotInt` | A type that represents reals that are not instances of int. |
| `sklearn/utils/_param_validation.py` | `StrOptions` | Constraint representing a finite set of strings. |
| `sklearn/utils/_plotting.py` | `_BinaryClassifierCurveDisplayMixin` | Mixin class to be used in Displays requiring a binary classifier. |
| `sklearn/utils/_pprint.py` | `_EstimatorPrettyPrinter` | Pretty Printer class for estimator objects. |
| `sklearn/utils/_pprint.py` | `KeyValTuple` | Dummy class for correctly rendering key-value tuples from dicts. |
| `sklearn/utils/_pprint.py` | `KeyValTupleParam` | Dummy class for correctly rendering key-value tuples from parameters. |
| `sklearn/utils/_repr_html/base.py` | `_HTMLDocumentationLinkMixin` | Mixin class allowing to generate a link to the API documentation. |
| `sklearn/utils/_repr_html/base.py` | `ReprHTMLMixin` | Mixin to handle consistently the HTML representation. |
| `sklearn/utils/_repr_html/estimator.py` | `_IDCounter` | Generate sequential ids with a prefix. |
| `sklearn/utils/_repr_html/estimator.py` | `_VisualBlock` | HTML Representation of Estimator |
| `sklearn/utils/_repr_html/params.py` | `ParamsDict` | Dictionary-like class to store and provide an HTML representation. |
| `sklearn/utils/_set_output.py` | `_SetOutputMixin` | Mixin that dynamically wraps methods to return container based on config. |
| `sklearn/utils/_set_output.py` | `ContainerAdapterProtocol` | Protocol describing adapters that convert estimator outputs to container types. |
| `sklearn/utils/_set_output.py` | `ContainerAdaptersManager` | Registry and dispatcher for available output container adapters. |
| `sklearn/utils/_set_output.py` | `PandasAdapter` | Adapter for formatting estimator outputs as pandas objects. |
| `sklearn/utils/_set_output.py` | `PolarsAdapter` | Adapter for formatting estimator outputs as polars objects. |
| `sklearn/utils/_tags.py` | `ClassifierTags` | Tags for the classifier. |
| `sklearn/utils/_tags.py` | `InputTags` | Tags for the input data. |
| `sklearn/utils/_tags.py` | `RegressorTags` | Tags for the regressor. |
| `sklearn/utils/_tags.py` | `Tags` | Tags for the estimator. |
| `sklearn/utils/_tags.py` | `TargetTags` | Tags for the target data. |
| `sklearn/utils/_tags.py` | `TransformerTags` | Tags for the transformer. |
| `sklearn/utils/_testing.py` | `_IgnoreWarnings` | Improved and simplified Python warnings context manager and decorator. |
| `sklearn/utils/_testing.py` | `_Raises` | Testing helper context manager that asserts an exception is raised. |
| `sklearn/utils/_testing.py` | `MinimalClassifier` | Minimal classifier implementation without inheriting from BaseEstimator. |
| `sklearn/utils/_testing.py` | `MinimalRegressor` | Minimal regressor implementation without inheriting from BaseEstimator. |
| `sklearn/utils/_testing.py` | `MinimalTransformer` | Minimal transformer implementation without inheriting from BaseEstimator. |
| `sklearn/utils/_testing.py` | `TempMemmap` | Temporary memory-mapped array helper used in test utilities. |
| `sklearn/utils/_vector_sentinel.pyx` | `StdVectorSentinel` | Wraps a reference to a vector which will be deallocated with this object. |
| `sklearn/utils/_vector_sentinel.pyx` | `StdVectorSentinelFloat64` | Sentinel wrapper managing a C++ vector's lifetime for float64 arrays. |
| `sklearn/utils/_vector_sentinel.pyx` | `StdVectorSentinelInt32` | Sentinel wrapper managing a C++ vector's lifetime for int32 arrays. |
| `sklearn/utils/_vector_sentinel.pyx` | `StdVectorSentinelInt64` | Sentinel wrapper managing a C++ vector's lifetime for int64 arrays. |
| `sklearn/utils/_vector_sentinel.pyx` | `StdVectorSentinelIntP` | Sentinel wrapper managing a C++ vector's lifetime for platform-sized integer arrays. |
| `sklearn/utils/deprecation.py` | `deprecated` | Decorator to mark a function or class as deprecated. |
| `sklearn/utils/estimator_checks.py` | `_NotAnArray` | An object that is convertible to an array. |
| `sklearn/utils/metaestimators.py` | `_BaseComposition` | Base class for estimators that are composed of named sub-estimators. |
| `sklearn/utils/optimize.py` | `_LineSearchError` | Internal optimization error raised when line search fails. |
| `sklearn/utils/parallel.py` | `_FuncWrapper` | Load the global configuration before calling the function. |
| `sklearn/utils/parallel.py` | `Parallel` | Tweak of joblib.Parallel that propagates the scikit-learn configuration. |
