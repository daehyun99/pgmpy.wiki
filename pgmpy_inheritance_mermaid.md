# pgmpy 클래스 상속관계 (Mermaid)

기준:
- 저장소: `pgmpy/pgmpy`
- 브랜치: `dev`
- 범위: `pgmpy/` 패키지 내부의 클래스 정의
- 원칙: **직접 상속**만 표시
- 표기: 외부 부모 클래스(`nx.*`, `sklearn.*`, `skbase.*`, `dict`, `object`)도 함께 표시
- 중첩 클래스 표기: `Mplp.Cluster`, `BeliefPropagationWithMessagePassing._RecursiveMessageSchedulingQuery`
- 참고: 이번 정리에는 이전 표에서 빠질 수 있었던 `ModifiedEuler`, `PomdpXWriter`도 포함했다.

아래 Mermaid 블록은 패키지별로 나눠 두었다.

## base

- 범위: `pgmpy/base/*`

```mermaid
graph TD
object["object"] --> GraphRolesMixin["_GraphRolesMixin"]
nxDiGraph["nx.DiGraph"] --> DAG["DAG"]
GraphRolesMixin["_GraphRolesMixin"] --> DAG["DAG"]
nxGraph["nx.Graph"] --> UndirectedGraph["UndirectedGraph"]
nxMultiGraph["nx.MultiGraph"] --> CoreGraph["_CoreGraph"]
GraphRolesMixin["_GraphRolesMixin"] --> CoreGraph["_CoreGraph"]
nxGraph["nx.Graph"] --> AncestralBase["AncestralBase"]
GraphRolesMixin["_GraphRolesMixin"] --> AncestralBase["AncestralBase"]
AncestralBase["AncestralBase"] --> MAG["MAG"]
nxDiGraph["nx.DiGraph"] --> PDAG["PDAG"]
GraphRolesMixin["_GraphRolesMixin"] --> PDAG["PDAG"]
DAG["DAG"] --> SimpleCausalModel["SimpleCausalModel"]
nxMultiDiGraph["nx.MultiDiGraph"] --> ADMG["ADMG"]
GraphRolesMixin["_GraphRolesMixin"] --> ADMG["ADMG"]
```

## models

- 범위: `pgmpy/models/*`

```mermaid
graph TD
object["object"] --> BayesianNetwork["BayesianNetwork"]
UndirectedGraph["UndirectedGraph"] --> ClusterGraph["ClusterGraph"]
DAG["DAG"] --> DiscreteBayesianNetwork["DiscreteBayesianNetwork"]
UndirectedGraph["UndirectedGraph"] --> DiscreteMarkovNetwork["DiscreteMarkovNetwork"]
object["object"] --> DynamicNode["DynamicNode"]
DAG["DAG"] --> DynamicBayesianNetwork["DynamicBayesianNetwork"]
UndirectedGraph["UndirectedGraph"] --> FactorGraph["FactorGraph"]
DiscreteBayesianNetwork["DiscreteBayesianNetwork"] --> FunctionalBayesianNetwork["FunctionalBayesianNetwork"]
ClusterGraph["ClusterGraph"] --> JunctionTree["JunctionTree"]
DAG["DAG"] --> LinearGaussianBayesianNetwork["LinearGaussianBayesianNetwork"]
object["object"] --> MarkovChain["MarkovChain"]
object["object"] --> MarkovNetwork["MarkovNetwork"]
DiscreteBayesianNetwork["DiscreteBayesianNetwork"] --> NaiveBayes["NaiveBayes"]
object["object"] --> SEMGraph["SEMGraph"]
object["object"] --> SEMAlg["SEMAlg"]
SEMGraph["SEMGraph"] --> SEM["SEM"]
```

## factors

- 범위: `pgmpy/factors/*`, `pgmpy/utils/state_name.py`

