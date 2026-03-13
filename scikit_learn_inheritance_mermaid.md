# scikit-learn 클래스 상속관계 (Mermaid)

이 문서는 `sklearn/` 하위 소스를 정적 분석해서 **클래스의 즉시 상속관계**를 Mermaid `graph TD` 형식으로 정리한 것입니다.

분석 기준:
- 기준 소스: 현재 환경의 `scikit-learn 1.8.0`
- 포함: `sklearn/` 하위 `.py`, `.pyx` 파일의 top-level 클래스
- 제외: `tests/`
- 화살표 방향: `부모 클래스 --> 자식 클래스`
- `object`의 암시적 상속은 생략
- 외부 기반 클래스(예: `abc.ABC`, `typing.NamedTuple`)는 `(external)`로 표시
- 이전 클래스 인벤토리에서 잡혔던 `neighbors/_partition_nodes.pyx`의 `IndexComparator`는 C++ helper 선언이라 본 Mermaid 상속도에서는 제외

요약:
- 총 클래스 수: **581**
- 내부(`sklearn.*`) 상속 edge 수: **688**
- 외부 기반 클래스에서 시작하는 edge 수: **68**
- 상속관계가 있는 top-level 패키지 수: **39 / 40**
- 어떤 상속선에도 연결되지 않은 클래스 수: **75**

## 패키지별 요약

| 패키지 | 클래스 수 | 내부 edge | 외부 edge |
|---|---:|---:|---:|
| `_loss` | 19 | 16 | 1 |
| `base` | 13 | 4 | 0 |
| `calibration` | 5 | 8 | 0 |
| `cluster` | 23 | 33 | 2 |
| `compose` | 3 | 4 | 0 |
| `covariance` | 9 | 10 | 0 |
| `cross_decomposition` | 5 | 11 | 0 |
| `datasets` | 1 | 0 | 1 |
| `decomposition` | 18 | 38 | 1 |
| `discriminant_analysis` | 3 | 7 | 0 |
| `dummy` | 2 | 6 | 0 |
| `ensemble` | 37 | 54 | 1 |
| `exceptions` | 12 | 0 | 13 |
| `externals` | 67 | 27 | 28 |
| `feature_extraction` | 8 | 15 | 0 |
| `feature_selection` | 13 | 21 | 0 |
| `frozen` | 1 | 1 | 0 |
| `gaussian_process` | 21 | 29 | 1 |
| `impute` | 5 | 7 | 0 |
| `inspection` | 2 | 0 | 0 |
| `isotonic` | 1 | 3 | 0 |
| `kernel_approximation` | 5 | 14 | 0 |
| `kernel_ridge` | 1 | 3 | 0 |
| `linear_model` | 57 | 92 | 4 |
| `manifold` | 6 | 13 | 0 |
| `metrics` | 15 | 11 | 0 |
| `mixture` | 3 | 4 | 0 |
| `model_selection` | 37 | 46 | 0 |
| `multiclass` | 4 | 11 | 0 |
| `multioutput` | 6 | 13 | 0 |
| `naive_bayes` | 7 | 8 | 0 |
| `neighbors` | 15 | 35 | 0 |
| `neural_network` | 7 | 10 | 1 |
| `pipeline` | 2 | 3 | 0 |
| `preprocessing` | 20 | 48 | 0 |
| `random_projection` | 3 | 5 | 0 |
| `semi_supervised` | 4 | 7 | 0 |
| `svm` | 9 | 16 | 0 |
| `tree` | 36 | 27 | 0 |
| `utils` | 76 | 28 | 15 |

## `_loss`

- 클래스 수: 19
- 내부 edge: 16
- 외부 edge: 1

```mermaid
graph TD
    n_sklearn__loss_link_BaseLink["_loss.link.BaseLink"]
    n_sklearn__loss_link_HalfLogitLink["_loss.link.HalfLogitLink"]
    n_sklearn__loss_link_IdentityLink["_loss.link.IdentityLink"]
    n_sklearn__loss_link_LogLink["_loss.link.LogLink"]
    n_sklearn__loss_link_LogitLink["_loss.link.LogitLink"]
    n_sklearn__loss_link_MultinomialLogit["_loss.link.MultinomialLogit"]
    n_sklearn__loss_loss_AbsoluteError["_loss.loss.AbsoluteError"]
    n_sklearn__loss_loss_BaseLoss["_loss.loss.BaseLoss"]
    n_sklearn__loss_loss_ExponentialLoss["_loss.loss.ExponentialLoss"]
    n_sklearn__loss_loss_HalfBinomialLoss["_loss.loss.HalfBinomialLoss"]
    n_sklearn__loss_loss_HalfGammaLoss["_loss.loss.HalfGammaLoss"]
    n_sklearn__loss_loss_HalfMultinomialLoss["_loss.loss.HalfMultinomialLoss"]
    n_sklearn__loss_loss_HalfPoissonLoss["_loss.loss.HalfPoissonLoss"]
    n_sklearn__loss_loss_HalfSquaredError["_loss.loss.HalfSquaredError"]
    n_sklearn__loss_loss_HalfTweedieLoss["_loss.loss.HalfTweedieLoss"]
    n_sklearn__loss_loss_HalfTweedieLossIdentity["_loss.loss.HalfTweedieLossIdentity"]
    n_sklearn__loss_loss_HuberLoss["_loss.loss.HuberLoss"]
    n_sklearn__loss_loss_PinballLoss["_loss.loss.PinballLoss"]
    e_abc_ABC["abc.ABC (external)"]
    n_sklearn__loss_link_BaseLink --> n_sklearn__loss_link_HalfLogitLink
    n_sklearn__loss_link_BaseLink --> n_sklearn__loss_link_IdentityLink
    n_sklearn__loss_link_BaseLink --> n_sklearn__loss_link_LogLink
    n_sklearn__loss_link_BaseLink --> n_sklearn__loss_link_LogitLink
    n_sklearn__loss_link_BaseLink --> n_sklearn__loss_link_MultinomialLogit
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_AbsoluteError
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_ExponentialLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfBinomialLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfGammaLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfMultinomialLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfPoissonLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfSquaredError
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfTweedieLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HalfTweedieLossIdentity
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_HuberLoss
    n_sklearn__loss_loss_BaseLoss --> n_sklearn__loss_loss_PinballLoss
    e_abc_ABC --> n_sklearn__loss_link_BaseLink
```

## `base`

- 클래스 수: 13
- 내부 edge: 4
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_utils__metadata_requests__MetadataRequester["utils._metadata_requests._MetadataRequester"]
    n_sklearn_utils__repr_html_base_ReprHTMLMixin["utils._repr_html.base.ReprHTMLMixin"]
    n_sklearn_utils__repr_html_base__HTMLDocumentationLinkMixin["utils._repr_html.base._HTMLDocumentationLinkMixin"]
    n_sklearn_utils__set_output__SetOutputMixin["utils._set_output._SetOutputMixin"]
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_base_BaseEstimator
    n_sklearn_utils__repr_html_base_ReprHTMLMixin --> n_sklearn_base_BaseEstimator
    n_sklearn_utils__repr_html_base__HTMLDocumentationLinkMixin --> n_sklearn_base_BaseEstimator
    n_sklearn_utils__set_output__SetOutputMixin --> n_sklearn_base_TransformerMixin
```

## `calibration`

- 클래스 수: 5
- 내부 edge: 8
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_calibration_CalibratedClassifierCV["calibration.CalibratedClassifierCV"]
    n_sklearn_calibration_CalibrationDisplay["calibration.CalibrationDisplay"]
    n_sklearn_calibration__SigmoidCalibration["calibration._SigmoidCalibration"]
    n_sklearn_calibration__TemperatureScaling["calibration._TemperatureScaling"]
    n_sklearn_utils__plotting__BinaryClassifierCurveDisplayMixin["utils._plotting._BinaryClassifierCurveDisplayMixin"]
    n_sklearn_base_BaseEstimator --> n_sklearn_calibration_CalibratedClassifierCV
    n_sklearn_base_ClassifierMixin --> n_sklearn_calibration_CalibratedClassifierCV
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_calibration_CalibratedClassifierCV
    n_sklearn_utils__plotting__BinaryClassifierCurveDisplayMixin --> n_sklearn_calibration_CalibrationDisplay
    n_sklearn_base_BaseEstimator --> n_sklearn_calibration__SigmoidCalibration
    n_sklearn_base_RegressorMixin --> n_sklearn_calibration__SigmoidCalibration
    n_sklearn_base_BaseEstimator --> n_sklearn_calibration__TemperatureScaling
    n_sklearn_base_RegressorMixin --> n_sklearn_calibration__TemperatureScaling
```

## `cluster`

