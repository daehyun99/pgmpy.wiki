# skpro 클래스 상속관계 (Mermaid, 전체 버전)

- 추출 기준: `skpro==2.11.0` wheel의 실제 `class ...(...)` 선언을 AST로 파싱해 상속관계를 만들었습니다.

- 범위: `skpro/` 아래의 모든 Python 클래스(테스트 포함)

- 클래스 수: 181개

- 상속 간선 수: 207개

- 표기 규칙: 둥근 노드는 외부 부모 클래스, 네모 노드는 `skpro` 내부 클래스입니다.

## 전체 구조 개요

```mermaid
graph TD
BaseConverter["BaseConverter"]
BaseDatatype["BaseDatatype"]
BaseDistribution["BaseDistribution"]
BaseDistrMetric["BaseDistrMetric"]
BaseEstimator["BaseEstimator"]
BaseExample["BaseExample"]
BaseGridSearch["BaseGridSearch"]
BaseMetaEstimator["BaseMetaEstimator"]
BaseObject["BaseObject"]
BaseProbaMetric["BaseProbaMetric"]
BaseProbaRegressor["BaseProbaRegressor"]
BaseSurvDistrMetric["BaseSurvDistrMetric"]
BaseSurvReg["BaseSurvReg"]
skbase_base_BaseEstimator("skbase.base.BaseEstimator")
skbase_base_BaseMetaEstimator("skbase.base.BaseMetaEstimator")
skbase_base_BaseObject("skbase.base.BaseObject")
_BaseArrayDistribution["_BaseArrayDistribution"]
_BaseTFDistribution["_BaseTFDistribution"]
_CommonTags["_CommonTags"]
_DelegatedDistribution["_DelegatedDistribution"]
_DelegatedProbaRegressor["_DelegatedProbaRegressor"]
_DelegateWithFittedParamForwarding["_DelegateWithFittedParamForwarding"]
_ScipyAdapter["_ScipyAdapter"]
BaseDistribution --> _BaseArrayDistribution
BaseDistribution --> _BaseTFDistribution
BaseDistribution --> _DelegatedDistribution
BaseDistribution --> _ScipyAdapter
BaseDistrMetric --> BaseSurvDistrMetric
BaseEstimator --> BaseProbaRegressor
BaseObject --> BaseConverter
BaseObject --> BaseDatatype
BaseObject --> BaseDistribution
BaseObject --> BaseExample
BaseObject --> BaseProbaMetric
BaseObject --> _BaseArrayDistribution
BaseProbaMetric --> BaseDistrMetric
BaseProbaRegressor --> BaseSurvReg
BaseProbaRegressor --> _DelegatedProbaRegressor
skbase_base_BaseEstimator --> BaseEstimator
skbase_base_BaseMetaEstimator --> BaseMetaEstimator
skbase_base_BaseObject --> BaseObject
_CommonTags --> BaseEstimator
_CommonTags --> BaseMetaEstimator
_CommonTags --> BaseObject
_DelegatedProbaRegressor --> BaseGridSearch
_DelegatedProbaRegressor --> _DelegateWithFittedParamForwarding
```

## base

```mermaid
graph TD
BaseEstimator["BaseEstimator"]
BaseMetaEstimator["BaseMetaEstimator"]
BaseObject["BaseObject"]
skbase_base_BaseEstimator("skbase.base.BaseEstimator")
skbase_base_BaseMetaEstimator("skbase.base.BaseMetaEstimator")
skbase_base_BaseObject("skbase.base.BaseObject")
_CommonTags["_CommonTags"]
skbase_base_BaseEstimator --> BaseEstimator
skbase_base_BaseMetaEstimator --> BaseMetaEstimator
skbase_base_BaseObject --> BaseObject
_CommonTags --> BaseEstimator
_CommonTags --> BaseMetaEstimator
_CommonTags --> BaseObject
```

## datatypes