```mermaid
graph TD
object["object"] --> BaseFactor["BaseFactor"]
dict["dict"] --> FactorDict["FactorDict"]
object["object"] --> FactorSet["FactorSet"]
object["object"] --> StateNameMixin["StateNameMixin"]
BaseFactor["BaseFactor"] --> LinearGaussianCPD["LinearGaussianCPD"]
BaseFactor["BaseFactor"] --> DiscreteFactor["DiscreteFactor"]
StateNameMixin["StateNameMixin"] --> DiscreteFactor["DiscreteFactor"]
DiscreteFactor["DiscreteFactor"] --> TabularCPD["TabularCPD"]
DiscreteFactor["DiscreteFactor"] --> JointProbabilityDistribution["JointProbabilityDistribution"]
TabularCPD["TabularCPD"] --> NoisyORCPD["NoisyORCPD"]
BaseFactor["BaseFactor"] --> FunctionalCPD["FunctionalCPD"]
```

## datasets (base)

- 범위: `pgmpy/datasets/_base.py`

```mermaid
graph TD
object["object"] --> Dataset["Dataset"]
skbaseBaseObject["skbase.base.BaseObject"] --> BaseDataset["_BaseDataset"]
object["object"] --> CovarianceMixin["_CovarianceMixin"]
```

## datasets (wrappers)

- 범위: 개별 공개 데이터셋 래퍼

```mermaid
graph LR
BaseDataset["_BaseDataset"] --> AbaloneContinuous["AbaloneContinuous"]
BaseDataset["_BaseDataset"] --> AbaloneMixed["AbaloneMixed"]
BaseDataset["_BaseDataset"] --> Adult["Adult"]
BaseDataset["_BaseDataset"] --> Airfoil["Airfoil"]
BaseDataset["_BaseDataset"] --> Algeria["Algeria"]
BaseDataset["_BaseDataset"] --> AngristKrueger["AngristKrueger"]
BaseDataset["_BaseDataset"] --> AppleWatchFitbit["AppleWatchFitbit"]
BaseDataset["_BaseDataset"] --> AutoMpg["AutoMpg"]
BaseDataset["_BaseDataset"] --> BlueDriver["BlueDriver"]
BaseDataset["_BaseDataset"] --> BostonHousing["BostonHousing"]
BaseDataset["_BaseDataset"] --> CollegePlans["CollegePlans"]
BaseDataset["_BaseDataset"] --> ContraceptiveMethod["ContraceptiveMethod"]
BaseDataset["_BaseDataset"] --> CoverType["CoverType"]
BaseDataset["_BaseDataset"] --> CreditApproval["CreditApproval"]
BaseDataset["_BaseDataset"] --> CysticFibrosis["CysticFibrosis"]
BaseDataset["_BaseDataset"] --> DepressionCoping["DepressionCoping"]
BaseDataset["_BaseDataset"] --> DryBean["DryBean"]
BaseDataset["_BaseDataset"] --> GaltonStature["GaltonStature"]
BaseDataset["_BaseDataset"] --> Hitters["Hitters"]
BaseDataset["_BaseDataset"] --> HTRU2["HTRU2"]
BaseDataset["_BaseDataset"] --> HungaryChickenpox["HungaryChickenpox"]
BaseDataset["_BaseDataset"] --> IQBrainSize["IQBrainSize"]
BaseDataset["_BaseDataset"] --> MyocardialInfarction["MyocardialInfarction"]
BaseDataset["_BaseDataset"] --> PimaDiabetes["PimaDiabetes"]
BaseDataset["_BaseDataset"] --> PittsburghBridges["PittsburghBridges"]
BaseDataset["_BaseDataset"] --> ResidentialBuilding["ResidentialBuilding"]
BaseDataset["_BaseDataset"] --> SachsContinuous["SachsContinuous"]
BaseDataset["_BaseDataset"] --> SachsContinuousJittered["SachsContinuousJittered"]
BaseDataset["_BaseDataset"] --> SachsContinuousJitteredLogScale["SachsContinuousJitteredLogScale"]
BaseDataset["_BaseDataset"] --> SachsContinuousLogScale["SachsContinuousLogScale"]
BaseDataset["_BaseDataset"] --> SachsDiscrete["SachsDiscrete"]
BaseDataset["_BaseDataset"] --> SachsMixed["SachsMixed"]
BaseDataset["_BaseDataset"] --> SeoulBike["SeoulBike"]
BaseDataset["_BaseDataset"] --> SouthGermanCredit["SouthGermanCredit"]
BaseDataset["_BaseDataset"] --> StudentPerformance["StudentPerformance"]
BaseDataset["_BaseDataset"] --> Superconductivity["Superconductivity"]
BaseDataset["_BaseDataset"] --> USCrime["USCrime"]
BaseDataset["_BaseDataset"] --> WineQualityRed["WineQualityRed"]
BaseDataset["_BaseDataset"] --> WineQualityRedWhiteMixed["WineQualityRedWhiteMixed"]
BaseDataset["_BaseDataset"] --> WineQualityWhite["WineQualityWhite"]
BaseDataset["_BaseDataset"] --> YachtHydrodynamics["YachtHydrodynamics"]
BaseDataset["_BaseDataset"] --> Cities["Cities"]
BaseDataset["_BaseDataset"] --> Dropouts["Dropouts"]
BaseDataset["_BaseDataset"] --> Goldberg["Goldberg"]
BaseDataset["_BaseDataset"] --> Lead["Lead"]
BaseDataset["_BaseDataset"] --> Spartina["Spartina"]
CovarianceMixin["_CovarianceMixin"] --> Cities["Cities"]
CovarianceMixin["_CovarianceMixin"] --> Dropouts["Dropouts"]
CovarianceMixin["_CovarianceMixin"] --> Goldberg["Goldberg"]
CovarianceMixin["_CovarianceMixin"] --> Lead["Lead"]
CovarianceMixin["_CovarianceMixin"] --> Spartina["Spartina"]
```

