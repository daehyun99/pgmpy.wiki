# skpro 클래스 역할 표

- 범위: `skpro/` 패키지 아래의 모든 Python 클래스(공개 클래스 + 내부 클래스 + 테스트/fixture 클래스)

- 설명은 클래스명, 모듈명, 원본 docstring 첫 문장을 바탕으로 요약했습니다.


| 경로 | 클래스 | 클래스 설명 |
|---|---|---|
| `skpro/base/_base.py` | `_CommonTags` | 모든 estimator 기본 클래스에서 공통으로 쓰는 태그 정의 믹스인. |
| `skpro/base/_base.py` | `BaseEstimator` | fit 가능한 estimator 전반의 공통 동작을 제공하는 기본 클래스. |
| `skpro/base/_base.py` | `BaseMetaEstimator` | 합성(meta) estimator의 공통 동작을 제공하는 기본 클래스. |
| `skpro/base/_base.py` | `BaseObject` | fit 가능한 객체 전반의 공통 동작을 제공하는 기본 클래스. |
| `skpro/datatypes/_base/_base.py` | `BaseConverter` | 데이터 타입 변환기의 기본 클래스. |
| `skpro/datatypes/_base/_base.py` | `BaseDatatype` | 데이터 타입 정의의 기본 클래스. |
| `skpro/datatypes/_base/_base.py` | `BaseExample` | 테스트와 `get_examples`에 쓰이는 예시 fixture의 기본 클래스. |
| `skpro/datatypes/_proba/_examples.py` | `_ProbaMulti` | 다변량 확률 예측(Proba) 예시 fixture의 공통 기반 클래스. |
| `skpro/datatypes/_proba/_examples.py` | `_ProbaMultiPredInt` | 다변량 interval prediction 형식의 Proba 예시 fixture. |
| `skpro/datatypes/_proba/_examples.py` | `_ProbaMultiPredQ` | 다변량 quantile prediction 형식의 Proba 예시 fixture. |
| `skpro/datatypes/_proba/_examples.py` | `_ProbaUniv` | 단변량 확률 예측(Proba) 예시 fixture의 공통 기반 클래스. |
| `skpro/datatypes/_proba/_examples.py` | `_ProbaUnivPredInt` | 단변량 interval prediction 형식의 Proba 예시 fixture. |
| `skpro/datatypes/_proba/_examples.py` | `_ProbaUnivPredQ` | 단변량 quantile prediction 형식의 Proba 예시 fixture. |
| `skpro/datatypes/_table/_base.py` | `BaseTable` | Table scitype 데이터 타입의 기본 클래스. |
| `skpro/datatypes/_table/_check.py` | `TableListOfDict` | 표 데이터를 list-of-dict 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_check.py` | `TableNp1D` | 표 데이터를 1차원 NumPy 배열 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_check.py` | `TableNp2D` | 표 데이터를 2차원 NumPy 배열 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_check.py` | `TablePdDataFrame` | 표 데이터를 pandas DataFrame 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_check.py` | `TablePdSeries` | 표 데이터를 pandas Series 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_check.py` | `TablePolarsEager` | 표 데이터를 eager Polars DataFrame 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_check.py` | `TablePolarsLazy` | 표 데이터를 lazy Polars DataFrame 형식으로 검사·표준화하는 데이터타입 스펙 클래스. |
| `skpro/datatypes/_table/_convert.py` | `Numpy1dToNumpy2D` | Table scitype의 1차원 NumPy 배열을 2차원 배열로 바꾸는 변환 클래스. |
| `skpro/datatypes/_table/_convert.py` | `TableIdentity` | Table scitype에서 같은 mtype 간 identity 변환을 담당하는 클래스. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTable` | 다변량 Table 예시 fixture의 공통 기반 클래스. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTableDf` | 다변량 Table의 pandas DataFrame 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTableListOfDict` | 다변량 Table의 list-of-dict 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTableNumpy1D` | 다변량 Table의 1차원 NumPy 배열 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTableNumpy2D` | 다변량 Table의 2차원 NumPy 배열 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTablePolarsEager` | 다변량 Table의 eager Polars DataFrame 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTablePolarsLazy` | 다변량 Table의 lazy Polars DataFrame 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_MultivTableSeries` | 다변량 Table의 pandas Series 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTable` | 단변량 Table 예시 fixture의 공통 기반 클래스. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTableDf` | 단변량 Table의 pandas DataFrame 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTableListOfDict` | 단변량 Table의 list-of-dict 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTableNumpy1D` | 단변량 Table의 1차원 NumPy 배열 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTableNumpy2D` | 단변량 Table의 2차원 NumPy 배열 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTablePolarsEager` | 단변량 Table의 eager Polars DataFrame 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTablePolarsLazy` | 단변량 Table의 lazy Polars DataFrame 예시 fixture. |
| `skpro/datatypes/_table/_examples.py` | `_UnivTableSeries` | 단변량 Table의 pandas Series 예시 fixture. |
| `skpro/distributions/adapters/scipy/_distribution.py` | `_ScipyAdapter` | SciPy 분포 객체와 skpro 분포 인터페이스를 연결하는 내부 어댑터. |
| `skpro/distributions/adapters/scipy/tests/test_scipy_adapters.py` | `ScipyDistributionFixtureGenerator` | SciPy 분포 어댑터 테스트용 fixture 생성기. |
| `skpro/distributions/adapters/scipy/tests/test_scipy_adapters.py` | `TestScipyAdapter` | SciPy 분포 어댑터를 검증하는 테스트 클래스. |
| `skpro/distributions/alpha.py` | `Alpha` | Alpha 확률분포를 구현하는 클래스. |
| `skpro/distributions/base/_base.py` | `_BaseTFDistribution` | TensorFlow Probability 분포를 skpro 인터페이스로 감싸는 내부 기반 클래스. |
| `skpro/distributions/base/_base.py` | `_Indexer` | 분포 객체에 pandas 유사 loc/iloc 접근을 제공하는 내부 인덱서. |
| `skpro/distributions/base/_base.py` | `BaseDistribution` | 확률분포 공통 인터페이스를 제공하는 기본 클래스. |
| `skpro/distributions/base/_base_array.py` | `_BaseArrayDistribution` | 배열 기반 확률분포의 기본 클래스. |
| `skpro/distributions/base/_delegate.py` | `_DelegatedDistribution` | 래핑한 분포 객체로 대부분의 메서드를 위임하는 내부 믹스인. |
| `skpro/distributions/beta.py` | `Beta` | Beta 확률분포를 구현하는 클래스. |
| `skpro/distributions/binomial.py` | `Binomial` | Binomial 확률분포를 구현하는 클래스. |
| `skpro/distributions/chi_squared.py` | `ChiSquared` | ChiSquared 확률분포를 구현하는 클래스. |
| `skpro/distributions/compose/_iid.py` | `IID` | 주어진 분포의 iid 표본 묶음을 표현하는 합성 분포 클래스. |
| `skpro/distributions/delta.py` | `Delta` | 상수값에 확률질량이 집중된 델타(확정적) 분포 클래스. |
| `skpro/distributions/empirical.py` | `Empirical` | 가중 델타 분포들의 합으로 표현되는 경험적 분포 클래스. |
| `skpro/distributions/erlang.py` | `Erlang` | Erlang 확률분포를 구현하는 클래스. |
| `skpro/distributions/exponential.py` | `Exponential` | Exponential 확률분포를 구현하는 클래스. |
| `skpro/distributions/fisk.py` | `Fisk` | Fisk 확률분포를 구현하는 클래스. |
| `skpro/distributions/gamma.py` | `Gamma` | Gamma 확률분포를 구현하는 클래스. |
| `skpro/distributions/geometric.py` | `Geometric` | Geometric 확률분포를 구현하는 클래스. |
| `skpro/distributions/halfcauchy.py` | `HalfCauchy` | HalfCauchy 확률분포를 구현하는 클래스. |
| `skpro/distributions/halflogistic.py` | `HalfLogistic` | HalfLogistic 확률분포를 구현하는 클래스. |
| `skpro/distributions/halfnormal.py` | `HalfNormal` | HalfNormal 확률분포를 구현하는 클래스. |
| `skpro/distributions/histogram.py` | `Histogram` | 구간 빈도 기반의 히스토그램 분포 클래스. |
| `skpro/distributions/hurdle.py` | `Hurdle` | 특정 값의 질량점과 연속 분포를 결합한 hurdle 분포 클래스. |
| `skpro/distributions/inversegamma.py` | `InverseGamma` | InverseGamma 확률분포를 구현하는 클래스. |
| `skpro/distributions/inversegaussian.py` | `InverseGaussian` | InverseGaussian 확률분포를 구현하는 클래스. |
| `skpro/distributions/laplace.py` | `Laplace` | Laplace 확률분포를 구현하는 클래스. |
| `skpro/distributions/left_truncated.py` | `LeftTruncated` | 하한을 제외하고 왼쪽 절단된 분포를 표현하는 클래스. |
| `skpro/distributions/loggamma.py` | `LogGamma` | LogGamma 확률분포를 구현하는 클래스. |
| `skpro/distributions/logistic.py` | `Logistic` | Logistic 확률분포를 구현하는 클래스. |
| `skpro/distributions/loglaplace.py` | `LogLaplace` | LogLaplace 확률분포를 구현하는 클래스. |
| `skpro/distributions/lognormal.py` | `LogNormal` | LogNormal 확률분포를 구현하는 클래스. |
| `skpro/distributions/meanscale.py` | `MeanScale` | 평균/스케일 계열 분포를 오프셋·스케일 변환과 함께 합성하는 분포 클래스. |
| `skpro/distributions/mixture.py` | `Mixture` | 여러 분포를 혼합해 하나의 혼합분포를 만드는 클래스. |
| `skpro/distributions/negative_binomial.py` | `NegativeBinomial` | NegativeBinomial 확률분포를 구현하는 클래스. |
| `skpro/distributions/normal.py` | `Normal` | Normal 확률분포를 구현하는 클래스. |
| `skpro/distributions/pareto.py` | `Pareto` | Pareto 확률분포를 구현하는 클래스. |
| `skpro/distributions/poisson.py` | `Poisson` | Poisson 확률분포를 구현하는 클래스. |
| `skpro/distributions/qpd.py` | `QPD_B` | 유계(bounded) 지지집합을 갖는 Johnson QPD. |
| `skpro/distributions/qpd.py` | `QPD_Johnson` | Johnson quantile-parameterized distribution의 공통 구현. |
| `skpro/distributions/qpd.py` | `QPD_S` | 반유계(semi-bounded) 지지집합을 갖는 Johnson QPD. |
| `skpro/distributions/qpd.py` | `QPD_U` | 무계(unbounded) 지지집합을 갖는 Johnson QPD. |
| `skpro/distributions/qpd_empirical.py` | `QPD_Empirical` | 경험적 분위수로 매개변수화한 분포 클래스. |
| `skpro/distributions/skew_normal.py` | `SkewNormal` | SkewNormal 확률분포를 구현하는 클래스. |
| `skpro/distributions/t.py` | `TDistribution` | TDistribution 확률분포를 구현하는 클래스. |
| `skpro/distributions/tests/test_all_distrs.py` | `DistributionFixtureGenerator` | 확률분포 테스트용 fixture 생성기. |
| `skpro/distributions/tests/test_all_distrs.py` | `TestAllDistributions` | 패키지의 모든 확률분포 구현에 대한 공통 테스트 클래스. |
| `skpro/distributions/tests/test_base_default_methods.py` | `_DistrDefaultMethodTester` | 기본 분포 메서드의 동작을 검증하기 위한 테스트용 분포 클래스. |
| `skpro/distributions/tests/test_base_default_methods.py` | `_DistrDefaultMethodTesterOnlySample` | 기본 분포 메서드 중 sample 중심 동작을 검증하기 위한 테스트용 분포 클래스. |
| `skpro/distributions/trafo/_transformed.py` | `TransformedDistribution` | 원소별 변환 함수를 적용해 만든 변환 분포 클래스. |
| `skpro/distributions/truncated.py` | `TruncatedDistribution` | 기존 분포를 구간으로 절단한 분포를 표현하는 클래스. |
| `skpro/distributions/truncated_normal.py` | `TruncatedNormal` | 절단 정규분포를 표현하는 클래스. |
| `skpro/distributions/uniform.py` | `Uniform` | Uniform 확률분포를 구현하는 클래스. |
| `skpro/distributions/weibull.py` | `Weibull` | Weibull 확률분포를 구현하는 클래스. |
| `skpro/metrics/_classes.py` | `AUCalibration` | 분포 예측의 calibration curve 면적을 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `ConstraintViolation` | 예측구간 제약 위반의 평균 절대량을 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `CRPS` | 분포 예측의 CRPS(continuous ranked probability score)를 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `EmpiricalCoverage` | 예측구간의 실제 포함 비율(empirical coverage)을 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `IntervalWidth` | 예측구간 폭(sharpness)을 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `LinearizedLogLoss` | 분포 예측용 선형화된 로그 손실 메트릭. |
| `skpro/metrics/_classes.py` | `LogLoss` | 분포 예측의 로그 손실을 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `PinballLoss` | 분위수/구간 예측의 pinball(quantile) loss를 계산하는 메트릭. |
| `skpro/metrics/_classes.py` | `SquaredDistrLoss` | 분포 예측용 제곱 손실 메트릭. |
| `skpro/metrics/base.py` | `BaseDistrMetric` | 분포 예측 메트릭의 중간 기본 클래스. |
| `skpro/metrics/base.py` | `BaseProbaMetric` | skpro 확률 예측 성능지표의 기본 클래스. |
| `skpro/metrics/base.py` | `BaseSurvDistrMetric` | 생존 분포 예측 메트릭의 중간 기본 클래스. |
| `skpro/metrics/survival/_c_harrell.py` | `ConcordanceHarrell` | Harrell concordance index를 계산하는 생존분석 메트릭. |
| `skpro/metrics/survival/_spll.py` | `SPLL` | 생존 분포 예측의 Survival Process Logarithmic Loss를 계산하는 메트릭. |
| `skpro/metrics/tests/test_distr_metrics.py` | `TestAllDistrMetrics` | 패키지의 모든 확률 회귀 분포 메트릭에 대한 공통 테스트 클래스. |
| `skpro/model_selection/_tuning.py` | `BaseGridSearch` | 확률 회귀기용 그리드서치/무작위 탐색 계열의 공통 기반 클래스. |
| `skpro/model_selection/_tuning.py` | `GridSearchCV` | 확률 회귀 모델의 하이퍼파라미터를 그리드서치로 탐색하는 클래스. |
| `skpro/model_selection/_tuning.py` | `RandomizedSearchCV` | 확률 회귀 모델의 하이퍼파라미터를 무작위 탐색으로 찾는 클래스. |
| `skpro/regression/adapters/ngboost/_ngboost_proba.py` | `NGBoostAdapter` | NGBoost 분포 표현과 skpro BaseDistribution 사이를 변환하는 어댑터. |
| `skpro/regression/adapters/sklearn/_sklearn_proba.py` | `SklearnProbaReg` | 평균·분산 예측 인터페이스를 가진 sklearn 회귀기를 skpro 확률 회귀기로 감싸는 어댑터. |
| `skpro/regression/base/_base.py` | `BaseProbaRegressor` | 확률적 지도회귀(regression) 모델의 기본 클래스. |
| `skpro/regression/base/_delegate.py` | `_DelegatedProbaRegressor` | 래핑한 회귀기로 대부분의 메서드를 위임하는 내부 믹스인. |
| `skpro/regression/base/adapters/_sklearn.py` | `_DelegateWithFittedParamForwarding` | 위임된 sklearn 계열 객체의 fitted attributes를 전달하는 내부 기반 클래스. |
| `skpro/regression/bayesian/_linear_conjugate.py` | `BayesianConjugateLinearRegressor` | 선형 회귀에 대한 공액 사전(conjugate prior) 기반 베이지안 회귀기. |
| `skpro/regression/bayesian/_linear_mcmc.py` | `BayesianLinearRegressor` | MCMC 샘플링으로 사후분포를 추정하는 베이지안 선형 회귀기. |
| `skpro/regression/binned/_sklearn_bin_regressor.py` | `HistBinnedProbaRegressor` | 타깃을 구간(bin)으로 나눠 히스토그램 분포를 학습하는 확률 회귀기. |
| `skpro/regression/bootstrap.py` | `BootstrapRegressor` | 기본 회귀기를 bootstrap 샘플들로 학습해 분포 예측을 만드는 앙상블 확률 회귀기. |
| `skpro/regression/compose/_pipeline.py` | `_Pipeline` | 확률 회귀 파이프라인 조합기의 추상 기반 클래스. |
| `skpro/regression/compose/_pipeline.py` | `Pipeline` | 변환기와 확률 회귀기를 순차로 연결하는 파이프라인. |
| `skpro/regression/compose/_ttr.py` | `TransformedTargetRegressor` | 타깃을 변환한 뒤 확률 회귀를 수행하고 역변환까지 처리하는 메타 회귀기. |
| `skpro/regression/conformal/_mapie_cqr.py` | `MapieConformalizedQuantileRegressor` | MAPIE 기반 conformalized quantile regression 메타 회귀기. |
| `skpro/regression/conformal/_mapie_cross_conformal.py` | `MapieCrossConformalRegressor` | 교차 적합(cross-conformal) 방식으로 예측구간을 보정하는 회귀기. |
| `skpro/regression/conformal/_mapie_split_conformal.py` | `MapieSplitConformalRegressor` | split conformal 방식으로 예측구간을 보정하는 회귀기. |
| `skpro/regression/cyclic_boosting.py` | `CyclicBoosting` | `cyclic-boosting` 라이브러리를 skpro 인터페이스로 감싼 확률 회귀기. |
| `skpro/regression/delta.py` | `DeltaPointRegressor` | 점예측을 델타 분포로 감싸 반환하는 기준선 확률 회귀기. |
| `skpro/regression/dummy.py` | `DummyProbaRegressor` | 입력 특징을 무시하고 단순 규칙으로 예측하는 더미 확률 회귀기. |
| `skpro/regression/enbpi.py` | `EnbpiRegressor` | EnbPI(bootstrap 후 jackknife+) 방식으로 예측구간을 만드는 conformal 회귀기. |
| `skpro/regression/ensemble/_bagging.py` | `BaggingRegressor` | 여러 확률 회귀기를 bagging으로 묶는 앙상블 회귀기. |
| `skpro/regression/ensemble/_ngboost.py` | `NGBoostRegressor` | Natural Gradient Boosting으로 분포 파라미터를 학습하는 확률 회귀기. |
| `skpro/regression/gam/_gam.py` | `GAMRegressor` | `pygam` 기반 generalized additive model 확률 회귀기. |
| `skpro/regression/gp/_sklearn.py` | `GaussianProcess` | `sklearn GaussianProcessRegressor`를 감싼 가우시안 프로세스 회귀기. |
| `skpro/regression/jackknife/_mapie_jackknife.py` | `MapieJackknifeAfterBootstrapRegressor` | MAPIE의 jackknife-after-bootstrap 방식으로 구간을 추정하는 회귀기. |
| `skpro/regression/linear/_glm.py` | `GLMRegressor` | 가우시안 링크를 사용하는 generalized linear model 회귀기. |
| `skpro/regression/linear/_glum.py` | `GlumRegressor` | `glum` 패키지 기반 generalized linear model 확률 회귀기. |
| `skpro/regression/linear/_sklearn.py` | `ARDRegression` | `sklearn`의 ARDRegression을 감싼 확률 회귀기. |
| `skpro/regression/linear/_sklearn.py` | `BayesianRidge` | `sklearn`의 BayesianRidge를 감싼 확률 회귀기. |
| `skpro/regression/linear/_sklearn_poisson.py` | `PoissonRegressor` | `sklearn`의 PoissonRegressor를 감싼 확률 회귀기. |
| `skpro/regression/mapie.py` | `MapieRegressor` | MAPIE 기반 conformity score 예측구간을 제공하는 확률 회귀기. |
| `skpro/regression/multiquantile.py` | `MultipleQuantileRegressor` | 여러 분위수를 동시에 학습·예측하는 회귀기. |
| `skpro/regression/ondil.py` | `OndilOnlineGamlss` | `ondil.online_gamlss.OnlineGamlss`를 감싼 온라인 확률 회귀기. |
| `skpro/regression/online/_dont_refit.py` | `OnlineDontRefit` | 온라인 환경에서 추가 재학습 없이 기존 모델을 유지하는 전략. |
| `skpro/regression/online/_refit.py` | `OnlineRefit` | 새 데이터가 들어올 때마다 전체 데이터를 사용해 다시 학습하는 온라인 전략. |
| `skpro/regression/online/_refit_every.py` | `OnlineRefitEveryN` | 새 데이터 N개가 쌓일 때마다 다시 학습하는 온라인 전략. |
| `skpro/regression/parametric/estimators.py` | `Constant` | 고정 상수를 반환하는 파라미터 추정기. |
| `skpro/regression/parametric/estimators.py` | `Minimum` | 파라미터 추정용 최소값 집계기. |
| `skpro/regression/residual.py` | `ResidualDouble` | 평균 모델과 잔차/분산 모델을 따로 학습해 분포를 구성하는 확률 회귀기. |
| `skpro/regression/tests/test_all_regressors.py` | `TestAllRegressors` | 패키지의 모든 확률 회귀기에 대한 공통 테스트 클래스. |
| `skpro/regression/xgboostlss.py` | `XGBoostLSS` | `xgboostlss` 패키지의 분포 회귀 모델을 감싼 인터페이스. |
| `skpro/survival/adapters/lifelines.py` | `_LifelinesAdapter` | lifelines 생존모형을 skpro 인터페이스에 맞게 감싸는 믹스인 어댑터. |
| `skpro/survival/adapters/sksurv.py` | `_SksurvAdapter` | scikit-survival 생존모형을 skpro 인터페이스에 맞게 감싸는 믹스인 어댑터. |
| `skpro/survival/additive/_aalen_lifelines.py` | `AalenAdditive` | `lifelines` 기반 Aalen additive hazards 생존모형. |
| `skpro/survival/aft/_aft_lifelines_fisk.py` | `AFTFisk` | `lifelines` 기반 Fisk(=log-logistic) AFT 생존모형. |
| `skpro/survival/aft/_aft_lifelines_lognormal.py` | `AFTLogNormal` | `lifelines` 기반 log-normal AFT 생존모형. |
| `skpro/survival/aft/_aft_lifelines_weibull.py` | `AFTWeibull` | `lifelines` 기반 Weibull AFT 생존모형. |
| `skpro/survival/base.py` | `BaseSurvReg` | 생존 회귀 모델의 기본 클래스. |
| `skpro/survival/compose/_reduce_cond_unc.py` | `ConditionUncensored` | 미검열(uncensored) 여부를 조건으로 삼아 확률 회귀로 환원하는 생존 예측 reduction. |
| `skpro/survival/compose/_reduce_uncensored.py` | `FitUncensored` | 미검열 표본만 사용해 확률 회귀로 학습하는 생존 예측 reduction. |
| `skpro/survival/coxph/_coxnet_sksurv.py` | `CoxNet` | elastic net 패널티를 사용하는 Cox proportional hazards 생존모형. |
| `skpro/survival/coxph/_coxph_lifelines.py` | `CoxPHlifelines` | `lifelines` 기반 Cox proportional hazards 생존모형. |
| `skpro/survival/coxph/_coxph_sksurv.py` | `CoxPHSkSurv` | `scikit-survival` 기반 Cox proportional hazards 생존모형. |
| `skpro/survival/coxph/_coxph_statsmodels.py` | `CoxPH` | `statsmodels` 기반 Cox proportional hazards 생존모형. |
| `skpro/survival/ensemble/_grad_boost_sksurv.py` | `SurvGradBoostCompSkSurv` | `scikit-survival`의 component-wise least squares 기반 생존 gradient boosting 모형. |
| `skpro/survival/ensemble/_grad_boost_sksurv.py` | `SurvGradBoostSkSurv` | `scikit-survival`의 proportional hazards loss 기반 gradient boosting 생존모형. |
| `skpro/survival/ensemble/_ngboost_surv.py` | `NGBoostSurvival` | `ngboost`의 NGBSurvival을 skpro 인터페이스에 맞춘 생존모형. |
| `skpro/survival/ensemble/_survforest_sksurv.py` | `SurvivalForestSkSurv` | `scikit-survival` 기반 random survival forest. |
| `skpro/survival/ensemble/_survforest_sksurv.py` | `SurvivalForestXtraSkSurv` | 추가 무작위화를 넣은 `scikit-survival` 기반 survival forest. |
| `skpro/survival/tree/_tree_sksurv.py` | `SurvivalTree` | `scikit-survival` 기반 survival tree. |
| `skpro/tests/_config_test_dummy.py` | `DummySkipped` | 테스트 제외 로직을 검증하기 위한 더미 회귀기. |
| `skpro/tests/scenarios/scenarios.py` | `TestScenario` | 사전 정의된 메서드 실행 시나리오를 재사용하는 테스트 시나리오 클래스. |
| `skpro/tests/scenarios/scenarios_regressor_proba.py` | `_ProbaRegressorTestScenario` | 확률 회귀기 테스트 시나리오의 공통 기반 클래스. |
| `skpro/tests/scenarios/scenarios_regressor_proba.py` | `ProbaRegressorBasic` | 기본적인 확률 회귀기 fit/predict 흐름을 검증하는 테스트 시나리오. |
| `skpro/tests/scenarios/scenarios_regressor_proba.py` | `ProbaRegressorSurvival` | 검열 데이터가 있는 생존 회귀 fit/predict 흐름을 검증하는 테스트 시나리오. |
| `skpro/tests/scenarios/scenarios_regressor_proba.py` | `ProbaRegressorXcolMixIxYnp` | 혼합 컬럼 인덱스와 NumPy 타깃을 사용하는 확률 회귀 테스트 시나리오. |
| `skpro/tests/test_all_estimators.py` | `BaseFixtureGenerator` | 패키지 공통 테스트용 fixture를 생성하는 기반 클래스. |
| `skpro/tests/test_all_estimators.py` | `PackageConfig` | 패키지 전역 estimator 테스트 설정을 담는 구성 클래스. |
| `skpro/tests/test_all_estimators.py` | `TestAllEstimators` | 패키지 내 모든 estimator에 대한 공통 테스트 스위트. |
| `skpro/tests/test_all_estimators.py` | `TestAllObjects` | 패키지 내 모든 객체에 대한 공통 테스트 스위트. |