```mermaid
graph TD
BaseConverter["BaseConverter"]
BaseDatatype["BaseDatatype"]
BaseExample["BaseExample"]
BaseObject["BaseObject"]
BaseTable["BaseTable"]
Numpy1dToNumpy2D["Numpy1dToNumpy2D"]
TableIdentity["TableIdentity"]
TableListOfDict["TableListOfDict"]
TableNp1D["TableNp1D"]
TableNp2D["TableNp2D"]
TablePdDataFrame["TablePdDataFrame"]
TablePdSeries["TablePdSeries"]
TablePolarsEager["TablePolarsEager"]
TablePolarsLazy["TablePolarsLazy"]
_MultivTable["_MultivTable"]
_MultivTableDf["_MultivTableDf"]
_MultivTableListOfDict["_MultivTableListOfDict"]
_MultivTableNumpy1D["_MultivTableNumpy1D"]
_MultivTableNumpy2D["_MultivTableNumpy2D"]
_MultivTablePolarsEager["_MultivTablePolarsEager"]
_MultivTablePolarsLazy["_MultivTablePolarsLazy"]
_MultivTableSeries["_MultivTableSeries"]
_ProbaMulti["_ProbaMulti"]
_ProbaMultiPredInt["_ProbaMultiPredInt"]
_ProbaMultiPredQ["_ProbaMultiPredQ"]
_ProbaUniv["_ProbaUniv"]
_ProbaUnivPredInt["_ProbaUnivPredInt"]
_ProbaUnivPredQ["_ProbaUnivPredQ"]
_UnivTable["_UnivTable"]
_UnivTableDf["_UnivTableDf"]
_UnivTableListOfDict["_UnivTableListOfDict"]
_UnivTableNumpy1D["_UnivTableNumpy1D"]
_UnivTableNumpy2D["_UnivTableNumpy2D"]
_UnivTablePolarsEager["_UnivTablePolarsEager"]
_UnivTablePolarsLazy["_UnivTablePolarsLazy"]
_UnivTableSeries["_UnivTableSeries"]
BaseConverter --> Numpy1dToNumpy2D
BaseConverter --> TableIdentity
BaseDatatype --> BaseTable
BaseExample --> _MultivTable
BaseExample --> _ProbaMulti
BaseExample --> _ProbaUniv
BaseExample --> _UnivTable
BaseObject --> BaseConverter
BaseObject --> BaseDatatype
BaseObject --> BaseExample
BaseTable --> TableListOfDict
BaseTable --> TableNp1D
BaseTable --> TableNp2D
BaseTable --> TablePdDataFrame
BaseTable --> TablePdSeries
BaseTable --> TablePolarsEager
BaseTable --> TablePolarsLazy
_MultivTable --> _MultivTableDf
_MultivTable --> _MultivTableListOfDict
_MultivTable --> _MultivTableNumpy1D
_MultivTable --> _MultivTableNumpy2D
_MultivTable --> _MultivTablePolarsEager
_MultivTable --> _MultivTablePolarsLazy
_MultivTable --> _MultivTableSeries
_ProbaMulti --> _ProbaMultiPredInt
_ProbaMulti --> _ProbaMultiPredQ
_ProbaUniv --> _ProbaUnivPredInt
_ProbaUniv --> _ProbaUnivPredQ
_UnivTable --> _UnivTableDf
_UnivTable --> _UnivTableListOfDict
_UnivTable --> _UnivTableNumpy1D
_UnivTable --> _UnivTableNumpy2D
_UnivTable --> _UnivTablePolarsEager
_UnivTable --> _UnivTablePolarsLazy
_UnivTable --> _UnivTableSeries
```

## distributions