## estimators

- 범위: `pgmpy/estimators/*`

```mermaid
graph TD
object["object"] --> BaseEstimator["BaseEstimator"]
BaseEstimator["BaseEstimator"] --> ParameterEstimator["ParameterEstimator"]
BaseEstimator["BaseEstimator"] --> StructureEstimator["StructureEstimator"]
BaseEstimator["BaseEstimator"] --> MarginalEstimator["MarginalEstimator"]
StructureEstimator["StructureEstimator"] --> BaseConstraintEstimator["BaseConstraintEstimator"]
ParameterEstimator["ParameterEstimator"] --> BayesianEstimator["BayesianEstimator"]
ParameterEstimator["ParameterEstimator"] --> ExpectationMaximization["ExpectationMaximization"]
StructureEstimator["StructureEstimator"] --> ExhaustiveSearch["ExhaustiveSearch"]
object["object"] --> ExpertKnowledge["ExpertKnowledge"]
StructureEstimator["StructureEstimator"] --> EstimatorsGES["GES"]
StructureEstimator["StructureEstimator"] --> EstimatorsHillClimb["HillClimbSearch"]
object["object"] --> EstimatorsLinearEstimator["LinearEstimator"]
ParameterEstimator["ParameterEstimator"] --> MaximumLikelihoodEstimator["MaximumLikelihoodEstimator"]
MarginalEstimator["MarginalEstimator"] --> MirrorDescentEstimator["MirrorDescentEstimator"]
StructureEstimator["StructureEstimator"] --> MmhcEstimator["MmhcEstimator"]
BaseConstraintEstimator["BaseConstraintEstimator"] --> EstimatorsPC["PC"]
object["object"] --> SEMEstimator["SEMEstimator"]
BaseEstimator["BaseEstimator"] --> StructureScore["StructureScore"]
StructureScore["StructureScore"] --> K2["K2"]
StructureScore["StructureScore"] --> BDeu["BDeu"]
BDeu["BDeu"] --> BDs["BDs"]
StructureScore["StructureScore"] --> LogLikeliHood["LogLikeliHood"]
LogLikeliHood["LogLikeliHood"] --> BIC["BIC"]
LogLikeliHood["LogLikeliHood"] --> AIC["AIC"]
StructureScore["StructureScore"] --> LogLikelihoodGauss["LogLikelihoodGauss"]
LogLikelihoodGauss["LogLikelihoodGauss"] --> BICGauss["BICGauss"]
LogLikelihoodGauss["LogLikelihoodGauss"] --> AICGauss["AICGauss"]
StructureScore["StructureScore"] --> LogLikelihoodCondGauss["LogLikelihoodCondGauss"]
LogLikelihoodCondGauss["LogLikelihoodCondGauss"] --> BICCondGauss["BICCondGauss"]
LogLikelihoodCondGauss["LogLikelihoodCondGauss"] --> AICCondGauss["AICCondGauss"]
StructureScore["StructureScore"] --> ScoreCache["ScoreCache"]
StructureEstimator["StructureEstimator"] --> TreeSearch["TreeSearch"]
StructureEstimator["StructureEstimator"] --> ExpertInLoop["ExpertInLoop"]
```