- 클래스 수: 23
- 내부 edge: 33
- 외부 edge: 2

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_BiclusterMixin["base.BiclusterMixin"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_ClusterMixin["base.ClusterMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_cluster__affinity_propagation_AffinityPropagation["cluster._affinity_propagation.AffinityPropagation"]
    n_sklearn_cluster__agglomerative_AgglomerativeClustering["cluster._agglomerative.AgglomerativeClustering"]
    n_sklearn_cluster__agglomerative_FeatureAgglomeration["cluster._agglomerative.FeatureAgglomeration"]
    n_sklearn_cluster__bicluster_BaseSpectral["cluster._bicluster.BaseSpectral"]
    n_sklearn_cluster__bicluster_SpectralBiclustering["cluster._bicluster.SpectralBiclustering"]
    n_sklearn_cluster__bicluster_SpectralCoclustering["cluster._bicluster.SpectralCoclustering"]
    n_sklearn_cluster__birch_Birch["cluster._birch.Birch"]
    n_sklearn_cluster__bisect_k_means_BisectingKMeans["cluster._bisect_k_means.BisectingKMeans"]
    n_sklearn_cluster__dbscan_DBSCAN["cluster._dbscan.DBSCAN"]
    n_sklearn_cluster__feature_agglomeration_AgglomerationTransform["cluster._feature_agglomeration.AgglomerationTransform"]
    n_sklearn_cluster__hdbscan_hdbscan_HDBSCAN["cluster._hdbscan.hdbscan.HDBSCAN"]
    n_sklearn_cluster__hierarchical_fast_UnionFind["cluster._hierarchical_fast.UnionFind"]
    n_sklearn_cluster__kmeans_KMeans["cluster._kmeans.KMeans"]
    n_sklearn_cluster__kmeans_MiniBatchKMeans["cluster._kmeans.MiniBatchKMeans"]
    n_sklearn_cluster__kmeans__BaseKMeans["cluster._kmeans._BaseKMeans"]
    n_sklearn_cluster__mean_shift_MeanShift["cluster._mean_shift.MeanShift"]
    n_sklearn_cluster__optics_OPTICS["cluster._optics.OPTICS"]
    n_sklearn_cluster__spectral_SpectralClustering["cluster._spectral.SpectralClustering"]
    e_abc_ABC["abc.ABC (external)"]
    e_object["object (external)"]
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__affinity_propagation_AffinityPropagation
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__affinity_propagation_AffinityPropagation
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__agglomerative_AgglomerativeClustering
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__agglomerative_AgglomerativeClustering
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_cluster__agglomerative_FeatureAgglomeration
    n_sklearn_cluster__agglomerative_AgglomerativeClustering --> n_sklearn_cluster__agglomerative_FeatureAgglomeration
    n_sklearn_cluster__feature_agglomeration_AgglomerationTransform --> n_sklearn_cluster__agglomerative_FeatureAgglomeration
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__bicluster_BaseSpectral
    n_sklearn_base_BiclusterMixin --> n_sklearn_cluster__bicluster_BaseSpectral
    n_sklearn_cluster__bicluster_BaseSpectral --> n_sklearn_cluster__bicluster_SpectralBiclustering
    n_sklearn_cluster__bicluster_BaseSpectral --> n_sklearn_cluster__bicluster_SpectralCoclustering
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__birch_Birch
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_cluster__birch_Birch
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__birch_Birch
    n_sklearn_base_TransformerMixin --> n_sklearn_cluster__birch_Birch
    n_sklearn_cluster__kmeans__BaseKMeans --> n_sklearn_cluster__bisect_k_means_BisectingKMeans
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__dbscan_DBSCAN
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__dbscan_DBSCAN
    n_sklearn_base_TransformerMixin --> n_sklearn_cluster__feature_agglomeration_AgglomerationTransform
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__hdbscan_hdbscan_HDBSCAN
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__hdbscan_hdbscan_HDBSCAN
    n_sklearn_cluster__kmeans__BaseKMeans --> n_sklearn_cluster__kmeans_KMeans
    n_sklearn_cluster__kmeans__BaseKMeans --> n_sklearn_cluster__kmeans_MiniBatchKMeans
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__kmeans__BaseKMeans
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_cluster__kmeans__BaseKMeans
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__kmeans__BaseKMeans
    n_sklearn_base_TransformerMixin --> n_sklearn_cluster__kmeans__BaseKMeans
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__mean_shift_MeanShift
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__mean_shift_MeanShift
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__optics_OPTICS
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__optics_OPTICS
    n_sklearn_base_BaseEstimator --> n_sklearn_cluster__spectral_SpectralClustering
    n_sklearn_base_ClusterMixin --> n_sklearn_cluster__spectral_SpectralClustering
    e_object --> n_sklearn_cluster__hierarchical_fast_UnionFind
    e_abc_ABC --> n_sklearn_cluster__kmeans__BaseKMeans
```

## `compose`

- 클래스 수: 3
- 내부 edge: 4
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_compose__column_transformer_ColumnTransformer["compose._column_transformer.ColumnTransformer"]
    n_sklearn_compose__target_TransformedTargetRegressor["compose._target.TransformedTargetRegressor"]
    n_sklearn_utils_metaestimators__BaseComposition["utils.metaestimators._BaseComposition"]
    n_sklearn_base_TransformerMixin --> n_sklearn_compose__column_transformer_ColumnTransformer
    n_sklearn_utils_metaestimators__BaseComposition --> n_sklearn_compose__column_transformer_ColumnTransformer
    n_sklearn_base_BaseEstimator --> n_sklearn_compose__target_TransformedTargetRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_compose__target_TransformedTargetRegressor
```

## `covariance`

- 클래스 수: 9
- 내부 edge: 10
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_OutlierMixin["base.OutlierMixin"]
    n_sklearn_covariance__elliptic_envelope_EllipticEnvelope["covariance._elliptic_envelope.EllipticEnvelope"]
    n_sklearn_covariance__empirical_covariance_EmpiricalCovariance["covariance._empirical_covariance.EmpiricalCovariance"]
    n_sklearn_covariance__graph_lasso_BaseGraphicalLasso["covariance._graph_lasso.BaseGraphicalLasso"]
    n_sklearn_covariance__graph_lasso_GraphicalLasso["covariance._graph_lasso.GraphicalLasso"]
    n_sklearn_covariance__graph_lasso_GraphicalLassoCV["covariance._graph_lasso.GraphicalLassoCV"]
    n_sklearn_covariance__robust_covariance_MinCovDet["covariance._robust_covariance.MinCovDet"]
    n_sklearn_covariance__shrunk_covariance_LedoitWolf["covariance._shrunk_covariance.LedoitWolf"]
    n_sklearn_covariance__shrunk_covariance_OAS["covariance._shrunk_covariance.OAS"]
    n_sklearn_covariance__shrunk_covariance_ShrunkCovariance["covariance._shrunk_covariance.ShrunkCovariance"]
    n_sklearn_base_OutlierMixin --> n_sklearn_covariance__elliptic_envelope_EllipticEnvelope
    n_sklearn_covariance__robust_covariance_MinCovDet --> n_sklearn_covariance__elliptic_envelope_EllipticEnvelope
    n_sklearn_base_BaseEstimator --> n_sklearn_covariance__empirical_covariance_EmpiricalCovariance
    n_sklearn_covariance__empirical_covariance_EmpiricalCovariance --> n_sklearn_covariance__graph_lasso_BaseGraphicalLasso
    n_sklearn_covariance__graph_lasso_BaseGraphicalLasso --> n_sklearn_covariance__graph_lasso_GraphicalLasso
    n_sklearn_covariance__graph_lasso_BaseGraphicalLasso --> n_sklearn_covariance__graph_lasso_GraphicalLassoCV
    n_sklearn_covariance__empirical_covariance_EmpiricalCovariance --> n_sklearn_covariance__robust_covariance_MinCovDet
    n_sklearn_covariance__empirical_covariance_EmpiricalCovariance --> n_sklearn_covariance__shrunk_covariance_LedoitWolf
    n_sklearn_covariance__empirical_covariance_EmpiricalCovariance --> n_sklearn_covariance__shrunk_covariance_OAS
    n_sklearn_covariance__empirical_covariance_EmpiricalCovariance --> n_sklearn_covariance__shrunk_covariance_ShrunkCovariance
```

## `cross_decomposition`

- 클래스 수: 5
- 내부 edge: 11
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_cross_decomposition__pls_CCA["cross_decomposition._pls.CCA"]
    n_sklearn_cross_decomposition__pls_PLSCanonical["cross_decomposition._pls.PLSCanonical"]
    n_sklearn_cross_decomposition__pls_PLSRegression["cross_decomposition._pls.PLSRegression"]
    n_sklearn_cross_decomposition__pls_PLSSVD["cross_decomposition._pls.PLSSVD"]
    n_sklearn_cross_decomposition__pls__PLS["cross_decomposition._pls._PLS"]
    n_sklearn_cross_decomposition__pls__PLS --> n_sklearn_cross_decomposition__pls_CCA
    n_sklearn_cross_decomposition__pls__PLS --> n_sklearn_cross_decomposition__pls_PLSCanonical
    n_sklearn_cross_decomposition__pls__PLS --> n_sklearn_cross_decomposition__pls_PLSRegression
    n_sklearn_base_BaseEstimator --> n_sklearn_cross_decomposition__pls_PLSSVD
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_cross_decomposition__pls_PLSSVD
    n_sklearn_base_TransformerMixin --> n_sklearn_cross_decomposition__pls_PLSSVD
    n_sklearn_base_BaseEstimator --> n_sklearn_cross_decomposition__pls__PLS
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_cross_decomposition__pls__PLS
    n_sklearn_base_MultiOutputMixin --> n_sklearn_cross_decomposition__pls__PLS
    n_sklearn_base_RegressorMixin --> n_sklearn_cross_decomposition__pls__PLS
    n_sklearn_base_TransformerMixin --> n_sklearn_cross_decomposition__pls__PLS
```

## `datasets`

- 클래스 수: 1
- 내부 edge: 0
- 외부 edge: 1

```mermaid
graph TD
    n_sklearn_datasets__openml_OpenMLError["datasets._openml.OpenMLError"]
    e_ValueError["ValueError (external)"]
    e_ValueError --> n_sklearn_datasets__openml_OpenMLError
```

## `decomposition`

- 클래스 수: 18
- 내부 edge: 38
- 외부 edge: 1

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_decomposition__base__BasePCA["decomposition._base._BasePCA"]
    n_sklearn_decomposition__dict_learning_DictionaryLearning["decomposition._dict_learning.DictionaryLearning"]
    n_sklearn_decomposition__dict_learning_MiniBatchDictionaryLearning["decomposition._dict_learning.MiniBatchDictionaryLearning"]
    n_sklearn_decomposition__dict_learning_SparseCoder["decomposition._dict_learning.SparseCoder"]
    n_sklearn_decomposition__dict_learning__BaseSparseCoding["decomposition._dict_learning._BaseSparseCoding"]
    n_sklearn_decomposition__factor_analysis_FactorAnalysis["decomposition._factor_analysis.FactorAnalysis"]
    n_sklearn_decomposition__fastica_FastICA["decomposition._fastica.FastICA"]
    n_sklearn_decomposition__incremental_pca_IncrementalPCA["decomposition._incremental_pca.IncrementalPCA"]
    n_sklearn_decomposition__kernel_pca_KernelPCA["decomposition._kernel_pca.KernelPCA"]
    n_sklearn_decomposition__lda_LatentDirichletAllocation["decomposition._lda.LatentDirichletAllocation"]
    n_sklearn_decomposition__nmf_MiniBatchNMF["decomposition._nmf.MiniBatchNMF"]
    n_sklearn_decomposition__nmf_NMF["decomposition._nmf.NMF"]
    n_sklearn_decomposition__nmf__BaseNMF["decomposition._nmf._BaseNMF"]
    n_sklearn_decomposition__pca_PCA["decomposition._pca.PCA"]
    n_sklearn_decomposition__sparse_pca_MiniBatchSparsePCA["decomposition._sparse_pca.MiniBatchSparsePCA"]
    n_sklearn_decomposition__sparse_pca_SparsePCA["decomposition._sparse_pca.SparsePCA"]
    n_sklearn_decomposition__sparse_pca__BaseSparsePCA["decomposition._sparse_pca._BaseSparsePCA"]
    n_sklearn_decomposition__truncated_svd_TruncatedSVD["decomposition._truncated_svd.TruncatedSVD"]
    e_abc_ABC["abc.ABC (external)"]
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__base__BasePCA
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__base__BasePCA
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__base__BasePCA
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__dict_learning_DictionaryLearning
    n_sklearn_decomposition__dict_learning__BaseSparseCoding --> n_sklearn_decomposition__dict_learning_DictionaryLearning
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__dict_learning_MiniBatchDictionaryLearning
    n_sklearn_decomposition__dict_learning__BaseSparseCoding --> n_sklearn_decomposition__dict_learning_MiniBatchDictionaryLearning
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__dict_learning_SparseCoder
    n_sklearn_decomposition__dict_learning__BaseSparseCoding --> n_sklearn_decomposition__dict_learning_SparseCoder
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__dict_learning__BaseSparseCoding
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__dict_learning__BaseSparseCoding
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__factor_analysis_FactorAnalysis
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__factor_analysis_FactorAnalysis
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__factor_analysis_FactorAnalysis
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__fastica_FastICA
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__fastica_FastICA
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__fastica_FastICA
    n_sklearn_decomposition__base__BasePCA --> n_sklearn_decomposition__incremental_pca_IncrementalPCA
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__kernel_pca_KernelPCA
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__kernel_pca_KernelPCA
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__kernel_pca_KernelPCA
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__lda_LatentDirichletAllocation
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__lda_LatentDirichletAllocation
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__lda_LatentDirichletAllocation
    n_sklearn_decomposition__nmf__BaseNMF --> n_sklearn_decomposition__nmf_MiniBatchNMF
    n_sklearn_decomposition__nmf__BaseNMF --> n_sklearn_decomposition__nmf_NMF
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__nmf__BaseNMF
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__nmf__BaseNMF
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__nmf__BaseNMF
    n_sklearn_decomposition__base__BasePCA --> n_sklearn_decomposition__pca_PCA
    n_sklearn_decomposition__sparse_pca__BaseSparsePCA --> n_sklearn_decomposition__sparse_pca_MiniBatchSparsePCA
    n_sklearn_decomposition__sparse_pca__BaseSparsePCA --> n_sklearn_decomposition__sparse_pca_SparsePCA
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__sparse_pca__BaseSparsePCA
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__sparse_pca__BaseSparsePCA
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__sparse_pca__BaseSparsePCA
    n_sklearn_base_BaseEstimator --> n_sklearn_decomposition__truncated_svd_TruncatedSVD
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_decomposition__truncated_svd_TruncatedSVD
    n_sklearn_base_TransformerMixin --> n_sklearn_decomposition__truncated_svd_TruncatedSVD
    e_abc_ABC --> n_sklearn_decomposition__nmf__BaseNMF
```

## `discriminant_analysis`

- 클래스 수: 3
- 내부 edge: 7
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_discriminant_analysis_DiscriminantAnalysisPredictionMixin["discriminant_analysis.DiscriminantAnalysisPredictionMixin"]
    n_sklearn_discriminant_analysis_LinearDiscriminantAnalysis["discriminant_analysis.LinearDiscriminantAnalysis"]
    n_sklearn_discriminant_analysis_QuadraticDiscriminantAnalysis["discriminant_analysis.QuadraticDiscriminantAnalysis"]
    n_sklearn_linear_model__base_LinearClassifierMixin["linear_model._base.LinearClassifierMixin"]
    n_sklearn_base_BaseEstimator --> n_sklearn_discriminant_analysis_LinearDiscriminantAnalysis
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_discriminant_analysis_LinearDiscriminantAnalysis
    n_sklearn_base_TransformerMixin --> n_sklearn_discriminant_analysis_LinearDiscriminantAnalysis
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_discriminant_analysis_LinearDiscriminantAnalysis
    n_sklearn_base_BaseEstimator --> n_sklearn_discriminant_analysis_QuadraticDiscriminantAnalysis
    n_sklearn_base_ClassifierMixin --> n_sklearn_discriminant_analysis_QuadraticDiscriminantAnalysis
    n_sklearn_discriminant_analysis_DiscriminantAnalysisPredictionMixin --> n_sklearn_discriminant_analysis_QuadraticDiscriminantAnalysis
```

## `dummy`

- 클래스 수: 2
- 내부 edge: 6
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_dummy_DummyClassifier["dummy.DummyClassifier"]
    n_sklearn_dummy_DummyRegressor["dummy.DummyRegressor"]
    n_sklearn_base_BaseEstimator --> n_sklearn_dummy_DummyClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_dummy_DummyClassifier
    n_sklearn_base_MultiOutputMixin --> n_sklearn_dummy_DummyClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_dummy_DummyRegressor
    n_sklearn_base_MultiOutputMixin --> n_sklearn_dummy_DummyRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_dummy_DummyRegressor
```

## `ensemble`

- 클래스 수: 37
- 내부 edge: 54
- 외부 edge: 1

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_OutlierMixin["base.OutlierMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_ensemble__bagging_BaggingClassifier["ensemble._bagging.BaggingClassifier"]
    n_sklearn_ensemble__bagging_BaggingRegressor["ensemble._bagging.BaggingRegressor"]
    n_sklearn_ensemble__bagging_BaseBagging["ensemble._bagging.BaseBagging"]
    n_sklearn_ensemble__base_BaseEnsemble["ensemble._base.BaseEnsemble"]
    n_sklearn_ensemble__base__BaseHeterogeneousEnsemble["ensemble._base._BaseHeterogeneousEnsemble"]
    n_sklearn_ensemble__forest_BaseForest["ensemble._forest.BaseForest"]
    n_sklearn_ensemble__forest_ExtraTreesClassifier["ensemble._forest.ExtraTreesClassifier"]
    n_sklearn_ensemble__forest_ExtraTreesRegressor["ensemble._forest.ExtraTreesRegressor"]
    n_sklearn_ensemble__forest_ForestClassifier["ensemble._forest.ForestClassifier"]
    n_sklearn_ensemble__forest_ForestRegressor["ensemble._forest.ForestRegressor"]
    n_sklearn_ensemble__forest_RandomForestClassifier["ensemble._forest.RandomForestClassifier"]
    n_sklearn_ensemble__forest_RandomForestRegressor["ensemble._forest.RandomForestRegressor"]
    n_sklearn_ensemble__forest_RandomTreesEmbedding["ensemble._forest.RandomTreesEmbedding"]
    n_sklearn_ensemble__gb_BaseGradientBoosting["ensemble._gb.BaseGradientBoosting"]
    n_sklearn_ensemble__gb_GradientBoostingClassifier["ensemble._gb.GradientBoostingClassifier"]
    n_sklearn_ensemble__gb_GradientBoostingRegressor["ensemble._gb.GradientBoostingRegressor"]
    n_sklearn_ensemble__hist_gradient_boosting_binning__BinMapper["ensemble._hist_gradient_boosting.binning._BinMapper"]
    n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_BaseHistGradientBoosting["ensemble._hist_gradient_boosting.gradient_boosting.BaseHistGradientBoosting"]
    n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_HistGradientBoostingClassifier["ensemble._hist_gradient_boosting.gradient_boosting.HistGradientBoostingClassifier"]
    n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_HistGradientBoostingRegressor["ensemble._hist_gradient_boosting.gradient_boosting.HistGradientBoostingRegressor"]
    n_sklearn_ensemble__iforest_IsolationForest["ensemble._iforest.IsolationForest"]
    n_sklearn_ensemble__stacking_StackingClassifier["ensemble._stacking.StackingClassifier"]
    n_sklearn_ensemble__stacking_StackingRegressor["ensemble._stacking.StackingRegressor"]
    n_sklearn_ensemble__stacking__BaseStacking["ensemble._stacking._BaseStacking"]
    n_sklearn_ensemble__voting_VotingClassifier["ensemble._voting.VotingClassifier"]
    n_sklearn_ensemble__voting_VotingRegressor["ensemble._voting.VotingRegressor"]
    n_sklearn_ensemble__voting__BaseVoting["ensemble._voting._BaseVoting"]
    n_sklearn_ensemble__weight_boosting_AdaBoostClassifier["ensemble._weight_boosting.AdaBoostClassifier"]
    n_sklearn_ensemble__weight_boosting_AdaBoostRegressor["ensemble._weight_boosting.AdaBoostRegressor"]
    n_sklearn_ensemble__weight_boosting_BaseWeightBoosting["ensemble._weight_boosting.BaseWeightBoosting"]
    n_sklearn_utils__metadata_requests__RoutingNotSupportedMixin["utils._metadata_requests._RoutingNotSupportedMixin"]
    n_sklearn_utils_metaestimators__BaseComposition["utils.metaestimators._BaseComposition"]
    e_abc_ABC["abc.ABC (external)"]
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__bagging_BaggingClassifier
    n_sklearn_ensemble__bagging_BaseBagging --> n_sklearn_ensemble__bagging_BaggingClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__bagging_BaggingRegressor
    n_sklearn_ensemble__bagging_BaseBagging --> n_sklearn_ensemble__bagging_BaggingRegressor
    n_sklearn_ensemble__base_BaseEnsemble --> n_sklearn_ensemble__bagging_BaseBagging
    n_sklearn_base_BaseEstimator --> n_sklearn_ensemble__base_BaseEnsemble
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_ensemble__base_BaseEnsemble
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_ensemble__base__BaseHeterogeneousEnsemble
    n_sklearn_utils_metaestimators__BaseComposition --> n_sklearn_ensemble__base__BaseHeterogeneousEnsemble
    n_sklearn_base_MultiOutputMixin --> n_sklearn_ensemble__forest_BaseForest
    n_sklearn_ensemble__base_BaseEnsemble --> n_sklearn_ensemble__forest_BaseForest
    n_sklearn_ensemble__forest_ForestClassifier --> n_sklearn_ensemble__forest_ExtraTreesClassifier
    n_sklearn_ensemble__forest_ForestRegressor --> n_sklearn_ensemble__forest_ExtraTreesRegressor
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__forest_ForestClassifier
    n_sklearn_ensemble__forest_BaseForest --> n_sklearn_ensemble__forest_ForestClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__forest_ForestRegressor
    n_sklearn_ensemble__forest_BaseForest --> n_sklearn_ensemble__forest_ForestRegressor
    n_sklearn_ensemble__forest_ForestClassifier --> n_sklearn_ensemble__forest_RandomForestClassifier
    n_sklearn_ensemble__forest_ForestRegressor --> n_sklearn_ensemble__forest_RandomForestRegressor
    n_sklearn_base_TransformerMixin --> n_sklearn_ensemble__forest_RandomTreesEmbedding
    n_sklearn_ensemble__forest_BaseForest --> n_sklearn_ensemble__forest_RandomTreesEmbedding
    n_sklearn_ensemble__base_BaseEnsemble --> n_sklearn_ensemble__gb_BaseGradientBoosting
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__gb_GradientBoostingClassifier
    n_sklearn_ensemble__gb_BaseGradientBoosting --> n_sklearn_ensemble__gb_GradientBoostingClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__gb_GradientBoostingRegressor
    n_sklearn_ensemble__gb_BaseGradientBoosting --> n_sklearn_ensemble__gb_GradientBoostingRegressor
    n_sklearn_base_BaseEstimator --> n_sklearn_ensemble__hist_gradient_boosting_binning__BinMapper
    n_sklearn_base_TransformerMixin --> n_sklearn_ensemble__hist_gradient_boosting_binning__BinMapper
    n_sklearn_base_BaseEstimator --> n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_BaseHistGradientBoosting
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_HistGradientBoostingClassifier
    n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_BaseHistGradientBoosting --> n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_HistGradientBoostingClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_HistGradientBoostingRegressor
    n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_BaseHistGradientBoosting --> n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_HistGradientBoostingRegressor
    n_sklearn_base_OutlierMixin --> n_sklearn_ensemble__iforest_IsolationForest
    n_sklearn_ensemble__bagging_BaseBagging --> n_sklearn_ensemble__iforest_IsolationForest
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__stacking_StackingClassifier
    n_sklearn_ensemble__stacking__BaseStacking --> n_sklearn_ensemble__stacking_StackingClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__stacking_StackingRegressor
    n_sklearn_ensemble__stacking__BaseStacking --> n_sklearn_ensemble__stacking_StackingRegressor
    n_sklearn_base_TransformerMixin --> n_sklearn_ensemble__stacking__BaseStacking
    n_sklearn_ensemble__base__BaseHeterogeneousEnsemble --> n_sklearn_ensemble__stacking__BaseStacking
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__voting_VotingClassifier
    n_sklearn_ensemble__voting__BaseVoting --> n_sklearn_ensemble__voting_VotingClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__voting_VotingRegressor
    n_sklearn_ensemble__voting__BaseVoting --> n_sklearn_ensemble__voting_VotingRegressor
    n_sklearn_base_TransformerMixin --> n_sklearn_ensemble__voting__BaseVoting
    n_sklearn_ensemble__base__BaseHeterogeneousEnsemble --> n_sklearn_ensemble__voting__BaseVoting
    n_sklearn_base_ClassifierMixin --> n_sklearn_ensemble__weight_boosting_AdaBoostClassifier
    n_sklearn_ensemble__weight_boosting_BaseWeightBoosting --> n_sklearn_ensemble__weight_boosting_AdaBoostClassifier
    n_sklearn_utils__metadata_requests__RoutingNotSupportedMixin --> n_sklearn_ensemble__weight_boosting_AdaBoostClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_ensemble__weight_boosting_AdaBoostRegressor
    n_sklearn_ensemble__weight_boosting_BaseWeightBoosting --> n_sklearn_ensemble__weight_boosting_AdaBoostRegressor
    n_sklearn_utils__metadata_requests__RoutingNotSupportedMixin --> n_sklearn_ensemble__weight_boosting_AdaBoostRegressor
    n_sklearn_ensemble__base_BaseEnsemble --> n_sklearn_ensemble__weight_boosting_BaseWeightBoosting
    e_abc_ABC --> n_sklearn_ensemble__hist_gradient_boosting_gradient_boosting_BaseHistGradientBoosting
```

## `exceptions`

- 클래스 수: 12
- 내부 edge: 0
- 외부 edge: 13

```mermaid
graph TD
    n_sklearn_exceptions_ConvergenceWarning["exceptions.ConvergenceWarning"]
    n_sklearn_exceptions_DataConversionWarning["exceptions.DataConversionWarning"]
    n_sklearn_exceptions_DataDimensionalityWarning["exceptions.DataDimensionalityWarning"]
    n_sklearn_exceptions_EfficiencyWarning["exceptions.EfficiencyWarning"]
    n_sklearn_exceptions_EstimatorCheckFailedWarning["exceptions.EstimatorCheckFailedWarning"]
    n_sklearn_exceptions_FitFailedWarning["exceptions.FitFailedWarning"]
    n_sklearn_exceptions_InconsistentVersionWarning["exceptions.InconsistentVersionWarning"]
    n_sklearn_exceptions_NotFittedError["exceptions.NotFittedError"]
    n_sklearn_exceptions_PositiveSpectrumWarning["exceptions.PositiveSpectrumWarning"]
    n_sklearn_exceptions_SkipTestWarning["exceptions.SkipTestWarning"]
    n_sklearn_exceptions_UndefinedMetricWarning["exceptions.UndefinedMetricWarning"]
    n_sklearn_exceptions_UnsetMetadataPassedError["exceptions.UnsetMetadataPassedError"]
    e_AttributeError["AttributeError (external)"]
    e_RuntimeWarning["RuntimeWarning (external)"]
    e_UserWarning["UserWarning (external)"]
    e_ValueError["ValueError (external)"]
    e_UserWarning --> n_sklearn_exceptions_ConvergenceWarning
    e_UserWarning --> n_sklearn_exceptions_DataConversionWarning
    e_UserWarning --> n_sklearn_exceptions_DataDimensionalityWarning
    e_UserWarning --> n_sklearn_exceptions_EfficiencyWarning
    e_UserWarning --> n_sklearn_exceptions_EstimatorCheckFailedWarning
    e_RuntimeWarning --> n_sklearn_exceptions_FitFailedWarning
    e_UserWarning --> n_sklearn_exceptions_InconsistentVersionWarning
    e_AttributeError --> n_sklearn_exceptions_NotFittedError
    e_ValueError --> n_sklearn_exceptions_NotFittedError
    e_UserWarning --> n_sklearn_exceptions_PositiveSpectrumWarning
    e_UserWarning --> n_sklearn_exceptions_SkipTestWarning
    e_UserWarning --> n_sklearn_exceptions_UndefinedMetricWarning
    e_ValueError --> n_sklearn_exceptions_UnsetMetadataPassedError
```

## `externals`

- 클래스 수: 67
- 내부 edge: 27
- 외부 edge: 28

```mermaid
graph TD
    n_sklearn_externals__arff_ArffException["externals._arff.ArffException"]
    n_sklearn_externals__arff_BadAttributeFormat["externals._arff.BadAttributeFormat"]
    n_sklearn_externals__arff_BadAttributeName["externals._arff.BadAttributeName"]
    n_sklearn_externals__arff_BadAttributeType["externals._arff.BadAttributeType"]
    n_sklearn_externals__arff_BadDataFormat["externals._arff.BadDataFormat"]
    n_sklearn_externals__arff_BadLayout["externals._arff.BadLayout"]
    n_sklearn_externals__arff_BadNominalFormatting["externals._arff.BadNominalFormatting"]
    n_sklearn_externals__arff_BadNominalValue["externals._arff.BadNominalValue"]
    n_sklearn_externals__arff_BadNumericalValue["externals._arff.BadNumericalValue"]
    n_sklearn_externals__arff_BadObject["externals._arff.BadObject"]
    n_sklearn_externals__arff_BadRelationFormat["externals._arff.BadRelationFormat"]
    n_sklearn_externals__arff_BadStringValue["externals._arff.BadStringValue"]
    n_sklearn_externals__arff_Data["externals._arff.Data"]
    n_sklearn_externals__arff_DenseGeneratorData["externals._arff.DenseGeneratorData"]
    n_sklearn_externals__arff_LODData["externals._arff.LODData"]
    n_sklearn_externals__arff_LODGeneratorData["externals._arff.LODGeneratorData"]
    n_sklearn_externals__arff__DataListMixin["externals._arff._DataListMixin"]
    n_sklearn_externals__numpydoc_docscrape_ClassDoc["externals._numpydoc.docscrape.ClassDoc"]
    n_sklearn_externals__numpydoc_docscrape_FunctionDoc["externals._numpydoc.docscrape.FunctionDoc"]
    n_sklearn_externals__numpydoc_docscrape_NumpyDocString["externals._numpydoc.docscrape.NumpyDocString"]
    n_sklearn_externals__numpydoc_docscrape_ObjDoc["externals._numpydoc.docscrape.ObjDoc"]
    n_sklearn_externals__numpydoc_docscrape_ParseError["externals._numpydoc.docscrape.ParseError"]
    n_sklearn_externals__packaging_version_InvalidVersion["externals._packaging.version.InvalidVersion"]
    n_sklearn_externals__packaging_version_LegacyVersion["externals._packaging.version.LegacyVersion"]
    n_sklearn_externals__packaging_version_Version["externals._packaging.version.Version"]
    n_sklearn_externals__packaging_version__BaseVersion["externals._packaging.version._BaseVersion"]
    n_sklearn_externals_array_api_compat_common__aliases_UniqueAllResult["externals.array_api_compat.common._aliases.UniqueAllResult"]
    n_sklearn_externals_array_api_compat_common__aliases_UniqueCountsResult["externals.array_api_compat.common._aliases.UniqueCountsResult"]
    n_sklearn_externals_array_api_compat_common__aliases_UniqueInverseResult["externals.array_api_compat.common._aliases.UniqueInverseResult"]
    n_sklearn_externals_array_api_compat_common__linalg_EighResult["externals.array_api_compat.common._linalg.EighResult"]
    n_sklearn_externals_array_api_compat_common__linalg_QRResult["externals.array_api_compat.common._linalg.QRResult"]
    n_sklearn_externals_array_api_compat_common__linalg_SVDResult["externals.array_api_compat.common._linalg.SVDResult"]
    n_sklearn_externals_array_api_compat_common__linalg_SlogdetResult["externals.array_api_compat.common._linalg.SlogdetResult"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesAll["externals.array_api_compat.common._typing.DTypesAll"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesBool["externals.array_api_compat.common._typing.DTypesBool"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesComplex["externals.array_api_compat.common._typing.DTypesComplex"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesIntegral["externals.array_api_compat.common._typing.DTypesIntegral"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesNumeric["externals.array_api_compat.common._typing.DTypesNumeric"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesReal["externals.array_api_compat.common._typing.DTypesReal"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesSigned["externals.array_api_compat.common._typing.DTypesSigned"]
    n_sklearn_externals_array_api_compat_common__typing_DTypesUnsigned["externals.array_api_compat.common._typing.DTypesUnsigned"]
    n_sklearn_externals_array_api_compat_common__typing_HasShape["externals.array_api_compat.common._typing.HasShape"]
    n_sklearn_externals_array_api_compat_common__typing_JustComplex["externals.array_api_compat.common._typing.JustComplex"]
    n_sklearn_externals_array_api_compat_common__typing_JustFloat["externals.array_api_compat.common._typing.JustFloat"]
    n_sklearn_externals_array_api_compat_common__typing_JustInt["externals.array_api_compat.common._typing.JustInt"]
    n_sklearn_externals_array_api_compat_common__typing_NestedSequence["externals.array_api_compat.common._typing.NestedSequence"]
    n_sklearn_externals_array_api_compat_common__typing_SupportsArrayNamespace["externals.array_api_compat.common._typing.SupportsArrayNamespace"]
    n_sklearn_externals_array_api_extra__lib__at_Undef["externals.array_api_extra._lib._at.Undef"]
    n_sklearn_externals_array_api_extra__lib__at__AtOp["externals.array_api_extra._lib._at._AtOp"]
    n_sklearn_externals_array_api_extra__lib__backends_Backend["externals.array_api_extra._lib._backends.Backend"]
    n_sklearn_externals_array_api_extra__lib__utils__helpers__AutoJITWrapper["externals.array_api_extra._lib._utils._helpers._AutoJITWrapper"]
    n_sklearn_externals_array_api_extra_testing_CountingDaskScheduler["externals.array_api_extra.testing.CountingDaskScheduler"]
    n_sklearn_externals_array_api_extra_testing_Deprecated["externals.array_api_extra.testing.Deprecated"]
    e_Exception["Exception (external)"]
    e_ValueError["ValueError (external)"]
    e_builtins_object["builtins.object (external)"]
    e_collections_abc_Mapping["collections.abc.Mapping (external)"]
    e_enum_Enum["enum.Enum (external)"]
    e_typing_Generic["typing.Generic (external)"]
    e_typing_NamedTuple["typing.NamedTuple (external)"]
    e_typing_Protocol["typing.Protocol (external)"]
    e_typing_TypedDict["typing.TypedDict (external)"]
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadAttributeFormat
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadAttributeName
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadAttributeType
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadDataFormat
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadLayout
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadNominalFormatting
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadNominalValue
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadNumericalValue
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadObject
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadRelationFormat
    n_sklearn_externals__arff_ArffException --> n_sklearn_externals__arff_BadStringValue
    n_sklearn_externals__arff_DenseGeneratorData --> n_sklearn_externals__arff_Data
    n_sklearn_externals__arff__DataListMixin --> n_sklearn_externals__arff_Data
    n_sklearn_externals__arff_LODGeneratorData --> n_sklearn_externals__arff_LODData
    n_sklearn_externals__arff__DataListMixin --> n_sklearn_externals__arff_LODData
    n_sklearn_externals__numpydoc_docscrape_NumpyDocString --> n_sklearn_externals__numpydoc_docscrape_ClassDoc
    n_sklearn_externals__numpydoc_docscrape_NumpyDocString --> n_sklearn_externals__numpydoc_docscrape_FunctionDoc
    n_sklearn_externals__numpydoc_docscrape_NumpyDocString --> n_sklearn_externals__numpydoc_docscrape_ObjDoc
    n_sklearn_externals__packaging_version__BaseVersion --> n_sklearn_externals__packaging_version_LegacyVersion
    n_sklearn_externals__packaging_version__BaseVersion --> n_sklearn_externals__packaging_version_Version
    n_sklearn_externals_array_api_compat_common__typing_DTypesBool --> n_sklearn_externals_array_api_compat_common__typing_DTypesAll
    n_sklearn_externals_array_api_compat_common__typing_DTypesNumeric --> n_sklearn_externals_array_api_compat_common__typing_DTypesAll
    n_sklearn_externals_array_api_compat_common__typing_DTypesSigned --> n_sklearn_externals_array_api_compat_common__typing_DTypesIntegral
    n_sklearn_externals_array_api_compat_common__typing_DTypesUnsigned --> n_sklearn_externals_array_api_compat_common__typing_DTypesIntegral
    n_sklearn_externals_array_api_compat_common__typing_DTypesComplex --> n_sklearn_externals_array_api_compat_common__typing_DTypesNumeric
    n_sklearn_externals_array_api_compat_common__typing_DTypesIntegral --> n_sklearn_externals_array_api_compat_common__typing_DTypesNumeric
    n_sklearn_externals_array_api_compat_common__typing_DTypesReal --> n_sklearn_externals_array_api_compat_common__typing_DTypesNumeric
    e_Exception --> n_sklearn_externals__arff_ArffException
    e_collections_abc_Mapping --> n_sklearn_externals__numpydoc_docscrape_NumpyDocString
    e_Exception --> n_sklearn_externals__numpydoc_docscrape_ParseError
    e_ValueError --> n_sklearn_externals__packaging_version_InvalidVersion
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__aliases_UniqueAllResult
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__aliases_UniqueCountsResult
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__aliases_UniqueInverseResult
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__linalg_EighResult
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__linalg_QRResult
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__linalg_SVDResult
    e_typing_NamedTuple --> n_sklearn_externals_array_api_compat_common__linalg_SlogdetResult
    e_typing_TypedDict --> n_sklearn_externals_array_api_compat_common__typing_DTypesBool
    e_typing_TypedDict --> n_sklearn_externals_array_api_compat_common__typing_DTypesComplex
    e_typing_TypedDict --> n_sklearn_externals_array_api_compat_common__typing_DTypesReal
    e_typing_TypedDict --> n_sklearn_externals_array_api_compat_common__typing_DTypesSigned
    e_typing_TypedDict --> n_sklearn_externals_array_api_compat_common__typing_DTypesUnsigned
    e_typing_Protocol --> n_sklearn_externals_array_api_compat_common__typing_HasShape
    e_typing_Protocol --> n_sklearn_externals_array_api_compat_common__typing_JustComplex
    e_typing_Protocol --> n_sklearn_externals_array_api_compat_common__typing_JustFloat
    e_typing_Protocol --> n_sklearn_externals_array_api_compat_common__typing_JustInt
    e_typing_Protocol --> n_sklearn_externals_array_api_compat_common__typing_NestedSequence
    e_typing_Protocol --> n_sklearn_externals_array_api_compat_common__typing_SupportsArrayNamespace
    e_enum_Enum --> n_sklearn_externals_array_api_extra__lib__at_Undef
    e_enum_Enum --> n_sklearn_externals_array_api_extra__lib__at__AtOp
    e_enum_Enum --> n_sklearn_externals_array_api_extra__lib__backends_Backend
    e_typing_Generic --> n_sklearn_externals_array_api_extra__lib__utils__helpers__AutoJITWrapper
    e_builtins_object --> n_sklearn_externals_array_api_extra_testing_CountingDaskScheduler
    e_enum_Enum --> n_sklearn_externals_array_api_extra_testing_Deprecated
```

## `feature_extraction`

- 클래스 수: 8
- 내부 edge: 15
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_OneToOneFeatureMixin["base.OneToOneFeatureMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_feature_extraction__dict_vectorizer_DictVectorizer["feature_extraction._dict_vectorizer.DictVectorizer"]
    n_sklearn_feature_extraction__hash_FeatureHasher["feature_extraction._hash.FeatureHasher"]
    n_sklearn_feature_extraction_image_PatchExtractor["feature_extraction.image.PatchExtractor"]
    n_sklearn_feature_extraction_text_CountVectorizer["feature_extraction.text.CountVectorizer"]
    n_sklearn_feature_extraction_text_HashingVectorizer["feature_extraction.text.HashingVectorizer"]
    n_sklearn_feature_extraction_text_TfidfTransformer["feature_extraction.text.TfidfTransformer"]
    n_sklearn_feature_extraction_text_TfidfVectorizer["feature_extraction.text.TfidfVectorizer"]
    n_sklearn_feature_extraction_text__VectorizerMixin["feature_extraction.text._VectorizerMixin"]
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_extraction__dict_vectorizer_DictVectorizer
    n_sklearn_base_TransformerMixin --> n_sklearn_feature_extraction__dict_vectorizer_DictVectorizer
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_extraction__hash_FeatureHasher
    n_sklearn_base_TransformerMixin --> n_sklearn_feature_extraction__hash_FeatureHasher
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_extraction_image_PatchExtractor
    n_sklearn_base_TransformerMixin --> n_sklearn_feature_extraction_image_PatchExtractor
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_extraction_text_CountVectorizer
    n_sklearn_feature_extraction_text__VectorizerMixin --> n_sklearn_feature_extraction_text_CountVectorizer
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_extraction_text_HashingVectorizer
    n_sklearn_base_TransformerMixin --> n_sklearn_feature_extraction_text_HashingVectorizer
    n_sklearn_feature_extraction_text__VectorizerMixin --> n_sklearn_feature_extraction_text_HashingVectorizer
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_extraction_text_TfidfTransformer
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_feature_extraction_text_TfidfTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_feature_extraction_text_TfidfTransformer
    n_sklearn_feature_extraction_text_CountVectorizer --> n_sklearn_feature_extraction_text_TfidfVectorizer
```

## `feature_selection`

- 클래스 수: 13
- 내부 edge: 21
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_feature_selection__base_SelectorMixin["feature_selection._base.SelectorMixin"]
    n_sklearn_feature_selection__from_model_SelectFromModel["feature_selection._from_model.SelectFromModel"]
    n_sklearn_feature_selection__rfe_RFE["feature_selection._rfe.RFE"]
    n_sklearn_feature_selection__rfe_RFECV["feature_selection._rfe.RFECV"]
    n_sklearn_feature_selection__sequential_SequentialFeatureSelector["feature_selection._sequential.SequentialFeatureSelector"]
    n_sklearn_feature_selection__univariate_selection_GenericUnivariateSelect["feature_selection._univariate_selection.GenericUnivariateSelect"]
    n_sklearn_feature_selection__univariate_selection_SelectFdr["feature_selection._univariate_selection.SelectFdr"]
    n_sklearn_feature_selection__univariate_selection_SelectFpr["feature_selection._univariate_selection.SelectFpr"]
    n_sklearn_feature_selection__univariate_selection_SelectFwe["feature_selection._univariate_selection.SelectFwe"]
    n_sklearn_feature_selection__univariate_selection_SelectKBest["feature_selection._univariate_selection.SelectKBest"]
    n_sklearn_feature_selection__univariate_selection_SelectPercentile["feature_selection._univariate_selection.SelectPercentile"]
    n_sklearn_feature_selection__univariate_selection__BaseFilter["feature_selection._univariate_selection._BaseFilter"]
    n_sklearn_feature_selection__variance_threshold_VarianceThreshold["feature_selection._variance_threshold.VarianceThreshold"]
    n_sklearn_base_TransformerMixin --> n_sklearn_feature_selection__base_SelectorMixin
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_selection__from_model_SelectFromModel
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_feature_selection__from_model_SelectFromModel
    n_sklearn_feature_selection__base_SelectorMixin --> n_sklearn_feature_selection__from_model_SelectFromModel
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_selection__rfe_RFE
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_feature_selection__rfe_RFE
    n_sklearn_feature_selection__base_SelectorMixin --> n_sklearn_feature_selection__rfe_RFE
    n_sklearn_feature_selection__rfe_RFE --> n_sklearn_feature_selection__rfe_RFECV
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_selection__sequential_SequentialFeatureSelector
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_feature_selection__sequential_SequentialFeatureSelector
    n_sklearn_feature_selection__base_SelectorMixin --> n_sklearn_feature_selection__sequential_SequentialFeatureSelector
    n_sklearn_feature_selection__univariate_selection__BaseFilter --> n_sklearn_feature_selection__univariate_selection_GenericUnivariateSelect
    n_sklearn_feature_selection__univariate_selection__BaseFilter --> n_sklearn_feature_selection__univariate_selection_SelectFdr
    n_sklearn_feature_selection__univariate_selection__BaseFilter --> n_sklearn_feature_selection__univariate_selection_SelectFpr
    n_sklearn_feature_selection__univariate_selection__BaseFilter --> n_sklearn_feature_selection__univariate_selection_SelectFwe
    n_sklearn_feature_selection__univariate_selection__BaseFilter --> n_sklearn_feature_selection__univariate_selection_SelectKBest
    n_sklearn_feature_selection__univariate_selection__BaseFilter --> n_sklearn_feature_selection__univariate_selection_SelectPercentile
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_selection__univariate_selection__BaseFilter
    n_sklearn_feature_selection__base_SelectorMixin --> n_sklearn_feature_selection__univariate_selection__BaseFilter
    n_sklearn_base_BaseEstimator --> n_sklearn_feature_selection__variance_threshold_VarianceThreshold
    n_sklearn_feature_selection__base_SelectorMixin --> n_sklearn_feature_selection__variance_threshold_VarianceThreshold
```

## `frozen`

- 클래스 수: 1
- 내부 edge: 1
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_frozen__frozen_FrozenEstimator["frozen._frozen.FrozenEstimator"]
    n_sklearn_base_BaseEstimator --> n_sklearn_frozen__frozen_FrozenEstimator
```

## `gaussian_process`

- 클래스 수: 21
- 내부 edge: 29
- 외부 edge: 1

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_gaussian_process__gpc_GaussianProcessClassifier["gaussian_process._gpc.GaussianProcessClassifier"]
    n_sklearn_gaussian_process__gpc__BinaryGaussianProcessClassifierLaplace["gaussian_process._gpc._BinaryGaussianProcessClassifierLaplace"]
    n_sklearn_gaussian_process__gpr_GaussianProcessRegressor["gaussian_process._gpr.GaussianProcessRegressor"]
    n_sklearn_gaussian_process_kernels_CompoundKernel["gaussian_process.kernels.CompoundKernel"]
    n_sklearn_gaussian_process_kernels_ConstantKernel["gaussian_process.kernels.ConstantKernel"]
    n_sklearn_gaussian_process_kernels_DotProduct["gaussian_process.kernels.DotProduct"]
    n_sklearn_gaussian_process_kernels_ExpSineSquared["gaussian_process.kernels.ExpSineSquared"]
    n_sklearn_gaussian_process_kernels_Exponentiation["gaussian_process.kernels.Exponentiation"]
    n_sklearn_gaussian_process_kernels_GenericKernelMixin["gaussian_process.kernels.GenericKernelMixin"]
    n_sklearn_gaussian_process_kernels_Hyperparameter["gaussian_process.kernels.Hyperparameter"]
    n_sklearn_gaussian_process_kernels_Kernel["gaussian_process.kernels.Kernel"]
    n_sklearn_gaussian_process_kernels_KernelOperator["gaussian_process.kernels.KernelOperator"]
    n_sklearn_gaussian_process_kernels_Matern["gaussian_process.kernels.Matern"]
    n_sklearn_gaussian_process_kernels_NormalizedKernelMixin["gaussian_process.kernels.NormalizedKernelMixin"]
    n_sklearn_gaussian_process_kernels_PairwiseKernel["gaussian_process.kernels.PairwiseKernel"]
    n_sklearn_gaussian_process_kernels_Product["gaussian_process.kernels.Product"]
    n_sklearn_gaussian_process_kernels_RBF["gaussian_process.kernels.RBF"]
    n_sklearn_gaussian_process_kernels_RationalQuadratic["gaussian_process.kernels.RationalQuadratic"]
    n_sklearn_gaussian_process_kernels_StationaryKernelMixin["gaussian_process.kernels.StationaryKernelMixin"]
    n_sklearn_gaussian_process_kernels_Sum["gaussian_process.kernels.Sum"]
    n_sklearn_gaussian_process_kernels_WhiteKernel["gaussian_process.kernels.WhiteKernel"]
    e_collections_namedtuple["collections.namedtuple (external)"]
    n_sklearn_base_BaseEstimator --> n_sklearn_gaussian_process__gpc_GaussianProcessClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_gaussian_process__gpc_GaussianProcessClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_gaussian_process__gpc__BinaryGaussianProcessClassifierLaplace
    n_sklearn_base_BaseEstimator --> n_sklearn_gaussian_process__gpr_GaussianProcessRegressor
    n_sklearn_base_MultiOutputMixin --> n_sklearn_gaussian_process__gpr_GaussianProcessRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_gaussian_process__gpr_GaussianProcessRegressor
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_CompoundKernel
    n_sklearn_gaussian_process_kernels_GenericKernelMixin --> n_sklearn_gaussian_process_kernels_ConstantKernel
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_ConstantKernel
    n_sklearn_gaussian_process_kernels_StationaryKernelMixin --> n_sklearn_gaussian_process_kernels_ConstantKernel
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_DotProduct
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_ExpSineSquared
    n_sklearn_gaussian_process_kernels_NormalizedKernelMixin --> n_sklearn_gaussian_process_kernels_ExpSineSquared
    n_sklearn_gaussian_process_kernels_StationaryKernelMixin --> n_sklearn_gaussian_process_kernels_ExpSineSquared
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_Exponentiation
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_KernelOperator
    n_sklearn_gaussian_process_kernels_RBF --> n_sklearn_gaussian_process_kernels_Matern
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_PairwiseKernel
    n_sklearn_gaussian_process_kernels_KernelOperator --> n_sklearn_gaussian_process_kernels_Product
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_RBF
    n_sklearn_gaussian_process_kernels_NormalizedKernelMixin --> n_sklearn_gaussian_process_kernels_RBF
    n_sklearn_gaussian_process_kernels_StationaryKernelMixin --> n_sklearn_gaussian_process_kernels_RBF
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_RationalQuadratic
    n_sklearn_gaussian_process_kernels_NormalizedKernelMixin --> n_sklearn_gaussian_process_kernels_RationalQuadratic
    n_sklearn_gaussian_process_kernels_StationaryKernelMixin --> n_sklearn_gaussian_process_kernels_RationalQuadratic
    n_sklearn_gaussian_process_kernels_KernelOperator --> n_sklearn_gaussian_process_kernels_Sum
    n_sklearn_gaussian_process_kernels_GenericKernelMixin --> n_sklearn_gaussian_process_kernels_WhiteKernel
    n_sklearn_gaussian_process_kernels_Kernel --> n_sklearn_gaussian_process_kernels_WhiteKernel
    n_sklearn_gaussian_process_kernels_StationaryKernelMixin --> n_sklearn_gaussian_process_kernels_WhiteKernel
    e_collections_namedtuple --> n_sklearn_gaussian_process_kernels_Hyperparameter
```

## `impute`

- 클래스 수: 5
- 내부 edge: 7
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_impute__base_MissingIndicator["impute._base.MissingIndicator"]
    n_sklearn_impute__base_SimpleImputer["impute._base.SimpleImputer"]
    n_sklearn_impute__base__BaseImputer["impute._base._BaseImputer"]
    n_sklearn_impute__iterative_IterativeImputer["impute._iterative.IterativeImputer"]
    n_sklearn_impute__knn_KNNImputer["impute._knn.KNNImputer"]
    n_sklearn_base_BaseEstimator --> n_sklearn_impute__base_MissingIndicator
    n_sklearn_base_TransformerMixin --> n_sklearn_impute__base_MissingIndicator
    n_sklearn_impute__base__BaseImputer --> n_sklearn_impute__base_SimpleImputer
    n_sklearn_base_BaseEstimator --> n_sklearn_impute__base__BaseImputer
    n_sklearn_base_TransformerMixin --> n_sklearn_impute__base__BaseImputer
    n_sklearn_impute__base__BaseImputer --> n_sklearn_impute__iterative_IterativeImputer
    n_sklearn_impute__base__BaseImputer --> n_sklearn_impute__knn_KNNImputer
```

## `isotonic`

- 클래스 수: 1
- 내부 edge: 3
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_isotonic_IsotonicRegression["isotonic.IsotonicRegression"]
    n_sklearn_base_BaseEstimator --> n_sklearn_isotonic_IsotonicRegression
    n_sklearn_base_RegressorMixin --> n_sklearn_isotonic_IsotonicRegression
    n_sklearn_base_TransformerMixin --> n_sklearn_isotonic_IsotonicRegression
```

## `kernel_approximation`

- 클래스 수: 5
- 내부 edge: 14
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_kernel_approximation_AdditiveChi2Sampler["kernel_approximation.AdditiveChi2Sampler"]
    n_sklearn_kernel_approximation_Nystroem["kernel_approximation.Nystroem"]
    n_sklearn_kernel_approximation_PolynomialCountSketch["kernel_approximation.PolynomialCountSketch"]
    n_sklearn_kernel_approximation_RBFSampler["kernel_approximation.RBFSampler"]
    n_sklearn_kernel_approximation_SkewedChi2Sampler["kernel_approximation.SkewedChi2Sampler"]
    n_sklearn_base_BaseEstimator --> n_sklearn_kernel_approximation_AdditiveChi2Sampler
    n_sklearn_base_TransformerMixin --> n_sklearn_kernel_approximation_AdditiveChi2Sampler
    n_sklearn_base_BaseEstimator --> n_sklearn_kernel_approximation_Nystroem
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_kernel_approximation_Nystroem
    n_sklearn_base_TransformerMixin --> n_sklearn_kernel_approximation_Nystroem
    n_sklearn_base_BaseEstimator --> n_sklearn_kernel_approximation_PolynomialCountSketch
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_kernel_approximation_PolynomialCountSketch
    n_sklearn_base_TransformerMixin --> n_sklearn_kernel_approximation_PolynomialCountSketch
    n_sklearn_base_BaseEstimator --> n_sklearn_kernel_approximation_RBFSampler
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_kernel_approximation_RBFSampler
    n_sklearn_base_TransformerMixin --> n_sklearn_kernel_approximation_RBFSampler
    n_sklearn_base_BaseEstimator --> n_sklearn_kernel_approximation_SkewedChi2Sampler
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_kernel_approximation_SkewedChi2Sampler
    n_sklearn_base_TransformerMixin --> n_sklearn_kernel_approximation_SkewedChi2Sampler
```

## `kernel_ridge`

- 클래스 수: 1
- 내부 edge: 3
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_kernel_ridge_KernelRidge["kernel_ridge.KernelRidge"]
    n_sklearn_base_BaseEstimator --> n_sklearn_kernel_ridge_KernelRidge
    n_sklearn_base_MultiOutputMixin --> n_sklearn_kernel_ridge_KernelRidge
    n_sklearn_base_RegressorMixin --> n_sklearn_kernel_ridge_KernelRidge
```

## `linear_model`

- 클래스 수: 57
- 내부 edge: 92
- 외부 edge: 4

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_OutlierMixin["base.OutlierMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_linear_model__base_LinearClassifierMixin["linear_model._base.LinearClassifierMixin"]
    n_sklearn_linear_model__base_LinearModel["linear_model._base.LinearModel"]
    n_sklearn_linear_model__base_LinearRegression["linear_model._base.LinearRegression"]
    n_sklearn_linear_model__base_SparseCoefMixin["linear_model._base.SparseCoefMixin"]
    n_sklearn_linear_model__bayes_ARDRegression["linear_model._bayes.ARDRegression"]
    n_sklearn_linear_model__bayes_BayesianRidge["linear_model._bayes.BayesianRidge"]
    n_sklearn_linear_model__coordinate_descent_ElasticNet["linear_model._coordinate_descent.ElasticNet"]
    n_sklearn_linear_model__coordinate_descent_ElasticNetCV["linear_model._coordinate_descent.ElasticNetCV"]
    n_sklearn_linear_model__coordinate_descent_Lasso["linear_model._coordinate_descent.Lasso"]
    n_sklearn_linear_model__coordinate_descent_LassoCV["linear_model._coordinate_descent.LassoCV"]
    n_sklearn_linear_model__coordinate_descent_LinearModelCV["linear_model._coordinate_descent.LinearModelCV"]
    n_sklearn_linear_model__coordinate_descent_MultiTaskElasticNet["linear_model._coordinate_descent.MultiTaskElasticNet"]
    n_sklearn_linear_model__coordinate_descent_MultiTaskElasticNetCV["linear_model._coordinate_descent.MultiTaskElasticNetCV"]
    n_sklearn_linear_model__coordinate_descent_MultiTaskLasso["linear_model._coordinate_descent.MultiTaskLasso"]
    n_sklearn_linear_model__coordinate_descent_MultiTaskLassoCV["linear_model._coordinate_descent.MultiTaskLassoCV"]
    n_sklearn_linear_model__glm__newton_solver_NewtonCholeskySolver["linear_model._glm._newton_solver.NewtonCholeskySolver"]
    n_sklearn_linear_model__glm__newton_solver_NewtonSolver["linear_model._glm._newton_solver.NewtonSolver"]
    n_sklearn_linear_model__glm_glm_GammaRegressor["linear_model._glm.glm.GammaRegressor"]
    n_sklearn_linear_model__glm_glm_PoissonRegressor["linear_model._glm.glm.PoissonRegressor"]
    n_sklearn_linear_model__glm_glm_TweedieRegressor["linear_model._glm.glm.TweedieRegressor"]
    n_sklearn_linear_model__glm_glm__GeneralizedLinearRegressor["linear_model._glm.glm._GeneralizedLinearRegressor"]
    n_sklearn_linear_model__huber_HuberRegressor["linear_model._huber.HuberRegressor"]
    n_sklearn_linear_model__least_angle_Lars["linear_model._least_angle.Lars"]
    n_sklearn_linear_model__least_angle_LarsCV["linear_model._least_angle.LarsCV"]
    n_sklearn_linear_model__least_angle_LassoLars["linear_model._least_angle.LassoLars"]
    n_sklearn_linear_model__least_angle_LassoLarsCV["linear_model._least_angle.LassoLarsCV"]
    n_sklearn_linear_model__least_angle_LassoLarsIC["linear_model._least_angle.LassoLarsIC"]
    n_sklearn_linear_model__logistic_LogisticRegression["linear_model._logistic.LogisticRegression"]
    n_sklearn_linear_model__logistic_LogisticRegressionCV["linear_model._logistic.LogisticRegressionCV"]
    n_sklearn_linear_model__omp_OrthogonalMatchingPursuit["linear_model._omp.OrthogonalMatchingPursuit"]
    n_sklearn_linear_model__omp_OrthogonalMatchingPursuitCV["linear_model._omp.OrthogonalMatchingPursuitCV"]
    n_sklearn_linear_model__passive_aggressive_PassiveAggressiveClassifier["linear_model._passive_aggressive.PassiveAggressiveClassifier"]
    n_sklearn_linear_model__passive_aggressive_PassiveAggressiveRegressor["linear_model._passive_aggressive.PassiveAggressiveRegressor"]
    n_sklearn_linear_model__perceptron_Perceptron["linear_model._perceptron.Perceptron"]
    n_sklearn_linear_model__quantile_QuantileRegressor["linear_model._quantile.QuantileRegressor"]
    n_sklearn_linear_model__ransac_RANSACRegressor["linear_model._ransac.RANSACRegressor"]
    n_sklearn_linear_model__ridge_Ridge["linear_model._ridge.Ridge"]
    n_sklearn_linear_model__ridge_RidgeCV["linear_model._ridge.RidgeCV"]
    n_sklearn_linear_model__ridge_RidgeClassifier["linear_model._ridge.RidgeClassifier"]
    n_sklearn_linear_model__ridge_RidgeClassifierCV["linear_model._ridge.RidgeClassifierCV"]
    n_sklearn_linear_model__ridge__BaseRidge["linear_model._ridge._BaseRidge"]
    n_sklearn_linear_model__ridge__BaseRidgeCV["linear_model._ridge._BaseRidgeCV"]
    n_sklearn_linear_model__ridge__IdentityClassifier["linear_model._ridge._IdentityClassifier"]
    n_sklearn_linear_model__ridge__IdentityRegressor["linear_model._ridge._IdentityRegressor"]
    n_sklearn_linear_model__ridge__RidgeClassifierMixin["linear_model._ridge._RidgeClassifierMixin"]
    n_sklearn_linear_model__ridge__RidgeGCV["linear_model._ridge._RidgeGCV"]
    n_sklearn_linear_model__ridge__XT_CenterStackOp["linear_model._ridge._XT_CenterStackOp"]
    n_sklearn_linear_model__ridge__X_CenterStackOp["linear_model._ridge._X_CenterStackOp"]
    n_sklearn_linear_model__stochastic_gradient_BaseSGD["linear_model._stochastic_gradient.BaseSGD"]
    n_sklearn_linear_model__stochastic_gradient_BaseSGDClassifier["linear_model._stochastic_gradient.BaseSGDClassifier"]
    n_sklearn_linear_model__stochastic_gradient_BaseSGDRegressor["linear_model._stochastic_gradient.BaseSGDRegressor"]
    n_sklearn_linear_model__stochastic_gradient_SGDClassifier["linear_model._stochastic_gradient.SGDClassifier"]
    n_sklearn_linear_model__stochastic_gradient_SGDOneClassSVM["linear_model._stochastic_gradient.SGDOneClassSVM"]
    n_sklearn_linear_model__stochastic_gradient_SGDRegressor["linear_model._stochastic_gradient.SGDRegressor"]
    n_sklearn_linear_model__theil_sen_TheilSenRegressor["linear_model._theil_sen.TheilSenRegressor"]
    e_abc_ABC["abc.ABC (external)"]
    e_scipy_sparse_linalg__interface_LinearOperator["scipy.sparse.linalg._interface.LinearOperator (external)"]
    n_sklearn_base_ClassifierMixin --> n_sklearn_linear_model__base_LinearClassifierMixin
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__base_LinearModel
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__base_LinearRegression
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__base_LinearRegression
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__base_LinearRegression
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__bayes_ARDRegression
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__bayes_ARDRegression
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__bayes_BayesianRidge
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__bayes_BayesianRidge
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__coordinate_descent_ElasticNet
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__coordinate_descent_ElasticNet
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__coordinate_descent_ElasticNet
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__coordinate_descent_ElasticNetCV
    n_sklearn_linear_model__coordinate_descent_LinearModelCV --> n_sklearn_linear_model__coordinate_descent_ElasticNetCV
    n_sklearn_linear_model__coordinate_descent_ElasticNet --> n_sklearn_linear_model__coordinate_descent_Lasso
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__coordinate_descent_LassoCV
    n_sklearn_linear_model__coordinate_descent_LinearModelCV --> n_sklearn_linear_model__coordinate_descent_LassoCV
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__coordinate_descent_LinearModelCV
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__coordinate_descent_LinearModelCV
    n_sklearn_linear_model__coordinate_descent_Lasso --> n_sklearn_linear_model__coordinate_descent_MultiTaskElasticNet
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__coordinate_descent_MultiTaskElasticNetCV
    n_sklearn_linear_model__coordinate_descent_LinearModelCV --> n_sklearn_linear_model__coordinate_descent_MultiTaskElasticNetCV
    n_sklearn_linear_model__coordinate_descent_MultiTaskElasticNet --> n_sklearn_linear_model__coordinate_descent_MultiTaskLasso
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__coordinate_descent_MultiTaskLassoCV
    n_sklearn_linear_model__coordinate_descent_LinearModelCV --> n_sklearn_linear_model__coordinate_descent_MultiTaskLassoCV
    n_sklearn_linear_model__glm__newton_solver_NewtonSolver --> n_sklearn_linear_model__glm__newton_solver_NewtonCholeskySolver
    n_sklearn_linear_model__glm_glm__GeneralizedLinearRegressor --> n_sklearn_linear_model__glm_glm_GammaRegressor
    n_sklearn_linear_model__glm_glm__GeneralizedLinearRegressor --> n_sklearn_linear_model__glm_glm_PoissonRegressor
    n_sklearn_linear_model__glm_glm__GeneralizedLinearRegressor --> n_sklearn_linear_model__glm_glm_TweedieRegressor
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__glm_glm__GeneralizedLinearRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__glm_glm__GeneralizedLinearRegressor
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__huber_HuberRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__huber_HuberRegressor
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__huber_HuberRegressor
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__least_angle_Lars
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__least_angle_Lars
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__least_angle_Lars
    n_sklearn_linear_model__least_angle_Lars --> n_sklearn_linear_model__least_angle_LarsCV
    n_sklearn_linear_model__least_angle_Lars --> n_sklearn_linear_model__least_angle_LassoLars
    n_sklearn_linear_model__least_angle_LarsCV --> n_sklearn_linear_model__least_angle_LassoLarsCV
    n_sklearn_linear_model__least_angle_LassoLars --> n_sklearn_linear_model__least_angle_LassoLarsIC
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__logistic_LogisticRegression
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_linear_model__logistic_LogisticRegression
    n_sklearn_linear_model__base_SparseCoefMixin --> n_sklearn_linear_model__logistic_LogisticRegression
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__logistic_LogisticRegressionCV
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_linear_model__logistic_LogisticRegressionCV
    n_sklearn_linear_model__logistic_LogisticRegression --> n_sklearn_linear_model__logistic_LogisticRegressionCV
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__omp_OrthogonalMatchingPursuit
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__omp_OrthogonalMatchingPursuit
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__omp_OrthogonalMatchingPursuit
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__omp_OrthogonalMatchingPursuitCV
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__omp_OrthogonalMatchingPursuitCV
    n_sklearn_linear_model__stochastic_gradient_BaseSGDClassifier --> n_sklearn_linear_model__passive_aggressive_PassiveAggressiveClassifier
    n_sklearn_linear_model__stochastic_gradient_BaseSGDRegressor --> n_sklearn_linear_model__passive_aggressive_PassiveAggressiveRegressor
    n_sklearn_linear_model__stochastic_gradient_BaseSGDClassifier --> n_sklearn_linear_model__perceptron_Perceptron
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__quantile_QuantileRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__quantile_QuantileRegressor
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__quantile_QuantileRegressor
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__ransac_RANSACRegressor
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_linear_model__ransac_RANSACRegressor
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__ransac_RANSACRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__ransac_RANSACRegressor
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__ridge_Ridge
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__ridge_Ridge
    n_sklearn_linear_model__ridge__BaseRidge --> n_sklearn_linear_model__ridge_Ridge
    n_sklearn_base_MultiOutputMixin --> n_sklearn_linear_model__ridge_RidgeCV
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__ridge_RidgeCV
    n_sklearn_linear_model__ridge__BaseRidgeCV --> n_sklearn_linear_model__ridge_RidgeCV
    n_sklearn_linear_model__ridge__BaseRidge --> n_sklearn_linear_model__ridge_RidgeClassifier
    n_sklearn_linear_model__ridge__RidgeClassifierMixin --> n_sklearn_linear_model__ridge_RidgeClassifier
    n_sklearn_linear_model__ridge__BaseRidgeCV --> n_sklearn_linear_model__ridge_RidgeClassifierCV
    n_sklearn_linear_model__ridge__RidgeClassifierMixin --> n_sklearn_linear_model__ridge_RidgeClassifierCV
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__ridge__BaseRidge
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__ridge__BaseRidgeCV
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__ridge__IdentityClassifier
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_linear_model__ridge__IdentityClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__ridge__IdentityRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__ridge__IdentityRegressor
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_linear_model__ridge__RidgeClassifierMixin
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__ridge__RidgeGCV
    n_sklearn_base_BaseEstimator --> n_sklearn_linear_model__stochastic_gradient_BaseSGD
    n_sklearn_linear_model__base_SparseCoefMixin --> n_sklearn_linear_model__stochastic_gradient_BaseSGD
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_linear_model__stochastic_gradient_BaseSGDClassifier
    n_sklearn_linear_model__stochastic_gradient_BaseSGD --> n_sklearn_linear_model__stochastic_gradient_BaseSGDClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__stochastic_gradient_BaseSGDRegressor
    n_sklearn_linear_model__stochastic_gradient_BaseSGD --> n_sklearn_linear_model__stochastic_gradient_BaseSGDRegressor
    n_sklearn_linear_model__stochastic_gradient_BaseSGDClassifier --> n_sklearn_linear_model__stochastic_gradient_SGDClassifier
    n_sklearn_base_OutlierMixin --> n_sklearn_linear_model__stochastic_gradient_SGDOneClassSVM
    n_sklearn_linear_model__stochastic_gradient_BaseSGD --> n_sklearn_linear_model__stochastic_gradient_SGDOneClassSVM
    n_sklearn_linear_model__stochastic_gradient_BaseSGDRegressor --> n_sklearn_linear_model__stochastic_gradient_SGDRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_linear_model__theil_sen_TheilSenRegressor
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_linear_model__theil_sen_TheilSenRegressor
    e_abc_ABC --> n_sklearn_linear_model__coordinate_descent_LinearModelCV
    e_abc_ABC --> n_sklearn_linear_model__glm__newton_solver_NewtonSolver
    e_scipy_sparse_linalg__interface_LinearOperator --> n_sklearn_linear_model__ridge__XT_CenterStackOp
    e_scipy_sparse_linalg__interface_LinearOperator --> n_sklearn_linear_model__ridge__X_CenterStackOp
```

## `manifold`

- 클래스 수: 6
- 내부 edge: 13
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_base__UnstableArchMixin["base._UnstableArchMixin"]
    n_sklearn_manifold__classical_mds_ClassicalMDS["manifold._classical_mds.ClassicalMDS"]
    n_sklearn_manifold__isomap_Isomap["manifold._isomap.Isomap"]
    n_sklearn_manifold__locally_linear_LocallyLinearEmbedding["manifold._locally_linear.LocallyLinearEmbedding"]
    n_sklearn_manifold__mds_MDS["manifold._mds.MDS"]
    n_sklearn_manifold__spectral_embedding_SpectralEmbedding["manifold._spectral_embedding.SpectralEmbedding"]
    n_sklearn_manifold__t_sne_TSNE["manifold._t_sne.TSNE"]
    n_sklearn_base_BaseEstimator --> n_sklearn_manifold__classical_mds_ClassicalMDS
    n_sklearn_base_BaseEstimator --> n_sklearn_manifold__isomap_Isomap
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_manifold__isomap_Isomap
    n_sklearn_base_TransformerMixin --> n_sklearn_manifold__isomap_Isomap
    n_sklearn_base_BaseEstimator --> n_sklearn_manifold__locally_linear_LocallyLinearEmbedding
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_manifold__locally_linear_LocallyLinearEmbedding
    n_sklearn_base_TransformerMixin --> n_sklearn_manifold__locally_linear_LocallyLinearEmbedding
    n_sklearn_base__UnstableArchMixin --> n_sklearn_manifold__locally_linear_LocallyLinearEmbedding
    n_sklearn_base_BaseEstimator --> n_sklearn_manifold__mds_MDS
    n_sklearn_base_BaseEstimator --> n_sklearn_manifold__spectral_embedding_SpectralEmbedding
    n_sklearn_base_BaseEstimator --> n_sklearn_manifold__t_sne_TSNE
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_manifold__t_sne_TSNE
    n_sklearn_base_TransformerMixin --> n_sklearn_manifold__t_sne_TSNE
```

## `metrics`

- 클래스 수: 15
- 내부 edge: 11
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_ArgKmin["metrics._pairwise_distances_reduction._dispatcher.ArgKmin"]
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_ArgKminClassMode["metrics._pairwise_distances_reduction._dispatcher.ArgKminClassMode"]
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_BaseDistancesReductionDispatcher["metrics._pairwise_distances_reduction._dispatcher.BaseDistancesReductionDispatcher"]
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_RadiusNeighbors["metrics._pairwise_distances_reduction._dispatcher.RadiusNeighbors"]
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_RadiusNeighborsClassMode["metrics._pairwise_distances_reduction._dispatcher.RadiusNeighborsClassMode"]
    n_sklearn_metrics__plot_det_curve_DetCurveDisplay["metrics._plot.det_curve.DetCurveDisplay"]
    n_sklearn_metrics__plot_precision_recall_curve_PrecisionRecallDisplay["metrics._plot.precision_recall_curve.PrecisionRecallDisplay"]
    n_sklearn_metrics__plot_roc_curve_RocCurveDisplay["metrics._plot.roc_curve.RocCurveDisplay"]
    n_sklearn_metrics__scorer__BaseScorer["metrics._scorer._BaseScorer"]
    n_sklearn_metrics__scorer__CurveScorer["metrics._scorer._CurveScorer"]
    n_sklearn_metrics__scorer__PassthroughScorer["metrics._scorer._PassthroughScorer"]
    n_sklearn_metrics__scorer__Scorer["metrics._scorer._Scorer"]
    n_sklearn_utils__metadata_requests__MetadataRequester["utils._metadata_requests._MetadataRequester"]
    n_sklearn_utils__plotting__BinaryClassifierCurveDisplayMixin["utils._plotting._BinaryClassifierCurveDisplayMixin"]
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_BaseDistancesReductionDispatcher --> n_sklearn_metrics__pairwise_distances_reduction__dispatcher_ArgKmin
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_BaseDistancesReductionDispatcher --> n_sklearn_metrics__pairwise_distances_reduction__dispatcher_ArgKminClassMode
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_BaseDistancesReductionDispatcher --> n_sklearn_metrics__pairwise_distances_reduction__dispatcher_RadiusNeighbors
    n_sklearn_metrics__pairwise_distances_reduction__dispatcher_BaseDistancesReductionDispatcher --> n_sklearn_metrics__pairwise_distances_reduction__dispatcher_RadiusNeighborsClassMode
    n_sklearn_utils__plotting__BinaryClassifierCurveDisplayMixin --> n_sklearn_metrics__plot_det_curve_DetCurveDisplay
    n_sklearn_utils__plotting__BinaryClassifierCurveDisplayMixin --> n_sklearn_metrics__plot_precision_recall_curve_PrecisionRecallDisplay
    n_sklearn_utils__plotting__BinaryClassifierCurveDisplayMixin --> n_sklearn_metrics__plot_roc_curve_RocCurveDisplay
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_metrics__scorer__BaseScorer
    n_sklearn_metrics__scorer__BaseScorer --> n_sklearn_metrics__scorer__CurveScorer
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_metrics__scorer__PassthroughScorer
    n_sklearn_metrics__scorer__BaseScorer --> n_sklearn_metrics__scorer__Scorer
```

## `mixture`

- 클래스 수: 3
- 내부 edge: 4
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_DensityMixin["base.DensityMixin"]
    n_sklearn_mixture__base_BaseMixture["mixture._base.BaseMixture"]
    n_sklearn_mixture__bayesian_mixture_BayesianGaussianMixture["mixture._bayesian_mixture.BayesianGaussianMixture"]
    n_sklearn_mixture__gaussian_mixture_GaussianMixture["mixture._gaussian_mixture.GaussianMixture"]
    n_sklearn_base_BaseEstimator --> n_sklearn_mixture__base_BaseMixture
    n_sklearn_base_DensityMixin --> n_sklearn_mixture__base_BaseMixture
    n_sklearn_mixture__base_BaseMixture --> n_sklearn_mixture__bayesian_mixture_BayesianGaussianMixture
    n_sklearn_mixture__base_BaseMixture --> n_sklearn_mixture__gaussian_mixture_GaussianMixture
```

## `model_selection`

- 클래스 수: 37
- 내부 edge: 46
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_model_selection__classification_threshold_BaseThresholdClassifier["model_selection._classification_threshold.BaseThresholdClassifier"]
    n_sklearn_model_selection__classification_threshold_FixedThresholdClassifier["model_selection._classification_threshold.FixedThresholdClassifier"]
    n_sklearn_model_selection__classification_threshold_TunedThresholdClassifierCV["model_selection._classification_threshold.TunedThresholdClassifierCV"]
    n_sklearn_model_selection__plot_LearningCurveDisplay["model_selection._plot.LearningCurveDisplay"]
    n_sklearn_model_selection__plot_ValidationCurveDisplay["model_selection._plot.ValidationCurveDisplay"]
    n_sklearn_model_selection__plot__BaseCurveDisplay["model_selection._plot._BaseCurveDisplay"]
    n_sklearn_model_selection__search_BaseSearchCV["model_selection._search.BaseSearchCV"]
    n_sklearn_model_selection__search_GridSearchCV["model_selection._search.GridSearchCV"]
    n_sklearn_model_selection__search_RandomizedSearchCV["model_selection._search.RandomizedSearchCV"]
    n_sklearn_model_selection__search_successive_halving_BaseSuccessiveHalving["model_selection._search_successive_halving.BaseSuccessiveHalving"]
    n_sklearn_model_selection__search_successive_halving_HalvingGridSearchCV["model_selection._search_successive_halving.HalvingGridSearchCV"]
    n_sklearn_model_selection__search_successive_halving_HalvingRandomSearchCV["model_selection._search_successive_halving.HalvingRandomSearchCV"]
    n_sklearn_model_selection__split_BaseCrossValidator["model_selection._split.BaseCrossValidator"]
    n_sklearn_model_selection__split_BaseShuffleSplit["model_selection._split.BaseShuffleSplit"]
    n_sklearn_model_selection__split_GroupKFold["model_selection._split.GroupKFold"]
    n_sklearn_model_selection__split_GroupShuffleSplit["model_selection._split.GroupShuffleSplit"]
    n_sklearn_model_selection__split_GroupsConsumerMixin["model_selection._split.GroupsConsumerMixin"]
    n_sklearn_model_selection__split_KFold["model_selection._split.KFold"]
    n_sklearn_model_selection__split_LeaveOneGroupOut["model_selection._split.LeaveOneGroupOut"]
    n_sklearn_model_selection__split_LeaveOneOut["model_selection._split.LeaveOneOut"]
    n_sklearn_model_selection__split_LeavePGroupsOut["model_selection._split.LeavePGroupsOut"]
    n_sklearn_model_selection__split_LeavePOut["model_selection._split.LeavePOut"]
    n_sklearn_model_selection__split_PredefinedSplit["model_selection._split.PredefinedSplit"]
    n_sklearn_model_selection__split_RepeatedKFold["model_selection._split.RepeatedKFold"]
    n_sklearn_model_selection__split_RepeatedStratifiedKFold["model_selection._split.RepeatedStratifiedKFold"]
    n_sklearn_model_selection__split_ShuffleSplit["model_selection._split.ShuffleSplit"]
    n_sklearn_model_selection__split_StratifiedGroupKFold["model_selection._split.StratifiedGroupKFold"]
    n_sklearn_model_selection__split_StratifiedKFold["model_selection._split.StratifiedKFold"]
    n_sklearn_model_selection__split_StratifiedShuffleSplit["model_selection._split.StratifiedShuffleSplit"]
    n_sklearn_model_selection__split_TimeSeriesSplit["model_selection._split.TimeSeriesSplit"]
    n_sklearn_model_selection__split__BaseKFold["model_selection._split._BaseKFold"]
    n_sklearn_model_selection__split__CVIterableWrapper["model_selection._split._CVIterableWrapper"]
    n_sklearn_model_selection__split__RepeatedSplits["model_selection._split._RepeatedSplits"]
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin["model_selection._split._UnsupportedGroupCVMixin"]
    n_sklearn_utils__metadata_requests__MetadataRequester["utils._metadata_requests._MetadataRequester"]
    n_sklearn_base_BaseEstimator --> n_sklearn_model_selection__classification_threshold_BaseThresholdClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_model_selection__classification_threshold_BaseThresholdClassifier
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_model_selection__classification_threshold_BaseThresholdClassifier
    n_sklearn_model_selection__classification_threshold_BaseThresholdClassifier --> n_sklearn_model_selection__classification_threshold_FixedThresholdClassifier
    n_sklearn_model_selection__classification_threshold_BaseThresholdClassifier --> n_sklearn_model_selection__classification_threshold_TunedThresholdClassifierCV
    n_sklearn_model_selection__plot__BaseCurveDisplay --> n_sklearn_model_selection__plot_LearningCurveDisplay
    n_sklearn_model_selection__plot__BaseCurveDisplay --> n_sklearn_model_selection__plot_ValidationCurveDisplay
    n_sklearn_base_BaseEstimator --> n_sklearn_model_selection__search_BaseSearchCV
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_model_selection__search_BaseSearchCV
    n_sklearn_model_selection__search_BaseSearchCV --> n_sklearn_model_selection__search_GridSearchCV
    n_sklearn_model_selection__search_BaseSearchCV --> n_sklearn_model_selection__search_RandomizedSearchCV
    n_sklearn_model_selection__search_BaseSearchCV --> n_sklearn_model_selection__search_successive_halving_BaseSuccessiveHalving
    n_sklearn_model_selection__search_successive_halving_BaseSuccessiveHalving --> n_sklearn_model_selection__search_successive_halving_HalvingGridSearchCV
    n_sklearn_model_selection__search_successive_halving_BaseSuccessiveHalving --> n_sklearn_model_selection__search_successive_halving_HalvingRandomSearchCV
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_model_selection__split_BaseCrossValidator
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_model_selection__split_BaseShuffleSplit
    n_sklearn_model_selection__split_GroupsConsumerMixin --> n_sklearn_model_selection__split_GroupKFold
    n_sklearn_model_selection__split__BaseKFold --> n_sklearn_model_selection__split_GroupKFold
    n_sklearn_model_selection__split_BaseShuffleSplit --> n_sklearn_model_selection__split_GroupShuffleSplit
    n_sklearn_model_selection__split_GroupsConsumerMixin --> n_sklearn_model_selection__split_GroupShuffleSplit
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_model_selection__split_GroupsConsumerMixin
    n_sklearn_model_selection__split__BaseKFold --> n_sklearn_model_selection__split_KFold
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin --> n_sklearn_model_selection__split_KFold
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split_LeaveOneGroupOut
    n_sklearn_model_selection__split_GroupsConsumerMixin --> n_sklearn_model_selection__split_LeaveOneGroupOut
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split_LeaveOneOut
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin --> n_sklearn_model_selection__split_LeaveOneOut
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split_LeavePGroupsOut
    n_sklearn_model_selection__split_GroupsConsumerMixin --> n_sklearn_model_selection__split_LeavePGroupsOut
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split_LeavePOut
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin --> n_sklearn_model_selection__split_LeavePOut
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split_PredefinedSplit
    n_sklearn_model_selection__split__RepeatedSplits --> n_sklearn_model_selection__split_RepeatedKFold
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin --> n_sklearn_model_selection__split_RepeatedKFold
    n_sklearn_model_selection__split__RepeatedSplits --> n_sklearn_model_selection__split_RepeatedStratifiedKFold
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin --> n_sklearn_model_selection__split_RepeatedStratifiedKFold
    n_sklearn_model_selection__split_BaseShuffleSplit --> n_sklearn_model_selection__split_ShuffleSplit
    n_sklearn_model_selection__split__UnsupportedGroupCVMixin --> n_sklearn_model_selection__split_ShuffleSplit
    n_sklearn_model_selection__split_GroupsConsumerMixin --> n_sklearn_model_selection__split_StratifiedGroupKFold
    n_sklearn_model_selection__split__BaseKFold --> n_sklearn_model_selection__split_StratifiedGroupKFold
    n_sklearn_model_selection__split__BaseKFold --> n_sklearn_model_selection__split_StratifiedKFold
    n_sklearn_model_selection__split_BaseShuffleSplit --> n_sklearn_model_selection__split_StratifiedShuffleSplit
    n_sklearn_model_selection__split__BaseKFold --> n_sklearn_model_selection__split_TimeSeriesSplit
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split__BaseKFold
    n_sklearn_model_selection__split_BaseCrossValidator --> n_sklearn_model_selection__split__CVIterableWrapper
    n_sklearn_utils__metadata_requests__MetadataRequester --> n_sklearn_model_selection__split__RepeatedSplits
```

## `multiclass`

- 클래스 수: 4
- 내부 edge: 11
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_multiclass_OneVsOneClassifier["multiclass.OneVsOneClassifier"]
    n_sklearn_multiclass_OneVsRestClassifier["multiclass.OneVsRestClassifier"]
    n_sklearn_multiclass_OutputCodeClassifier["multiclass.OutputCodeClassifier"]
    n_sklearn_multiclass__ConstantPredictor["multiclass._ConstantPredictor"]
    n_sklearn_base_BaseEstimator --> n_sklearn_multiclass_OneVsOneClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_multiclass_OneVsOneClassifier
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_multiclass_OneVsOneClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_multiclass_OneVsRestClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_multiclass_OneVsRestClassifier
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_multiclass_OneVsRestClassifier
    n_sklearn_base_MultiOutputMixin --> n_sklearn_multiclass_OneVsRestClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_multiclass_OutputCodeClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_multiclass_OutputCodeClassifier
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_multiclass_OutputCodeClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_multiclass__ConstantPredictor
```

## `multioutput`

- 클래스 수: 6
- 내부 edge: 13
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_multioutput_ClassifierChain["multioutput.ClassifierChain"]
    n_sklearn_multioutput_MultiOutputClassifier["multioutput.MultiOutputClassifier"]
    n_sklearn_multioutput_MultiOutputRegressor["multioutput.MultiOutputRegressor"]
    n_sklearn_multioutput_RegressorChain["multioutput.RegressorChain"]
    n_sklearn_multioutput__BaseChain["multioutput._BaseChain"]
    n_sklearn_multioutput__MultiOutputEstimator["multioutput._MultiOutputEstimator"]
    n_sklearn_base_ClassifierMixin --> n_sklearn_multioutput_ClassifierChain
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_multioutput_ClassifierChain
    n_sklearn_multioutput__BaseChain --> n_sklearn_multioutput_ClassifierChain
    n_sklearn_base_ClassifierMixin --> n_sklearn_multioutput_MultiOutputClassifier
    n_sklearn_multioutput__MultiOutputEstimator --> n_sklearn_multioutput_MultiOutputClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_multioutput_MultiOutputRegressor
    n_sklearn_multioutput__MultiOutputEstimator --> n_sklearn_multioutput_MultiOutputRegressor
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_multioutput_RegressorChain
    n_sklearn_base_RegressorMixin --> n_sklearn_multioutput_RegressorChain
    n_sklearn_multioutput__BaseChain --> n_sklearn_multioutput_RegressorChain
    n_sklearn_base_BaseEstimator --> n_sklearn_multioutput__BaseChain
    n_sklearn_base_BaseEstimator --> n_sklearn_multioutput__MultiOutputEstimator
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_multioutput__MultiOutputEstimator
```

## `naive_bayes`

- 클래스 수: 7
- 내부 edge: 8
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_naive_bayes_BernoulliNB["naive_bayes.BernoulliNB"]
    n_sklearn_naive_bayes_CategoricalNB["naive_bayes.CategoricalNB"]
    n_sklearn_naive_bayes_ComplementNB["naive_bayes.ComplementNB"]
    n_sklearn_naive_bayes_GaussianNB["naive_bayes.GaussianNB"]
    n_sklearn_naive_bayes_MultinomialNB["naive_bayes.MultinomialNB"]
    n_sklearn_naive_bayes__BaseDiscreteNB["naive_bayes._BaseDiscreteNB"]
    n_sklearn_naive_bayes__BaseNB["naive_bayes._BaseNB"]
    n_sklearn_naive_bayes__BaseDiscreteNB --> n_sklearn_naive_bayes_BernoulliNB
    n_sklearn_naive_bayes__BaseDiscreteNB --> n_sklearn_naive_bayes_CategoricalNB
    n_sklearn_naive_bayes__BaseDiscreteNB --> n_sklearn_naive_bayes_ComplementNB
    n_sklearn_naive_bayes__BaseNB --> n_sklearn_naive_bayes_GaussianNB
    n_sklearn_naive_bayes__BaseDiscreteNB --> n_sklearn_naive_bayes_MultinomialNB
    n_sklearn_naive_bayes__BaseNB --> n_sklearn_naive_bayes__BaseDiscreteNB
    n_sklearn_base_BaseEstimator --> n_sklearn_naive_bayes__BaseNB
    n_sklearn_base_ClassifierMixin --> n_sklearn_naive_bayes__BaseNB
```

## `neighbors`

- 클래스 수: 15
- 내부 edge: 35
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_OutlierMixin["base.OutlierMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_discriminant_analysis_DiscriminantAnalysisPredictionMixin["discriminant_analysis.DiscriminantAnalysisPredictionMixin"]
    n_sklearn_neighbors__base_KNeighborsMixin["neighbors._base.KNeighborsMixin"]
    n_sklearn_neighbors__base_NeighborsBase["neighbors._base.NeighborsBase"]
    n_sklearn_neighbors__base_RadiusNeighborsMixin["neighbors._base.RadiusNeighborsMixin"]
    n_sklearn_neighbors__classification_KNeighborsClassifier["neighbors._classification.KNeighborsClassifier"]
    n_sklearn_neighbors__classification_RadiusNeighborsClassifier["neighbors._classification.RadiusNeighborsClassifier"]
    n_sklearn_neighbors__graph_KNeighborsTransformer["neighbors._graph.KNeighborsTransformer"]
    n_sklearn_neighbors__graph_RadiusNeighborsTransformer["neighbors._graph.RadiusNeighborsTransformer"]
    n_sklearn_neighbors__kde_KernelDensity["neighbors._kde.KernelDensity"]
    n_sklearn_neighbors__lof_LocalOutlierFactor["neighbors._lof.LocalOutlierFactor"]
    n_sklearn_neighbors__nca_NeighborhoodComponentsAnalysis["neighbors._nca.NeighborhoodComponentsAnalysis"]
    n_sklearn_neighbors__nearest_centroid_NearestCentroid["neighbors._nearest_centroid.NearestCentroid"]
    n_sklearn_neighbors__regression_KNeighborsRegressor["neighbors._regression.KNeighborsRegressor"]
    n_sklearn_neighbors__regression_RadiusNeighborsRegressor["neighbors._regression.RadiusNeighborsRegressor"]
    n_sklearn_neighbors__unsupervised_NearestNeighbors["neighbors._unsupervised.NearestNeighbors"]
    n_sklearn_base_BaseEstimator --> n_sklearn_neighbors__base_NeighborsBase
    n_sklearn_base_MultiOutputMixin --> n_sklearn_neighbors__base_NeighborsBase
    n_sklearn_base_ClassifierMixin --> n_sklearn_neighbors__classification_KNeighborsClassifier
    n_sklearn_neighbors__base_KNeighborsMixin --> n_sklearn_neighbors__classification_KNeighborsClassifier
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__classification_KNeighborsClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_neighbors__classification_RadiusNeighborsClassifier
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__classification_RadiusNeighborsClassifier
    n_sklearn_neighbors__base_RadiusNeighborsMixin --> n_sklearn_neighbors__classification_RadiusNeighborsClassifier
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_neighbors__graph_KNeighborsTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_neighbors__graph_KNeighborsTransformer
    n_sklearn_neighbors__base_KNeighborsMixin --> n_sklearn_neighbors__graph_KNeighborsTransformer
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__graph_KNeighborsTransformer
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_neighbors__graph_RadiusNeighborsTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_neighbors__graph_RadiusNeighborsTransformer
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__graph_RadiusNeighborsTransformer
    n_sklearn_neighbors__base_RadiusNeighborsMixin --> n_sklearn_neighbors__graph_RadiusNeighborsTransformer
    n_sklearn_base_BaseEstimator --> n_sklearn_neighbors__kde_KernelDensity
    n_sklearn_base_OutlierMixin --> n_sklearn_neighbors__lof_LocalOutlierFactor
    n_sklearn_neighbors__base_KNeighborsMixin --> n_sklearn_neighbors__lof_LocalOutlierFactor
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__lof_LocalOutlierFactor
    n_sklearn_base_BaseEstimator --> n_sklearn_neighbors__nca_NeighborhoodComponentsAnalysis
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_neighbors__nca_NeighborhoodComponentsAnalysis
    n_sklearn_base_TransformerMixin --> n_sklearn_neighbors__nca_NeighborhoodComponentsAnalysis
    n_sklearn_base_BaseEstimator --> n_sklearn_neighbors__nearest_centroid_NearestCentroid
    n_sklearn_base_ClassifierMixin --> n_sklearn_neighbors__nearest_centroid_NearestCentroid
    n_sklearn_discriminant_analysis_DiscriminantAnalysisPredictionMixin --> n_sklearn_neighbors__nearest_centroid_NearestCentroid
    n_sklearn_base_RegressorMixin --> n_sklearn_neighbors__regression_KNeighborsRegressor
    n_sklearn_neighbors__base_KNeighborsMixin --> n_sklearn_neighbors__regression_KNeighborsRegressor
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__regression_KNeighborsRegressor
    n_sklearn_base_RegressorMixin --> n_sklearn_neighbors__regression_RadiusNeighborsRegressor
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__regression_RadiusNeighborsRegressor
    n_sklearn_neighbors__base_RadiusNeighborsMixin --> n_sklearn_neighbors__regression_RadiusNeighborsRegressor
    n_sklearn_neighbors__base_KNeighborsMixin --> n_sklearn_neighbors__unsupervised_NearestNeighbors
    n_sklearn_neighbors__base_NeighborsBase --> n_sklearn_neighbors__unsupervised_NearestNeighbors
    n_sklearn_neighbors__base_RadiusNeighborsMixin --> n_sklearn_neighbors__unsupervised_NearestNeighbors
```

## `neural_network`

- 클래스 수: 7
- 내부 edge: 10
- 외부 edge: 1

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_neural_network__multilayer_perceptron_BaseMultilayerPerceptron["neural_network._multilayer_perceptron.BaseMultilayerPerceptron"]
    n_sklearn_neural_network__multilayer_perceptron_MLPClassifier["neural_network._multilayer_perceptron.MLPClassifier"]
    n_sklearn_neural_network__multilayer_perceptron_MLPRegressor["neural_network._multilayer_perceptron.MLPRegressor"]
    n_sklearn_neural_network__rbm_BernoulliRBM["neural_network._rbm.BernoulliRBM"]
    n_sklearn_neural_network__stochastic_optimizers_AdamOptimizer["neural_network._stochastic_optimizers.AdamOptimizer"]
    n_sklearn_neural_network__stochastic_optimizers_BaseOptimizer["neural_network._stochastic_optimizers.BaseOptimizer"]
    n_sklearn_neural_network__stochastic_optimizers_SGDOptimizer["neural_network._stochastic_optimizers.SGDOptimizer"]
    e_abc_ABC["abc.ABC (external)"]
    n_sklearn_base_BaseEstimator --> n_sklearn_neural_network__multilayer_perceptron_BaseMultilayerPerceptron
    n_sklearn_base_ClassifierMixin --> n_sklearn_neural_network__multilayer_perceptron_MLPClassifier
    n_sklearn_neural_network__multilayer_perceptron_BaseMultilayerPerceptron --> n_sklearn_neural_network__multilayer_perceptron_MLPClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_neural_network__multilayer_perceptron_MLPRegressor
    n_sklearn_neural_network__multilayer_perceptron_BaseMultilayerPerceptron --> n_sklearn_neural_network__multilayer_perceptron_MLPRegressor
    n_sklearn_base_BaseEstimator --> n_sklearn_neural_network__rbm_BernoulliRBM
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_neural_network__rbm_BernoulliRBM
    n_sklearn_base_TransformerMixin --> n_sklearn_neural_network__rbm_BernoulliRBM
    n_sklearn_neural_network__stochastic_optimizers_BaseOptimizer --> n_sklearn_neural_network__stochastic_optimizers_AdamOptimizer
    n_sklearn_neural_network__stochastic_optimizers_BaseOptimizer --> n_sklearn_neural_network__stochastic_optimizers_SGDOptimizer
    e_abc_ABC --> n_sklearn_neural_network__multilayer_perceptron_BaseMultilayerPerceptron
```

## `pipeline`

- 클래스 수: 2
- 내부 edge: 3
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_pipeline_FeatureUnion["pipeline.FeatureUnion"]
    n_sklearn_pipeline_Pipeline["pipeline.Pipeline"]
    n_sklearn_utils_metaestimators__BaseComposition["utils.metaestimators._BaseComposition"]
    n_sklearn_base_TransformerMixin --> n_sklearn_pipeline_FeatureUnion
    n_sklearn_utils_metaestimators__BaseComposition --> n_sklearn_pipeline_FeatureUnion
    n_sklearn_utils_metaestimators__BaseComposition --> n_sklearn_pipeline_Pipeline
```

## `preprocessing`

- 클래스 수: 20
- 내부 edge: 48
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_OneToOneFeatureMixin["base.OneToOneFeatureMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_preprocessing__data_Binarizer["preprocessing._data.Binarizer"]
    n_sklearn_preprocessing__data_KernelCenterer["preprocessing._data.KernelCenterer"]
    n_sklearn_preprocessing__data_MaxAbsScaler["preprocessing._data.MaxAbsScaler"]
    n_sklearn_preprocessing__data_MinMaxScaler["preprocessing._data.MinMaxScaler"]
    n_sklearn_preprocessing__data_Normalizer["preprocessing._data.Normalizer"]
    n_sklearn_preprocessing__data_PowerTransformer["preprocessing._data.PowerTransformer"]
    n_sklearn_preprocessing__data_QuantileTransformer["preprocessing._data.QuantileTransformer"]
    n_sklearn_preprocessing__data_RobustScaler["preprocessing._data.RobustScaler"]
    n_sklearn_preprocessing__data_StandardScaler["preprocessing._data.StandardScaler"]
    n_sklearn_preprocessing__discretization_KBinsDiscretizer["preprocessing._discretization.KBinsDiscretizer"]
    n_sklearn_preprocessing__encoders_OneHotEncoder["preprocessing._encoders.OneHotEncoder"]
    n_sklearn_preprocessing__encoders_OrdinalEncoder["preprocessing._encoders.OrdinalEncoder"]
    n_sklearn_preprocessing__encoders__BaseEncoder["preprocessing._encoders._BaseEncoder"]
    n_sklearn_preprocessing__function_transformer_FunctionTransformer["preprocessing._function_transformer.FunctionTransformer"]
    n_sklearn_preprocessing__label_LabelBinarizer["preprocessing._label.LabelBinarizer"]
    n_sklearn_preprocessing__label_LabelEncoder["preprocessing._label.LabelEncoder"]
    n_sklearn_preprocessing__label_MultiLabelBinarizer["preprocessing._label.MultiLabelBinarizer"]
    n_sklearn_preprocessing__polynomial_PolynomialFeatures["preprocessing._polynomial.PolynomialFeatures"]
    n_sklearn_preprocessing__polynomial_SplineTransformer["preprocessing._polynomial.SplineTransformer"]
    n_sklearn_preprocessing__target_encoder_TargetEncoder["preprocessing._target_encoder.TargetEncoder"]
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_Binarizer
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_Binarizer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_Binarizer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_KernelCenterer
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_preprocessing__data_KernelCenterer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_KernelCenterer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_MaxAbsScaler
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_MaxAbsScaler
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_MaxAbsScaler
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_MinMaxScaler
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_MinMaxScaler
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_MinMaxScaler
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_Normalizer
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_Normalizer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_Normalizer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_PowerTransformer
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_PowerTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_PowerTransformer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_QuantileTransformer
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_QuantileTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_QuantileTransformer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_RobustScaler
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_RobustScaler
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_RobustScaler
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__data_StandardScaler
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__data_StandardScaler
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__data_StandardScaler
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__discretization_KBinsDiscretizer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__discretization_KBinsDiscretizer
    n_sklearn_preprocessing__encoders__BaseEncoder --> n_sklearn_preprocessing__encoders_OneHotEncoder
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__encoders_OrdinalEncoder
    n_sklearn_preprocessing__encoders__BaseEncoder --> n_sklearn_preprocessing__encoders_OrdinalEncoder
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__encoders__BaseEncoder
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__encoders__BaseEncoder
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__function_transformer_FunctionTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__function_transformer_FunctionTransformer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__label_LabelBinarizer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__label_LabelBinarizer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__label_LabelEncoder
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__label_LabelEncoder
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__label_MultiLabelBinarizer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__label_MultiLabelBinarizer
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__polynomial_PolynomialFeatures
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__polynomial_PolynomialFeatures
    n_sklearn_base_BaseEstimator --> n_sklearn_preprocessing__polynomial_SplineTransformer
    n_sklearn_base_TransformerMixin --> n_sklearn_preprocessing__polynomial_SplineTransformer
    n_sklearn_base_OneToOneFeatureMixin --> n_sklearn_preprocessing__target_encoder_TargetEncoder
    n_sklearn_preprocessing__encoders__BaseEncoder --> n_sklearn_preprocessing__target_encoder_TargetEncoder
```

## `random_projection`

- 클래스 수: 3
- 내부 edge: 5
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin["base.ClassNamePrefixFeaturesOutMixin"]
    n_sklearn_base_TransformerMixin["base.TransformerMixin"]
    n_sklearn_random_projection_BaseRandomProjection["random_projection.BaseRandomProjection"]
    n_sklearn_random_projection_GaussianRandomProjection["random_projection.GaussianRandomProjection"]
    n_sklearn_random_projection_SparseRandomProjection["random_projection.SparseRandomProjection"]
    n_sklearn_base_BaseEstimator --> n_sklearn_random_projection_BaseRandomProjection
    n_sklearn_base_ClassNamePrefixFeaturesOutMixin --> n_sklearn_random_projection_BaseRandomProjection
    n_sklearn_base_TransformerMixin --> n_sklearn_random_projection_BaseRandomProjection
    n_sklearn_random_projection_BaseRandomProjection --> n_sklearn_random_projection_GaussianRandomProjection
    n_sklearn_random_projection_BaseRandomProjection --> n_sklearn_random_projection_SparseRandomProjection
```

## `semi_supervised`

- 클래스 수: 4
- 내부 edge: 7
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MetaEstimatorMixin["base.MetaEstimatorMixin"]
    n_sklearn_semi_supervised__label_propagation_BaseLabelPropagation["semi_supervised._label_propagation.BaseLabelPropagation"]
    n_sklearn_semi_supervised__label_propagation_LabelPropagation["semi_supervised._label_propagation.LabelPropagation"]
    n_sklearn_semi_supervised__label_propagation_LabelSpreading["semi_supervised._label_propagation.LabelSpreading"]
    n_sklearn_semi_supervised__self_training_SelfTrainingClassifier["semi_supervised._self_training.SelfTrainingClassifier"]
    n_sklearn_base_BaseEstimator --> n_sklearn_semi_supervised__label_propagation_BaseLabelPropagation
    n_sklearn_base_ClassifierMixin --> n_sklearn_semi_supervised__label_propagation_BaseLabelPropagation
    n_sklearn_semi_supervised__label_propagation_BaseLabelPropagation --> n_sklearn_semi_supervised__label_propagation_LabelPropagation
    n_sklearn_semi_supervised__label_propagation_BaseLabelPropagation --> n_sklearn_semi_supervised__label_propagation_LabelSpreading
    n_sklearn_base_BaseEstimator --> n_sklearn_semi_supervised__self_training_SelfTrainingClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_semi_supervised__self_training_SelfTrainingClassifier
    n_sklearn_base_MetaEstimatorMixin --> n_sklearn_semi_supervised__self_training_SelfTrainingClassifier
```

## `svm`

- 클래스 수: 9
- 내부 edge: 16
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_OutlierMixin["base.OutlierMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_linear_model__base_LinearClassifierMixin["linear_model._base.LinearClassifierMixin"]
    n_sklearn_linear_model__base_LinearModel["linear_model._base.LinearModel"]
    n_sklearn_linear_model__base_SparseCoefMixin["linear_model._base.SparseCoefMixin"]
    n_sklearn_svm__base_BaseLibSVM["svm._base.BaseLibSVM"]
    n_sklearn_svm__base_BaseSVC["svm._base.BaseSVC"]
    n_sklearn_svm__classes_LinearSVC["svm._classes.LinearSVC"]
    n_sklearn_svm__classes_LinearSVR["svm._classes.LinearSVR"]
    n_sklearn_svm__classes_NuSVC["svm._classes.NuSVC"]
    n_sklearn_svm__classes_NuSVR["svm._classes.NuSVR"]
    n_sklearn_svm__classes_OneClassSVM["svm._classes.OneClassSVM"]
    n_sklearn_svm__classes_SVC["svm._classes.SVC"]
    n_sklearn_svm__classes_SVR["svm._classes.SVR"]
    n_sklearn_base_BaseEstimator --> n_sklearn_svm__base_BaseLibSVM
    n_sklearn_base_ClassifierMixin --> n_sklearn_svm__base_BaseSVC
    n_sklearn_svm__base_BaseLibSVM --> n_sklearn_svm__base_BaseSVC
    n_sklearn_base_BaseEstimator --> n_sklearn_svm__classes_LinearSVC
    n_sklearn_linear_model__base_LinearClassifierMixin --> n_sklearn_svm__classes_LinearSVC
    n_sklearn_linear_model__base_SparseCoefMixin --> n_sklearn_svm__classes_LinearSVC
    n_sklearn_base_RegressorMixin --> n_sklearn_svm__classes_LinearSVR
    n_sklearn_linear_model__base_LinearModel --> n_sklearn_svm__classes_LinearSVR
    n_sklearn_svm__base_BaseSVC --> n_sklearn_svm__classes_NuSVC
    n_sklearn_base_RegressorMixin --> n_sklearn_svm__classes_NuSVR
    n_sklearn_svm__base_BaseLibSVM --> n_sklearn_svm__classes_NuSVR
    n_sklearn_base_OutlierMixin --> n_sklearn_svm__classes_OneClassSVM
    n_sklearn_svm__base_BaseLibSVM --> n_sklearn_svm__classes_OneClassSVM
    n_sklearn_svm__base_BaseSVC --> n_sklearn_svm__classes_SVC
    n_sklearn_base_RegressorMixin --> n_sklearn_svm__classes_SVR
    n_sklearn_svm__base_BaseLibSVM --> n_sklearn_svm__classes_SVR
```

## `tree`

- 클래스 수: 36
- 내부 edge: 27
- 외부 edge: 0

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_base_MultiOutputMixin["base.MultiOutputMixin"]
    n_sklearn_base_RegressorMixin["base.RegressorMixin"]
    n_sklearn_tree__classes_BaseDecisionTree["tree._classes.BaseDecisionTree"]
    n_sklearn_tree__classes_DecisionTreeClassifier["tree._classes.DecisionTreeClassifier"]
    n_sklearn_tree__classes_DecisionTreeRegressor["tree._classes.DecisionTreeRegressor"]
    n_sklearn_tree__classes_ExtraTreeClassifier["tree._classes.ExtraTreeClassifier"]
    n_sklearn_tree__classes_ExtraTreeRegressor["tree._classes.ExtraTreeRegressor"]
    n_sklearn_tree__criterion_ClassificationCriterion["tree._criterion.ClassificationCriterion"]
    n_sklearn_tree__criterion_Criterion["tree._criterion.Criterion"]
    n_sklearn_tree__criterion_Entropy["tree._criterion.Entropy"]
    n_sklearn_tree__criterion_FriedmanMSE["tree._criterion.FriedmanMSE"]
    n_sklearn_tree__criterion_Gini["tree._criterion.Gini"]
    n_sklearn_tree__criterion_MAE["tree._criterion.MAE"]
    n_sklearn_tree__criterion_MSE["tree._criterion.MSE"]
    n_sklearn_tree__criterion_Poisson["tree._criterion.Poisson"]
    n_sklearn_tree__criterion_RegressionCriterion["tree._criterion.RegressionCriterion"]
    n_sklearn_tree__export__BaseTreeExporter["tree._export._BaseTreeExporter"]
    n_sklearn_tree__export__DOTTreeExporter["tree._export._DOTTreeExporter"]
    n_sklearn_tree__export__MPLTreeExporter["tree._export._MPLTreeExporter"]
    n_sklearn_tree__splitter_BestSparseSplitter["tree._splitter.BestSparseSplitter"]
    n_sklearn_tree__splitter_BestSplitter["tree._splitter.BestSplitter"]
    n_sklearn_tree__splitter_RandomSparseSplitter["tree._splitter.RandomSparseSplitter"]
    n_sklearn_tree__splitter_RandomSplitter["tree._splitter.RandomSplitter"]
    n_sklearn_tree__splitter_Splitter["tree._splitter.Splitter"]
    n_sklearn_tree__tree_BestFirstTreeBuilder["tree._tree.BestFirstTreeBuilder"]
    n_sklearn_tree__tree_DepthFirstTreeBuilder["tree._tree.DepthFirstTreeBuilder"]
    n_sklearn_tree__tree_TreeBuilder["tree._tree.TreeBuilder"]
    n_sklearn_tree__tree__AlphaPruner["tree._tree._AlphaPruner"]
    n_sklearn_tree__tree__CCPPruneController["tree._tree._CCPPruneController"]
    n_sklearn_tree__tree__PathFinder["tree._tree._PathFinder"]
    n_sklearn_tree__utils_PytestWeightedFenwickTree["tree._utils.PytestWeightedFenwickTree"]
    n_sklearn_tree__utils_WeightedFenwickTree["tree._utils.WeightedFenwickTree"]
    n_sklearn_base_BaseEstimator --> n_sklearn_tree__classes_BaseDecisionTree
    n_sklearn_base_MultiOutputMixin --> n_sklearn_tree__classes_BaseDecisionTree
    n_sklearn_base_ClassifierMixin --> n_sklearn_tree__classes_DecisionTreeClassifier
    n_sklearn_tree__classes_BaseDecisionTree --> n_sklearn_tree__classes_DecisionTreeClassifier
    n_sklearn_base_RegressorMixin --> n_sklearn_tree__classes_DecisionTreeRegressor
    n_sklearn_tree__classes_BaseDecisionTree --> n_sklearn_tree__classes_DecisionTreeRegressor
    n_sklearn_tree__classes_DecisionTreeClassifier --> n_sklearn_tree__classes_ExtraTreeClassifier
    n_sklearn_tree__classes_DecisionTreeRegressor --> n_sklearn_tree__classes_ExtraTreeRegressor
    n_sklearn_tree__criterion_Criterion --> n_sklearn_tree__criterion_ClassificationCriterion
    n_sklearn_tree__criterion_ClassificationCriterion --> n_sklearn_tree__criterion_Entropy
    n_sklearn_tree__criterion_MSE --> n_sklearn_tree__criterion_FriedmanMSE
    n_sklearn_tree__criterion_ClassificationCriterion --> n_sklearn_tree__criterion_Gini
    n_sklearn_tree__criterion_Criterion --> n_sklearn_tree__criterion_MAE
    n_sklearn_tree__criterion_RegressionCriterion --> n_sklearn_tree__criterion_MSE
    n_sklearn_tree__criterion_RegressionCriterion --> n_sklearn_tree__criterion_Poisson
    n_sklearn_tree__criterion_Criterion --> n_sklearn_tree__criterion_RegressionCriterion
    n_sklearn_tree__export__BaseTreeExporter --> n_sklearn_tree__export__DOTTreeExporter
    n_sklearn_tree__export__BaseTreeExporter --> n_sklearn_tree__export__MPLTreeExporter
    n_sklearn_tree__splitter_Splitter --> n_sklearn_tree__splitter_BestSparseSplitter
    n_sklearn_tree__splitter_Splitter --> n_sklearn_tree__splitter_BestSplitter
    n_sklearn_tree__splitter_Splitter --> n_sklearn_tree__splitter_RandomSparseSplitter
    n_sklearn_tree__splitter_Splitter --> n_sklearn_tree__splitter_RandomSplitter
    n_sklearn_tree__tree_TreeBuilder --> n_sklearn_tree__tree_BestFirstTreeBuilder
    n_sklearn_tree__tree_TreeBuilder --> n_sklearn_tree__tree_DepthFirstTreeBuilder
    n_sklearn_tree__tree__CCPPruneController --> n_sklearn_tree__tree__AlphaPruner
    n_sklearn_tree__tree__CCPPruneController --> n_sklearn_tree__tree__PathFinder
    n_sklearn_tree__utils_WeightedFenwickTree --> n_sklearn_tree__utils_PytestWeightedFenwickTree
```

## `utils`

- 클래스 수: 76
- 내부 edge: 28
- 외부 edge: 15

```mermaid
graph TD
    n_sklearn_base_BaseEstimator["base.BaseEstimator"]
    n_sklearn_base_ClassifierMixin["base.ClassifierMixin"]
    n_sklearn_utils__bunch_Bunch["utils._bunch.Bunch"]
    n_sklearn_utils__encode_MissingValues["utils._encode.MissingValues"]
    n_sklearn_utils__encode__NaNCounter["utils._encode._NaNCounter"]
    n_sklearn_utils__encode__nandict["utils._encode._nandict"]
    n_sklearn_utils__mocking_CheckingClassifier["utils._mocking.CheckingClassifier"]
    n_sklearn_utils__mocking_NoSampleWeightWrapper["utils._mocking.NoSampleWeightWrapper"]
    n_sklearn_utils__mocking__MockEstimatorOnOffPrediction["utils._mocking._MockEstimatorOnOffPrediction"]
    n_sklearn_utils__param_validation_HasMethods["utils._param_validation.HasMethods"]
    n_sklearn_utils__param_validation_Interval["utils._param_validation.Interval"]
    n_sklearn_utils__param_validation_InvalidParameterError["utils._param_validation.InvalidParameterError"]
    n_sklearn_utils__param_validation_MissingValues["utils._param_validation.MissingValues"]
    n_sklearn_utils__param_validation_Options["utils._param_validation.Options"]
    n_sklearn_utils__param_validation_RealNotInt["utils._param_validation.RealNotInt"]
    n_sklearn_utils__param_validation_StrOptions["utils._param_validation.StrOptions"]
    n_sklearn_utils__param_validation__ArrayLikes["utils._param_validation._ArrayLikes"]
    n_sklearn_utils__param_validation__Booleans["utils._param_validation._Booleans"]
    n_sklearn_utils__param_validation__CVObjects["utils._param_validation._CVObjects"]
    n_sklearn_utils__param_validation__Callables["utils._param_validation._Callables"]
    n_sklearn_utils__param_validation__Constraint["utils._param_validation._Constraint"]
    n_sklearn_utils__param_validation__InstancesOf["utils._param_validation._InstancesOf"]
    n_sklearn_utils__param_validation__IterablesNotString["utils._param_validation._IterablesNotString"]
    n_sklearn_utils__param_validation__NanConstraint["utils._param_validation._NanConstraint"]
    n_sklearn_utils__param_validation__NoneConstraint["utils._param_validation._NoneConstraint"]
    n_sklearn_utils__param_validation__PandasNAConstraint["utils._param_validation._PandasNAConstraint"]
    n_sklearn_utils__param_validation__RandomStates["utils._param_validation._RandomStates"]
    n_sklearn_utils__param_validation__SparseMatrices["utils._param_validation._SparseMatrices"]
    n_sklearn_utils__param_validation__VerboseHelper["utils._param_validation._VerboseHelper"]
    n_sklearn_utils__pprint_KeyValTuple["utils._pprint.KeyValTuple"]
    n_sklearn_utils__pprint_KeyValTupleParam["utils._pprint.KeyValTupleParam"]
    n_sklearn_utils__pprint__EstimatorPrettyPrinter["utils._pprint._EstimatorPrettyPrinter"]
    n_sklearn_utils__repr_html_base_ReprHTMLMixin["utils._repr_html.base.ReprHTMLMixin"]
    n_sklearn_utils__repr_html_params_ParamsDict["utils._repr_html.params.ParamsDict"]
    n_sklearn_utils__set_output_ContainerAdapterProtocol["utils._set_output.ContainerAdapterProtocol"]
    n_sklearn_utils__testing__Raises["utils._testing._Raises"]
    n_sklearn_utils__vector_sentinel_StdVectorSentinel["utils._vector_sentinel.StdVectorSentinel"]
    n_sklearn_utils__vector_sentinel_StdVectorSentinelFloat64["utils._vector_sentinel.StdVectorSentinelFloat64"]
    n_sklearn_utils__vector_sentinel_StdVectorSentinelInt32["utils._vector_sentinel.StdVectorSentinelInt32"]
    n_sklearn_utils__vector_sentinel_StdVectorSentinelInt64["utils._vector_sentinel.StdVectorSentinelInt64"]
    n_sklearn_utils__vector_sentinel_StdVectorSentinelIntP["utils._vector_sentinel.StdVectorSentinelIntP"]
    n_sklearn_utils_metaestimators__BaseComposition["utils.metaestimators._BaseComposition"]
    n_sklearn_utils_optimize__LineSearchError["utils.optimize._LineSearchError"]
    n_sklearn_utils_parallel_Parallel["utils.parallel.Parallel"]
    e_RuntimeError["RuntimeError (external)"]
    e_TypeError["TypeError (external)"]
    e_ValueError["ValueError (external)"]
    e_abc_ABC["abc.ABC (external)"]
    e_collections_Counter["collections.Counter (external)"]
    e_collections_UserDict["collections.UserDict (external)"]
    e_contextlib_AbstractContextManager["contextlib.AbstractContextManager (external)"]
    e_dict["dict (external)"]
    e_joblib_parallel_Parallel["joblib.parallel.Parallel (external)"]
    e_numbers_Real["numbers.Real (external)"]
    e_pprint_PrettyPrinter["pprint.PrettyPrinter (external)"]
    e_tuple["tuple (external)"]
    e_typing_NamedTuple["typing.NamedTuple (external)"]
    e_typing_Protocol["typing.Protocol (external)"]
    n_sklearn_base_BaseEstimator --> n_sklearn_utils__mocking_CheckingClassifier
    n_sklearn_base_ClassifierMixin --> n_sklearn_utils__mocking_CheckingClassifier
    n_sklearn_base_BaseEstimator --> n_sklearn_utils__mocking_NoSampleWeightWrapper
    n_sklearn_base_BaseEstimator --> n_sklearn_utils__mocking__MockEstimatorOnOffPrediction
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation_HasMethods
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation_Interval
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation_MissingValues
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation_Options
    n_sklearn_utils__param_validation_Options --> n_sklearn_utils__param_validation_StrOptions
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__ArrayLikes
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__Booleans
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__CVObjects
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__Callables
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__InstancesOf
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__IterablesNotString
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__NanConstraint
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__NoneConstraint
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__PandasNAConstraint
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__RandomStates
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__SparseMatrices
    n_sklearn_utils__param_validation__Constraint --> n_sklearn_utils__param_validation__VerboseHelper
    n_sklearn_utils__pprint_KeyValTuple --> n_sklearn_utils__pprint_KeyValTupleParam
    n_sklearn_utils__repr_html_base_ReprHTMLMixin --> n_sklearn_utils__repr_html_params_ParamsDict
    n_sklearn_utils__vector_sentinel_StdVectorSentinel --> n_sklearn_utils__vector_sentinel_StdVectorSentinelFloat64
    n_sklearn_utils__vector_sentinel_StdVectorSentinel --> n_sklearn_utils__vector_sentinel_StdVectorSentinelInt32
    n_sklearn_utils__vector_sentinel_StdVectorSentinel --> n_sklearn_utils__vector_sentinel_StdVectorSentinelInt64
    n_sklearn_utils__vector_sentinel_StdVectorSentinel --> n_sklearn_utils__vector_sentinel_StdVectorSentinelIntP
    n_sklearn_base_BaseEstimator --> n_sklearn_utils_metaestimators__BaseComposition
    e_dict --> n_sklearn_utils__bunch_Bunch
    e_typing_NamedTuple --> n_sklearn_utils__encode_MissingValues
    e_collections_Counter --> n_sklearn_utils__encode__NaNCounter
    e_dict --> n_sklearn_utils__encode__nandict
    e_TypeError --> n_sklearn_utils__param_validation_InvalidParameterError
    e_ValueError --> n_sklearn_utils__param_validation_InvalidParameterError
    e_numbers_Real --> n_sklearn_utils__param_validation_RealNotInt
    e_abc_ABC --> n_sklearn_utils__param_validation__Constraint
    e_tuple --> n_sklearn_utils__pprint_KeyValTuple
    e_pprint_PrettyPrinter --> n_sklearn_utils__pprint__EstimatorPrettyPrinter
    e_collections_UserDict --> n_sklearn_utils__repr_html_params_ParamsDict
    e_typing_Protocol --> n_sklearn_utils__set_output_ContainerAdapterProtocol
    e_contextlib_AbstractContextManager --> n_sklearn_utils__testing__Raises
    e_RuntimeError --> n_sklearn_utils_optimize__LineSearchError
    e_joblib_parallel_Parallel --> n_sklearn_utils_parallel_Parallel
```

## 상속선이 없는 클래스

다음 클래스들은 분석된 범위에서 **즉시 부모/자식 edge가 없어서** Mermaid 그래프에 등장하지 않습니다. 대부분 명시적 base가 없거나, 독립 helper/data-holder 클래스입니다.

### `_loss`

- `_loss.link.Interval`

### `calibration`

- `calibration._CalibratedClassifier`

### `cluster`

- `cluster._birch._CFNode`
- `cluster._birch._CFSubcluster`
- `cluster._bisect_k_means._BisectingTree`
- `cluster._hdbscan._tree.TreeUnionFind`
- `cluster._hierarchical_fast.WeightedEdge`

### `compose`

- `compose._column_transformer.make_column_selector`

### `ensemble`

- `ensemble._gb.VerboseReporter`
- `ensemble._hist_gradient_boosting.grower.TreeGrower`
- `ensemble._hist_gradient_boosting.grower.TreeNode`
- `ensemble._hist_gradient_boosting.histogram.HistogramBuilder`
- `ensemble._hist_gradient_boosting.predictor.TreePredictor`
- `ensemble._hist_gradient_boosting.splitting.SplitInfo`
- `ensemble._hist_gradient_boosting.splitting.Splitter`

### `externals`

- `externals._arff.ArffDecoder`
- `externals._arff.ArffEncoder`
- `externals._arff.COOData`
- `externals._arff.EncodedNominalConversor`
- `externals._arff.NominalConversor`
- `externals._numpydoc.docscrape.Reader`
- `externals._packaging._structures.InfinityType`
- `externals._packaging._structures.NegativeInfinityType`
- `externals.array_api_compat.common._helpers._dask_device`
- `externals.array_api_compat.cupy._info.__array_namespace_info__`
- `externals.array_api_compat.dask.array._info.__array_namespace_info__`
- `externals.array_api_compat.numpy._info.__array_namespace_info__`
- `externals.array_api_compat.torch._info.__array_namespace_info__`
- `externals.array_api_extra._lib._at.at`

### `inspection`

- `inspection._plot.decision_boundary.DecisionBoundaryDisplay`
- `inspection._plot.partial_dependence.PartialDependenceDisplay`

### `linear_model`

- `linear_model._linear_loss.LinearModelLoss`
- `linear_model._stochastic_gradient._ValidationScoreCallback`

### `metrics`

- `metrics._plot.confusion_matrix.ConfusionMatrixDisplay`
- `metrics._plot.regression.PredictionErrorDisplay`
- `metrics._scorer._MultimetricScorer`

### `model_selection`

- `model_selection._search.ParameterGrid`
- `model_selection._search.ParameterSampler`
- `model_selection._search_successive_halving._SubsampleMetaSplitter`

### `neighbors`

- `neighbors._quad_tree._QuadTree`

### `tree`

- `tree._export.Sentinel`
- `tree._partitioner.DensePartitioner`
- `tree._partitioner.SparsePartitioner`
- `tree._reingold_tilford.DrawTree`
- `tree._reingold_tilford.Tree`
- `tree._tree.Tree`

### `utils`

- `utils._available_if._AvailableIfDescriptor`
- `utils._fast_dict.IntFloatDict`
- `utils._metadata_requests.MetadataRequest`
- `utils._metadata_requests.MetadataRouter`
- `utils._metadata_requests.MethodMapping`
- `utils._metadata_requests.MethodMetadataRequest`
- `utils._metadata_requests.RequestMethod`
- `utils._mocking.ArraySlicingWrapper`
- `utils._mocking.MockDataFrame`
- `utils._param_validation.Hidden`
- `utils._repr_html.estimator._IDCounter`
- `utils._repr_html.estimator._VisualBlock`
- `utils._set_output.ContainerAdaptersManager`
- `utils._set_output.PandasAdapter`
- `utils._set_output.PolarsAdapter`
- `utils._tags.ClassifierTags`
- `utils._tags.InputTags`
- `utils._tags.RegressorTags`
- `utils._tags.Tags`
- `utils._tags.TargetTags`
- `utils._tags.TransformerTags`
- `utils._testing.MinimalClassifier`
- `utils._testing.MinimalRegressor`
- `utils._testing.MinimalTransformer`
- `utils._testing.TempMemmap`
- `utils._testing._IgnoreWarnings`
- `utils.deprecation.deprecated`
- `utils.estimator_checks._NotAnArray`
- `utils.parallel._FuncWrapper`