```mermaid
graph TD
Alpha["Alpha"]
BaseDistribution["BaseDistribution"]
BaseObject["BaseObject"]
Beta["Beta"]
Binomial["Binomial"]
ChiSquared["ChiSquared"]
Delta["Delta"]
Empirical["Empirical"]
Erlang["Erlang"]
Exponential["Exponential"]
Fisk["Fisk"]
Gamma["Gamma"]
Geometric["Geometric"]
HalfCauchy["HalfCauchy"]
HalfLogistic["HalfLogistic"]
HalfNormal["HalfNormal"]
Histogram["Histogram"]
Hurdle["Hurdle"]
IID["IID"]
InverseGamma["InverseGamma"]
InverseGaussian["InverseGaussian"]
Laplace["Laplace"]
LeftTruncated["LeftTruncated"]
LogGamma["LogGamma"]
Logistic["Logistic"]
LogLaplace["LogLaplace"]
LogNormal["LogNormal"]
MeanScale["MeanScale"]
Mixture["Mixture"]
NegativeBinomial["NegativeBinomial"]
Normal["Normal"]
Pareto["Pareto"]
Poisson["Poisson"]
QPD_B["QPD_B"]
QPD_Empirical["QPD_Empirical"]
QPD_Johnson["QPD_Johnson"]
QPD_S["QPD_S"]
QPD_U["QPD_U"]
skbase_base_BaseMetaObject("skbase.base.BaseMetaObject")
SkewNormal["SkewNormal"]
TDistribution["TDistribution"]
TransformedDistribution["TransformedDistribution"]
TruncatedDistribution["TruncatedDistribution"]
TruncatedNormal["TruncatedNormal"]
Uniform["Uniform"]
Weibull["Weibull"]
_BaseArrayDistribution["_BaseArrayDistribution"]
_BaseTFDistribution["_BaseTFDistribution"]
_DelegatedDistribution["_DelegatedDistribution"]
_ScipyAdapter["_ScipyAdapter"]
BaseDistribution --> ChiSquared
BaseDistribution --> Delta
BaseDistribution --> Empirical
BaseDistribution --> Hurdle
BaseDistribution --> IID
BaseDistribution --> Laplace
BaseDistribution --> Logistic
BaseDistribution --> LogNormal
BaseDistribution --> MeanScale
BaseDistribution --> Mixture
BaseDistribution --> Normal
BaseDistribution --> Pareto
BaseDistribution --> QPD_B
BaseDistribution --> QPD_S
BaseDistribution --> QPD_U
BaseDistribution --> TDistribution
BaseDistribution --> TransformedDistribution
BaseDistribution --> TruncatedDistribution
BaseDistribution --> Uniform
BaseDistribution --> Weibull
BaseDistribution --> _BaseArrayDistribution
BaseDistribution --> _BaseTFDistribution
BaseDistribution --> _DelegatedDistribution
BaseDistribution --> _ScipyAdapter
BaseObject --> BaseDistribution
BaseObject --> _BaseArrayDistribution
Empirical --> QPD_Empirical
skbase_base_BaseMetaObject --> Mixture
TruncatedDistribution --> LeftTruncated
_BaseArrayDistribution --> Histogram
_DelegatedDistribution --> QPD_Johnson
_ScipyAdapter --> Alpha
_ScipyAdapter --> Beta
_ScipyAdapter --> Binomial
_ScipyAdapter --> Erlang
_ScipyAdapter --> Exponential
_ScipyAdapter --> Fisk
_ScipyAdapter --> Gamma
_ScipyAdapter --> Geometric
_ScipyAdapter --> HalfCauchy
_ScipyAdapter --> HalfLogistic
_ScipyAdapter --> HalfNormal
_ScipyAdapter --> InverseGamma
_ScipyAdapter --> InverseGaussian
_ScipyAdapter --> LogGamma
_ScipyAdapter --> LogLaplace
_ScipyAdapter --> NegativeBinomial
_ScipyAdapter --> Poisson
_ScipyAdapter --> SkewNormal
_ScipyAdapter --> TruncatedNormal
```

## metrics

```mermaid
graph TD
AUCalibration["AUCalibration"]
BaseDistrMetric["BaseDistrMetric"]
BaseObject["BaseObject"]
BaseProbaMetric["BaseProbaMetric"]
BaseSurvDistrMetric["BaseSurvDistrMetric"]
ConcordanceHarrell["ConcordanceHarrell"]
ConstraintViolation["ConstraintViolation"]
CRPS["CRPS"]
EmpiricalCoverage["EmpiricalCoverage"]
IntervalWidth["IntervalWidth"]
LinearizedLogLoss["LinearizedLogLoss"]
LogLoss["LogLoss"]
PinballLoss["PinballLoss"]
SPLL["SPLL"]
SquaredDistrLoss["SquaredDistrLoss"]
BaseDistrMetric --> AUCalibration
BaseDistrMetric --> BaseSurvDistrMetric
BaseDistrMetric --> CRPS
BaseDistrMetric --> LinearizedLogLoss
BaseDistrMetric --> LogLoss
BaseDistrMetric --> SquaredDistrLoss
BaseObject --> BaseProbaMetric
BaseProbaMetric --> BaseDistrMetric
BaseProbaMetric --> ConstraintViolation
BaseProbaMetric --> EmpiricalCoverage
BaseProbaMetric --> IntervalWidth
BaseProbaMetric --> PinballLoss
BaseSurvDistrMetric --> ConcordanceHarrell
BaseSurvDistrMetric --> SPLL
```