## causal_discovery

- 범위: `pgmpy/causal_discovery/*`

```mermaid
graph TD
sklearnBaseEstimator["sklearn.base.BaseEstimator"] --> BaseCausalDiscovery["_BaseCausalDiscovery"]
object["object"] --> ConstraintMixin["_ConstraintMixin"]
object["object"] --> ScoreMixin["_ScoreMixin"]
ScoreMixin["_ScoreMixin"] --> CDGES["GES"]
BaseCausalDiscovery["_BaseCausalDiscovery"] --> CDGES["GES"]
ScoreMixin["_ScoreMixin"] --> CDHillClimb["HillClimbSearch"]
BaseCausalDiscovery["_BaseCausalDiscovery"] --> CDHillClimb["HillClimbSearch"]
ConstraintMixin["_ConstraintMixin"] --> CDPC["PC"]
BaseCausalDiscovery["_BaseCausalDiscovery"] --> CDPC["PC"]
```

## identification

- 범위: `pgmpy/identification/*`

```mermaid
graph TD
object["object"] --> BaseIdentification["_BaseIdentification"]
BaseIdentification["_BaseIdentification"] --> Adjustment["Adjustment"]
BaseIdentification["_BaseIdentification"] --> Frontdoor["Frontdoor"]
```

## prediction

- 범위: `pgmpy/prediction/*`

```mermaid
graph TD
skRegressorMixin["sklearn.base.RegressorMixin"] --> BaseCausalPrediction["_BaseCausalPrediction"]
skBaseEstimator["sklearn.base.BaseEstimator"] --> BaseCausalPrediction["_BaseCausalPrediction"]
BaseCausalPrediction["_BaseCausalPrediction"] --> DoubleMLRegressor["DoubleMLRegressor"]
BaseCausalPrediction["_BaseCausalPrediction"] --> NaiveAdjustmentRegressor["NaiveAdjustmentRegressor"]
BaseCausalPrediction["_BaseCausalPrediction"] --> NaiveIVRegressor["NaiveIVRegressor"]
```

## inference

- 범위: `pgmpy/inference/*`

```mermaid
graph TD
object["object"] --> ApproxInference["ApproxInference"]
object["object"] --> CausalInference["CausalInference"]
object["object"] --> BaseEliminationOrder["BaseEliminationOrder"]
BaseEliminationOrder["BaseEliminationOrder"] --> WeightedMinFill["WeightedMinFill"]
BaseEliminationOrder["BaseEliminationOrder"] --> MinNeighbors["MinNeighbors"]
BaseEliminationOrder["BaseEliminationOrder"] --> MinWeight["MinWeight"]
BaseEliminationOrder["BaseEliminationOrder"] --> MinFill["MinFill"]
object["object"] --> Inference["Inference"]
Inference["Inference"] --> VariableElimination["VariableElimination"]
Inference["Inference"] --> BeliefPropagation["BeliefPropagation"]
Inference["Inference"] --> BeliefPropagationMP["BeliefPropagationWithMessagePassing"]
object["object"] --> RecursiveMessageSchedulingQuery["BeliefPropagationWithMessagePassing._RecursiveMessageSchedulingQuery"]
object["object"] --> InferenceLinearEstimator["LinearEstimator"]
Inference["Inference"] --> DBNInference["DBNInference"]
Inference["Inference"] --> Mplp["Mplp"]
object["object"] --> MplpCluster["Mplp.Cluster"]
```