## model_selection

```mermaid
graph TD
BaseGridSearch["BaseGridSearch"]
GridSearchCV["GridSearchCV"]
RandomizedSearchCV["RandomizedSearchCV"]
_DelegatedProbaRegressor["_DelegatedProbaRegressor"]
BaseGridSearch --> GridSearchCV
BaseGridSearch --> RandomizedSearchCV
_DelegatedProbaRegressor --> BaseGridSearch
```

## regression

```mermaid
graph TD
ARDRegression["ARDRegression"]
BaggingRegressor["BaggingRegressor"]
BaseEstimator["BaseEstimator"]
BaseMetaEstimator["BaseMetaEstimator"]
BaseProbaRegressor["BaseProbaRegressor"]
BayesianConjugateLinearRegressor["BayesianConjugateLinearRegressor"]
BayesianLinearRegressor["BayesianLinearRegressor"]
BayesianRidge["BayesianRidge"]
BootstrapRegressor["BootstrapRegressor"]
Constant["Constant"]
CyclicBoosting["CyclicBoosting"]
DeltaPointRegressor["DeltaPointRegressor"]
DummyProbaRegressor["DummyProbaRegressor"]
EnbpiRegressor["EnbpiRegressor"]
GAMRegressor["GAMRegressor"]
GaussianProcess["GaussianProcess"]
GLMRegressor["GLMRegressor"]
GlumRegressor["GlumRegressor"]
HistBinnedProbaRegressor["HistBinnedProbaRegressor"]
MapieConformalizedQuantileRegressor["MapieConformalizedQuantileRegressor"]
MapieCrossConformalRegressor["MapieCrossConformalRegressor"]
MapieJackknifeAfterBootstrapRegressor["MapieJackknifeAfterBootstrapRegressor"]
MapieRegressor["MapieRegressor"]
MapieSplitConformalRegressor["MapieSplitConformalRegressor"]
Minimum["Minimum"]
MultipleQuantileRegressor["MultipleQuantileRegressor"]
NGBoostAdapter["NGBoostAdapter"]
NGBoostRegressor["NGBoostRegressor"]
OndilOnlineGamlss["OndilOnlineGamlss"]
OnlineDontRefit["OnlineDontRefit"]
OnlineRefit["OnlineRefit"]
OnlineRefitEveryN["OnlineRefitEveryN"]
Pipeline["Pipeline"]
PoissonRegressor["PoissonRegressor"]
ResidualDouble["ResidualDouble"]
SklearnProbaReg["SklearnProbaReg"]
TransformedTargetRegressor["TransformedTargetRegressor"]
XGBoostLSS["XGBoostLSS"]
_DelegatedProbaRegressor["_DelegatedProbaRegressor"]
_DelegateWithFittedParamForwarding["_DelegateWithFittedParamForwarding"]
_Pipeline["_Pipeline"]
BaseEstimator --> BaseProbaRegressor
BaseEstimator --> Constant
BaseEstimator --> Minimum
BaseMetaEstimator --> _Pipeline
BaseProbaRegressor --> BaggingRegressor
BaseProbaRegressor --> BayesianConjugateLinearRegressor
BaseProbaRegressor --> BayesianLinearRegressor
BaseProbaRegressor --> BootstrapRegressor
BaseProbaRegressor --> CyclicBoosting
BaseProbaRegressor --> DeltaPointRegressor
BaseProbaRegressor --> DummyProbaRegressor
BaseProbaRegressor --> EnbpiRegressor
BaseProbaRegressor --> GAMRegressor
BaseProbaRegressor --> GLMRegressor
BaseProbaRegressor --> GlumRegressor
BaseProbaRegressor --> HistBinnedProbaRegressor
BaseProbaRegressor --> MapieConformalizedQuantileRegressor
BaseProbaRegressor --> MapieCrossConformalRegressor
BaseProbaRegressor --> MapieJackknifeAfterBootstrapRegressor
BaseProbaRegressor --> MapieRegressor
BaseProbaRegressor --> MapieSplitConformalRegressor
BaseProbaRegressor --> MultipleQuantileRegressor
BaseProbaRegressor --> NGBoostRegressor
BaseProbaRegressor --> OndilOnlineGamlss
BaseProbaRegressor --> PoissonRegressor
BaseProbaRegressor --> ResidualDouble
BaseProbaRegressor --> SklearnProbaReg
BaseProbaRegressor --> TransformedTargetRegressor
BaseProbaRegressor --> XGBoostLSS
BaseProbaRegressor --> _DelegatedProbaRegressor
BaseProbaRegressor --> _Pipeline
NGBoostAdapter --> NGBoostRegressor
_DelegatedProbaRegressor --> OnlineDontRefit
_DelegatedProbaRegressor --> OnlineRefit
_DelegatedProbaRegressor --> OnlineRefitEveryN
_DelegatedProbaRegressor --> _DelegateWithFittedParamForwarding
_DelegateWithFittedParamForwarding --> ARDRegression
_DelegateWithFittedParamForwarding --> BayesianRidge
_DelegateWithFittedParamForwarding --> GaussianProcess
_Pipeline --> Pipeline
```

## survival

```mermaid
graph TD
AalenAdditive["AalenAdditive"]
AFTFisk["AFTFisk"]
AFTLogNormal["AFTLogNormal"]
AFTWeibull["AFTWeibull"]
BaseProbaRegressor["BaseProbaRegressor"]
BaseSurvReg["BaseSurvReg"]
ConditionUncensored["ConditionUncensored"]
CoxNet["CoxNet"]
CoxPH["CoxPH"]
CoxPHlifelines["CoxPHlifelines"]
CoxPHSkSurv["CoxPHSkSurv"]
FitUncensored["FitUncensored"]
NGBoostAdapter["NGBoostAdapter"]
NGBoostSurvival["NGBoostSurvival"]
SurvGradBoostCompSkSurv["SurvGradBoostCompSkSurv"]
SurvGradBoostSkSurv["SurvGradBoostSkSurv"]
SurvivalForestSkSurv["SurvivalForestSkSurv"]
SurvivalForestXtraSkSurv["SurvivalForestXtraSkSurv"]
SurvivalTree["SurvivalTree"]
_DelegatedProbaRegressor["_DelegatedProbaRegressor"]
_LifelinesAdapter["_LifelinesAdapter"]
_SksurvAdapter["_SksurvAdapter"]
BaseProbaRegressor --> BaseSurvReg
BaseProbaRegressor --> ConditionUncensored
BaseSurvReg --> AalenAdditive
BaseSurvReg --> AFTFisk
BaseSurvReg --> AFTLogNormal
BaseSurvReg --> AFTWeibull
BaseSurvReg --> CoxNet
BaseSurvReg --> CoxPH
BaseSurvReg --> CoxPHlifelines
BaseSurvReg --> CoxPHSkSurv
BaseSurvReg --> NGBoostSurvival
BaseSurvReg --> SurvGradBoostCompSkSurv
BaseSurvReg --> SurvGradBoostSkSurv
BaseSurvReg --> SurvivalForestSkSurv
BaseSurvReg --> SurvivalForestXtraSkSurv
BaseSurvReg --> SurvivalTree
NGBoostAdapter --> NGBoostSurvival
_DelegatedProbaRegressor --> FitUncensored
_LifelinesAdapter --> AalenAdditive
_LifelinesAdapter --> AFTFisk
_LifelinesAdapter --> AFTLogNormal
_LifelinesAdapter --> AFTWeibull
_LifelinesAdapter --> CoxPHlifelines
_SksurvAdapter --> CoxNet
_SksurvAdapter --> CoxPHSkSurv
_SksurvAdapter --> SurvGradBoostCompSkSurv
_SksurvAdapter --> SurvGradBoostSkSurv
_SksurvAdapter --> SurvivalForestSkSurv
_SksurvAdapter --> SurvivalForestXtraSkSurv
_SksurvAdapter --> SurvivalTree
```