## sampling

- 범위: `pgmpy/sampling/*`

```mermaid
graph TD
Inference["Inference"] --> BayesianModelInference["BayesianModelInference"]
BayesianModelInference["BayesianModelInference"] --> BayesianModelSampling["BayesianModelSampling"]
MarkovChain["MarkovChain"] --> GibbsSampling["GibbsSampling"]
object["object"] --> BaseGradLogPDF["BaseGradLogPDF"]
BaseGradLogPDF["BaseGradLogPDF"] --> GradLogPDFGaussian["GradLogPDFGaussian"]
object["object"] --> BaseSimHamiltonian["BaseSimulateHamiltonianDynamics"]
BaseSimHamiltonian["BaseSimulateHamiltonianDynamics"] --> LeapFrog["LeapFrog"]
BaseSimHamiltonian["BaseSimulateHamiltonianDynamics"] --> ModifiedEuler["ModifiedEuler"]
```

## metrics

- 범위: `pgmpy/metrics/*`

```mermaid
graph TD
skbaseBaseObject["skbase.base.BaseObject"] --> BaseSupervisedMetric["_BaseSupervisedMetric"]
skbaseBaseObject["skbase.base.BaseObject"] --> BaseUnsupervisedMetric["_BaseUnsupervisedMetric"]
BaseSupervisedMetric["_BaseSupervisedMetric"] --> AdjacencyConfusionMatrix["AdjacencyConfusionMatrix"]
BaseUnsupervisedMetric["_BaseUnsupervisedMetric"] --> CorrelationScore["CorrelationScore"]
BaseUnsupervisedMetric["_BaseUnsupervisedMetric"] --> FisherC["FisherC"]
BaseUnsupervisedMetric["_BaseUnsupervisedMetric"] --> ImpliedCIs["ImpliedCIs"]
BaseSupervisedMetric["_BaseSupervisedMetric"] --> OrientationConfusionMatrix["OrientationConfusionMatrix"]
BaseSupervisedMetric["_BaseSupervisedMetric"] --> SHD["SHD"]
BaseUnsupervisedMetric["_BaseUnsupervisedMetric"] --> MetricsStructureScore["StructureScore"]
```

## independencies

- 범위: `pgmpy/independencies/Independencies.py`

```mermaid
graph TD
object["object"] --> Independencies["Independencies"]
object["object"] --> IndependenceAssertion["IndependenceAssertion"]
```

## readwrite

- 범위: `pgmpy/readwrite/*`

```mermaid
graph LR
object["object"] --> BIFReader["BIFReader"]
object["object"] --> BIFWriter["BIFWriter"]
object["object"] --> NETReader["NETReader"]
object["object"] --> NETWriter["NETWriter"]
object["object"] --> PomdpXReader["PomdpXReader"]
object["object"] --> PomdpXWriter["PomdpXWriter"]
object["object"] --> UAIReader["UAIReader"]
object["object"] --> UAIWriter["UAIWriter"]
object["object"] --> XDSLReader["XDSLReader"]
object["object"] --> XDSLWriter["XDSLWriter"]
object["object"] --> XMLBIFReader["XMLBIFReader"]
object["object"] --> XMLBIFWriter["XMLBIFWriter"]
object["object"] --> XBNReader["XBNReader"]
object["object"] --> XBNWriter["XBNWriter"]
```

## utils

- 범위: `pgmpy/utils/state_name.py`

```mermaid
graph TD
object["object"] --> UtilsStateNameMixin["StateNameMixin"]
```