## top-level tests

```mermaid
graph TD
BaseFixtureGenerator["BaseFixtureGenerator"]
BaseObject["BaseObject"]
BaseProbaRegressor["BaseProbaRegressor"]
DummySkipped["DummySkipped"]
PackageConfig["PackageConfig"]
ProbaRegressorBasic["ProbaRegressorBasic"]
ProbaRegressorSurvival["ProbaRegressorSurvival"]
ProbaRegressorXcolMixIxYnp["ProbaRegressorXcolMixIxYnp"]
skbase_testing_BaseFixtureGenerator("skbase.testing.BaseFixtureGenerator")
skbase_testing_QuickTester("skbase.testing.QuickTester")
skbase_testing_TestAllObjects("skbase.testing.TestAllObjects")
TestAllEstimators["TestAllEstimators"]
TestAllObjects["TestAllObjects"]
TestScenario["TestScenario"]
_ProbaRegressorTestScenario["_ProbaRegressorTestScenario"]
BaseFixtureGenerator --> TestAllEstimators
BaseFixtureGenerator --> TestAllObjects
BaseObject --> _ProbaRegressorTestScenario
BaseProbaRegressor --> DummySkipped
PackageConfig --> TestAllEstimators
PackageConfig --> TestAllObjects
skbase_testing_BaseFixtureGenerator --> BaseFixtureGenerator
skbase_testing_QuickTester --> TestAllEstimators
skbase_testing_TestAllObjects --> TestAllObjects
TestScenario --> _ProbaRegressorTestScenario
_ProbaRegressorTestScenario --> ProbaRegressorBasic
_ProbaRegressorTestScenario --> ProbaRegressorSurvival
_ProbaRegressorTestScenario --> ProbaRegressorXcolMixIxYnp
```

## distributions tests

```mermaid
graph TD
BaseDistribution["BaseDistribution"]
BaseFixtureGenerator["BaseFixtureGenerator"]
DistributionFixtureGenerator["DistributionFixtureGenerator"]
PackageConfig["PackageConfig"]
ScipyDistributionFixtureGenerator["ScipyDistributionFixtureGenerator"]
skbase_testing_QuickTester("skbase.testing.QuickTester")
TestAllDistributions["TestAllDistributions"]
TestScipyAdapter["TestScipyAdapter"]
_DistrDefaultMethodTester["_DistrDefaultMethodTester"]
_DistrDefaultMethodTesterOnlySample["_DistrDefaultMethodTesterOnlySample"]
BaseDistribution --> _DistrDefaultMethodTester
BaseDistribution --> _DistrDefaultMethodTesterOnlySample
BaseFixtureGenerator --> DistributionFixtureGenerator
BaseFixtureGenerator --> ScipyDistributionFixtureGenerator
DistributionFixtureGenerator --> TestAllDistributions
PackageConfig --> TestAllDistributions
PackageConfig --> TestScipyAdapter
ScipyDistributionFixtureGenerator --> TestScipyAdapter
skbase_testing_QuickTester --> TestAllDistributions
skbase_testing_QuickTester --> TestScipyAdapter
```

## metrics tests

```mermaid
graph TD
BaseFixtureGenerator["BaseFixtureGenerator"]
PackageConfig["PackageConfig"]
skbase_testing_QuickTester("skbase.testing.QuickTester")
TestAllDistrMetrics["TestAllDistrMetrics"]
BaseFixtureGenerator --> TestAllDistrMetrics
PackageConfig --> TestAllDistrMetrics
skbase_testing_QuickTester --> TestAllDistrMetrics
```

## regression tests

```mermaid
graph TD
BaseFixtureGenerator["BaseFixtureGenerator"]
PackageConfig["PackageConfig"]
skbase_testing_QuickTester("skbase.testing.QuickTester")
TestAllRegressors["TestAllRegressors"]
BaseFixtureGenerator --> TestAllRegressors
PackageConfig --> TestAllRegressors
skbase_testing_QuickTester --> TestAllRegressors
```
