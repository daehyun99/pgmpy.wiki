# pgmpy 클래스 목록 정리

기준:
- 저장소: `pgmpy/pgmpy`
- 브랜치: `dev`
- 범위: Python 패키지 디렉토리 `pgmpy/` 아래의 클래스 정의
- 제외: `pgmpy/tests`, 예제/데이터 파일, 그리고 클래스가 없는 모듈

아래 표는 **파일 경로별 클래스**와 그 역할을 정리한 것입니다.

| 경로 | 클래스 | 클래스 설명 |
|---|---|---|
| `pgmpy/base/ADMG.py` | `ADMG` | 방향 간선과 양방향 간선을 함께 갖는 비순환 혼합 그래프(ADMG)를 표현한다. |
| `pgmpy/base/AncestralBase.py` | `AncestralBase` | 조상 그래프 계열(MAG/ADMG 등)의 공통 동작을 제공하는 기본 클래스다. |
| `pgmpy/base/DAG.py` | `DAG` | 베이지안 네트워크와 인과 그래프의 기반이 되는 방향성 비순환 그래프를 표현한다. |
| `pgmpy/base/MAG.py` | `MAG` | 잠재 교란·선택 편향을 다루기 위한 최대 조상 그래프(MAG)를 표현한다. |
| `pgmpy/base/PDAG.py` | `PDAG` | 부분적으로만 방향이 정해진 그래프(PDAG/CPDAG)를 표현한다. |
| `pgmpy/base/SimpleCausalModel.py` | `SimpleCausalModel` | 처치·결과·교란 등 역할 정보가 붙은 단순 인과 DAG를 다루는 편의 클래스다. |
| `pgmpy/base/UndirectedGraph.py` | `UndirectedGraph` | 마르코프 네트워크 등 무방향 그래프 모델의 공통 기반 클래스다. |
| `pgmpy/base/_base.py` | `_CoreGraph` | 여러 종류의 간선 타입을 지원하는 내부 공통 그래프 기반 클래스다. |
| `pgmpy/base/_mixin_roles.py` | `_GraphRolesMixin` | 노드에 exposure/outcome 같은 역할(role) 메타데이터를 부여·조회하는 내부 믹스인이다. |
| `pgmpy/causal_discovery/GES.py` | `GES` | 점수 기반 Greedy Equivalence Search로 인과 구조를 탐색한다. |
| `pgmpy/causal_discovery/HillClimbSearch.py` | `HillClimbSearch` | 국소 연산을 반복하는 힐클라임 방식으로 DAG 구조를 학습한다. |
| `pgmpy/causal_discovery/PC.py` | `PC` | 조건부 독립성 검정으로 그래프를 줄여 가는 PC 알고리즘 구현체다. |
| `pgmpy/causal_discovery/_base.py` | `_BaseCausalDiscovery` | 인과 구조 탐색기들의 공통 인터페이스를 제공하는 내부 기본 클래스다. |
| `pgmpy/causal_discovery/_base.py` | `_ConstraintMixin` | 독립성 검정 기반 탐색기에 필요한 공통 로직을 제공하는 내부 믹스인이다. |
| `pgmpy/causal_discovery/_base.py` | `_ScoreMixin` | 구조 점수 기반 탐색기에 필요한 공통 로직을 제공하는 내부 믹스인이다. |
| `pgmpy/datasets/_base.py` | `_BaseDataset` | pgmpy 데이터셋 래퍼들의 공통 태그·로딩·캐시 동작을 제공하는 기본 클래스다. |
| `pgmpy/datasets/_base.py` | `_CovarianceMixin` | 공분산 행렬로 정의된 데이터셋을 샘플로 복원해 로드하는 내부 믹스인이다. |
| `pgmpy/datasets/_base.py` | `Dataset` | 데이터프레임, 전문가 지식, 정답 그래프, 태그를 함께 담는 데이터셋 컨테이너다. |
| `pgmpy/datasets/abalone.py` | `AbaloneContinuous` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/abalone.py` | `AbaloneMixed` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/adult.py` | `Adult` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/airfoil.py` | `Airfoil` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/algeria.py` | `Algeria` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/angrist_krueger.py` | `AngristKrueger` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/apple_watch_fitbit.py` | `AppleWatchFitbit` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/auto_mpg.py` | `AutoMpg` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/blue_driver.py` | `BlueDriver` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/boston_housing.py` | `BostonHousing` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/cities.py` | `Cities` | 공분산 행렬 기반 공개 데이터셋을 pgmpy Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/college_plans.py` | `CollegePlans` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/contraceptive_method.py` | `ContraceptiveMethod` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/covtype.py` | `CoverType` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/credit_approval.py` | `CreditApproval` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/cystic_fibrosis.py` | `CysticFibrosis` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/depression_coping.py` | `DepressionCoping` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/dropouts.py` | `Dropouts` | 공분산 행렬 기반 공개 데이터셋을 pgmpy Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/dry_bean.py` | `DryBean` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/galton_stature.py` | `GaltonStature` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/goldberg.py` | `Goldberg` | 공분산 행렬 기반 공개 데이터셋을 pgmpy Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/hitters.py` | `Hitters` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/htru2.py` | `HTRU2` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/hungary_chickenpox.py` | `HungaryChickenpox` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/iq_brain.py` | `IQBrainSize` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/lead.py` | `Lead` | 공분산 행렬 기반 공개 데이터셋을 pgmpy Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/myocardial_infarction.py` | `MyocardialInfarction` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/pima_diabetes.py` | `PimaDiabetes` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/pittsburgh_bridges.py` | `PittsburghBridges` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/residential_building.py` | `ResidentialBuilding` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/sachs.py` | `SachsContinuous` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/sachs.py` | `SachsContinuousJittered` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/sachs.py` | `SachsContinuousJitteredLogScale` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/sachs.py` | `SachsContinuousLogScale` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/sachs.py` | `SachsDiscrete` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/sachs.py` | `SachsMixed` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/seoul_bike.py` | `SeoulBike` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/south_german_credit.py` | `SouthGermanCredit` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/spartina.py` | `Spartina` | 공분산 행렬 기반 공개 데이터셋을 pgmpy Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/student_performance.py` | `StudentPerformance` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/superconductivity.py` | `Superconductivity` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/uscrime.py` | `USCrime` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/wine_quality.py` | `WineQualityRed` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/wine_quality.py` | `WineQualityRedWhiteMixed` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/wine_quality.py` | `WineQualityWhite` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/datasets/yacht_hydrodynamics.py` | `YachtHydrodynamics` | 해당 공개 데이터셋을 pgmpy의 통일된 Dataset 인터페이스로 불러오기 위한 래퍼 클래스다. |
| `pgmpy/estimators/BaseConstraintEstimator.py` | `BaseConstraintEstimator` | 제약 기반 구조 학습 알고리즘의 공통 기능을 제공하는 기본 추정기다. |
| `pgmpy/estimators/BayesianEstimator.py` | `BayesianEstimator` | 베이지안 방식으로 BN의 조건부확률표(CPD) 파라미터를 추정한다. |
| `pgmpy/estimators/EM.py` | `ExpectationMaximization` | 잠재변수나 결측이 있는 경우 EM 알고리즘으로 파라미터를 추정한다. |
| `pgmpy/estimators/ExhaustiveSearch.py` | `ExhaustiveSearch` | 가능한 DAG를 전수 탐색해 최적 구조를 찾는다. |
| `pgmpy/estimators/ExpertKnowledge.py` | `ExpertKnowledge` | 금지/필수 간선과 시간 순서 같은 도메인 지식을 담는 컨테이너다. |
| `pgmpy/estimators/GES.py` | `GES` | 구조 학습용 Greedy Equivalence Search 구현체다. |
| `pgmpy/estimators/HillClimbSearch.py` | `HillClimbSearch` | 점수 기반 힐클라임 방식의 구조 학습 추정기다. |
| `pgmpy/estimators/LinearModel.py` | `LinearEstimator` | 선형 회귀 기반 추정을 감싸는 간단한 래퍼다. |
| `pgmpy/estimators/MLE.py` | `MaximumLikelihoodEstimator` | 최대우도 방식으로 베이지안 네트워크 파라미터를 추정한다. |
| `pgmpy/estimators/MirrorDescentEstimator.py` | `MirrorDescentEstimator` | 주어진 마진 분포로부터 무방향 그래프 모형을 추정하는 미러 디센트 추정기다. |
| `pgmpy/estimators/MmhcEstimator.py` | `MmhcEstimator` | Max-Min Hill Climbing 하이브리드 구조 학습 알고리즘이다. |
| `pgmpy/estimators/PC.py` | `PC` | 제약 기반 PC 구조 학습 추정기다. |
| `pgmpy/estimators/SEMEstimator.py` | `SEMEstimator` | 구조방정식모형(SEM)의 모수 추정을 수행한다. |
| `pgmpy/estimators/ScoreCache.py` | `ScoreCache` | 구조 탐색 중 반복 계산되는 국소 점수를 캐시한다. |
| `pgmpy/estimators/StructureScore.py` | `AIC` | 이산 모형용 AIC 구조 점수다. |
| `pgmpy/estimators/StructureScore.py` | `AICCondGauss` | 조건부 가우시안 모형용 AIC 점수다. |
| `pgmpy/estimators/StructureScore.py` | `AICGauss` | 가우시안 베이지안 네트워크용 AIC 점수다. |
| `pgmpy/estimators/StructureScore.py` | `BDeu` | 이산 베이지안 네트워크용 BDeu 구조 점수다. |
| `pgmpy/estimators/StructureScore.py` | `BDs` | 희소 구조를 선호하는 BDs 구조 점수다. |
| `pgmpy/estimators/StructureScore.py` | `BIC` | 이산 모형용 BIC 구조 점수다. |
| `pgmpy/estimators/StructureScore.py` | `BICCondGauss` | 조건부 가우시안 모형용 BIC 점수다. |
| `pgmpy/estimators/StructureScore.py` | `BICGauss` | 가우시안 베이지안 네트워크용 BIC 점수다. |
| `pgmpy/estimators/StructureScore.py` | `K2` | 이산 베이지안 네트워크용 K2 구조 점수다. |
| `pgmpy/estimators/StructureScore.py` | `LogLikeliHood` | 로그우도 기반 구조 점수다. |
| `pgmpy/estimators/StructureScore.py` | `LogLikelihoodCondGauss` | 조건부 가우시안 모형용 로그우도 점수다. |
| `pgmpy/estimators/StructureScore.py` | `LogLikelihoodGauss` | 가우시안 베이지안 네트워크용 로그우도 점수다. |
| `pgmpy/estimators/StructureScore.py` | `StructureScore` | 구조 학습 점수 함수들의 공통 기반 클래스다. |
| `pgmpy/estimators/TreeSearch.py` | `TreeSearch` | 트리/폴리트리 구조 제약하에서 네트워크를 학습한다. |
| `pgmpy/estimators/base.py` | `BaseEstimator` | 추정기 전반의 공통 입력 처리와 통계를 제공하는 기본 클래스다. |
| `pgmpy/estimators/base.py` | `MarginalEstimator` | 주변분포/마진 기반 추정기의 공통 인터페이스를 제공한다. |
| `pgmpy/estimators/base.py` | `ParameterEstimator` | 모수 추정기의 공통 기능을 제공하는 기본 클래스다. |
| `pgmpy/estimators/base.py` | `StructureEstimator` | 구조 추정기의 공통 기능을 제공하는 기본 클래스다. |
| `pgmpy/estimators/expert.py` | `ExpertInLoop` | 사람·오라클·LLM의 피드백을 받아 간선 방향 결정을 보조하는 추정기다. |
| `pgmpy/factors/FactorDict.py` | `FactorDict` | 클리크/변수에 대응되는 factor 집합을 사전처럼 다루는 컨테이너다. |
| `pgmpy/factors/FactorSet.py` | `FactorSet` | 여러 factor의 집합과 곱/나눗셈 연산을 표현하는 컨테이너다. |
| `pgmpy/factors/base.py` | `BaseFactor` | 이산·연속 factor의 공통 인터페이스를 제공하는 기본 클래스다. |
| `pgmpy/factors/continuous/LinearGaussianCPD.py` | `LinearGaussianCPD` | 부모 변수의 선형 결합과 가우시안 잡음으로 정의되는 연속 CPD다. |
| `pgmpy/factors/discrete/CPD.py` | `TabularCPD` | 표 형태의 조건부확률분포(CPD)를 표현한다. |
| `pgmpy/factors/discrete/DiscreteFactor.py` | `DiscreteFactor` | 이산 변수들에 대한 일반 factor/potential을 표현한다. |
| `pgmpy/factors/discrete/JointProbabilityDistribution.py` | `JointProbabilityDistribution` | 이산 변수들의 결합확률분포를 표현한다. |
| `pgmpy/factors/discrete/NoisyOR.py` | `NoisyORCPD` | Noisy-OR 가정을 따르는 이산 CPD를 표현한다. |
| `pgmpy/factors/hybrid/FunctionalCPD.py` | `FunctionalCPD` | 함수(예: Pyro 분포 생성 함수)로 정의되는 유연한 CPD를 표현한다. |
| `pgmpy/identification/adjustment.py` | `Adjustment` | 백도어 조정 집합을 찾고 조정 가능성을 검사한다. |
| `pgmpy/identification/base.py` | `_BaseIdentification` | 인과 식별 메서드들의 공통 인터페이스를 제공하는 내부 기본 클래스다. |
| `pgmpy/identification/frontdoor.py` | `Frontdoor` | 프런트도어 집합을 찾고 프런트도어 기준을 검사한다. |
| `pgmpy/independencies/Independencies.py` | `IndependenceAssertion` | 개별 조건부 독립성 주장 하나를 표현한다. |
| `pgmpy/independencies/Independencies.py` | `Independencies` | 조건부 독립성 주장들의 집합을 표현하고 폐포/함의를 계산한다. |
| `pgmpy/inference/ApproxInference.py` | `ApproxInference` | 샘플링 기반 근사 추론을 수행한다. |
| `pgmpy/inference/CausalInference.py` | `CausalInference` | 조정식 계산과 do-연산 기반 인과 질의를 수행한다. |
| `pgmpy/inference/EliminationOrder.py` | `BaseEliminationOrder` | 변수 제거 순서 휴리스틱의 공통 인터페이스다. |
| `pgmpy/inference/EliminationOrder.py` | `MinFill` | 추가 fill-in 간선 수가 최소가 되도록 제거 순서를 선택한다. |
| `pgmpy/inference/EliminationOrder.py` | `MinNeighbors` | 인접 노드 수가 적은 변수를 우선 제거하는 휴리스틱이다. |
| `pgmpy/inference/EliminationOrder.py` | `MinWeight` | 가중치가 작은 변수를 우선 제거하는 휴리스틱이다. |
| `pgmpy/inference/EliminationOrder.py` | `WeightedMinFill` | 가중 min-fill 기준으로 제거 순서를 선택한다. |
| `pgmpy/inference/ExactInference.py` | `_RecursiveMessageSchedulingQuery` | 메시지 전달 스케줄을 재귀적으로 구성하는 내부 질의 도우미다. |
| `pgmpy/inference/ExactInference.py` | `BeliefPropagation` | 정션트리 기반 belief propagation으로 정확 추론을 수행한다. |
| `pgmpy/inference/ExactInference.py` | `BeliefPropagationWithMessagePassing` | 루프가 없는 factor graph에서 메시지 패싱 방식으로 belief propagation을 수행한다. |
| `pgmpy/inference/ExactInference.py` | `VariableElimination` | 변수 제거 알고리즘으로 정확 추론을 수행한다. |
| `pgmpy/inference/LinearModel.py` | `LinearEstimator` | 선형 모델 기반 인과 효과/조건부 추정을 위한 회귀 래퍼다. |
| `pgmpy/inference/base.py` | `Inference` | 정확·근사 추론기들의 공통 기반 클래스다. |
| `pgmpy/inference/dbn_inference.py` | `DBNInference` | 동적 베이지안 네트워크(DBN)에서 시계열 추론을 수행한다. |
| `pgmpy/inference/mplp.py` | `Cluster` | MPLP 내부에서 클러스터(부분문제)와 메시지를 표현하는 보조 클래스다. |
| `pgmpy/inference/mplp.py` | `Mplp` | MAP 추론을 위한 Max-Product Linear Programming 알고리즘 구현체다. |
| `pgmpy/metrics/_base.py` | `_BaseSupervisedMetric` | 정답 구조가 있는 경우 사용하는 감독형 구조 평가 지표의 내부 기본 클래스다. |
| `pgmpy/metrics/_base.py` | `_BaseUnsupervisedMetric` | 정답 구조 없이 데이터 적합도를 보는 비감독형 평가 지표의 내부 기본 클래스다. |
| `pgmpy/metrics/adjacency_cm.py` | `AdjacencyConfusionMatrix` | 예측 그래프와 정답 그래프의 인접성 기준 혼동행렬을 계산한다. |
| `pgmpy/metrics/correlation_score.py` | `CorrelationScore` | 관측 상관 구조와 모델 구조의 정합성을 점수화한다. |
| `pgmpy/metrics/fisher_c.py` | `FisherC` | 독립성 검정 p-value들을 Fisher의 방법으로 결합한 적합도 지표다. |
| `pgmpy/metrics/implied_cis.py` | `ImpliedCIs` | 그래프가 함의하는 조건부 독립성 목록을 다루고 비교한다. |
| `pgmpy/metrics/orientation_cm.py` | `OrientationConfusionMatrix` | 간선 방향 예측의 정확도를 혼동행렬 형태로 계산한다. |
| `pgmpy/metrics/shd.py` | `SHD` | 두 그래프 사이의 Structural Hamming Distance를 계산한다. |
| `pgmpy/metrics/structure_score.py` | `StructureScore` | 학습된 그래프에 대한 구조 점수를 메트릭 인터페이스로 계산한다. |
| `pgmpy/models/BayesianNetwork.py` | `BayesianNetwork` | 이전 이름과의 호환성을 위한 deprecated 래퍼로, 현재는 DiscreteBayesianNetwork 사용을 안내한다. |
| `pgmpy/models/ClusterGraph.py` | `ClusterGraph` | 클러스터와 세퍼레이터 관계를 표현하는 클러스터 그래프다. |
| `pgmpy/models/DiscreteBayesianNetwork.py` | `DiscreteBayesianNetwork` | 이산 확률변수와 TabularCPD로 구성된 베이지안 네트워크 모델이다. |
| `pgmpy/models/DiscreteMarkovNetwork.py` | `DiscreteMarkovNetwork` | 이산 factor로 정의되는 마르코프 네트워크(무방향 그래프) 모델이다. |
| `pgmpy/models/DynamicBayesianNetwork.py` | `DynamicBayesianNetwork` | 시간축을 따라 전이하는 동적 베이지안 네트워크를 표현한다. |
| `pgmpy/models/DynamicBayesianNetwork.py` | `DynamicNode` | DBN에서 (변수, 시점) 쌍을 나타내는 보조 데이터 클래스다. |
| `pgmpy/models/FactorGraph.py` | `FactorGraph` | 변수 노드와 factor 노드로 이루어진 factor graph를 표현한다. |
| `pgmpy/models/FunctionalBayesianNetwork.py` | `FunctionalBayesianNetwork` | FunctionalCPD를 사용해 임의의 함수형 분포를 담는 베이지안 네트워크다. |
| `pgmpy/models/JunctionTree.py` | `JunctionTree` | 클리크 트리 구조의 정션트리를 표현한다. |
| `pgmpy/models/LinearGaussianBayesianNetwork.py` | `LinearGaussianBayesianNetwork` | 연속 변수와 선형 가우시안 CPD로 구성된 베이지안 네트워크다. |
| `pgmpy/models/MarkovChain.py` | `MarkovChain` | 상태 전이 확률로 정의되는 마르코프 체인을 표현한다. |
| `pgmpy/models/MarkovNetwork.py` | `MarkovNetwork` | 이전 이름과의 호환성을 위한 deprecated 래퍼로, 현재는 DiscreteMarkovNetwork 사용을 안내한다. |
| `pgmpy/models/NaiveBayes.py` | `NaiveBayes` | 하나의 공통 부모를 중심으로 한 나이브 베이즈 구조를 갖는 베이지안 네트워크다. |
| `pgmpy/models/SEM.py` | `SEM` | 그래프 표현과 대수 표현을 아우르는 구조방정식모형의 통합 래퍼다. |
| `pgmpy/models/SEM.py` | `SEMAlg` | 구조방정식모형(SEM)의 RAM 기반 대수 표현을 담당한다. |
| `pgmpy/models/SEM.py` | `SEMGraph` | 구조방정식모형(SEM)의 그래프 표현을 담당한다. |
| `pgmpy/prediction/DoubleMLRegressor.py` | `DoubleMLRegressor` | 교차적합을 사용하는 Double Machine Learning 회귀 기반 인과 예측기다. |
| `pgmpy/prediction/NaiveAdjustmentRegressor.py` | `NaiveAdjustmentRegressor` | 조정변수를 포함한 단순 회귀로 인과 효과를 예측하는 baseline 회귀기다. |
| `pgmpy/prediction/NaiveIVRegressor.py` | `NaiveIVRegressor` | 도구변수를 이용한 2단계 회귀 스타일의 간단한 IV 회귀기다. |
| `pgmpy/prediction/_base.py` | `_BaseCausalPrediction` | 그래프 역할 정보와 회귀기를 활용하는 인과 예측기들의 내부 기본 클래스다. |
| `pgmpy/readwrite/BIF.py` | `BIFReader` | BIF(Bayesian Interchange Format) 파일을 pgmpy 모델로 읽어 들인다. |
| `pgmpy/readwrite/BIF.py` | `BIFWriter` | pgmpy 모델을 BIF 형식으로 저장한다. |
| `pgmpy/readwrite/NET.py` | `NETReader` | HUGIN NET 형식 파일을 pgmpy 모델로 읽어 들인다. |
| `pgmpy/readwrite/NET.py` | `NETWriter` | pgmpy 모델을 HUGIN NET 형식으로 저장한다. |
| `pgmpy/readwrite/PomdpX.py` | `PomdpXReader` | POMDPX 형식 XML을 파싱하는 리더다. |
| `pgmpy/readwrite/UAI.py` | `UAIReader` | UAI 형식의 베이지안/마르코프 모델 파일을 읽어 들인다. |
| `pgmpy/readwrite/UAI.py` | `UAIWriter` | pgmpy 모델을 UAI 형식으로 저장한다. |
| `pgmpy/readwrite/XDSL.py` | `XDSLReader` | GeNIe의 XDSL 형식 파일을 pgmpy 모델로 읽어 들인다. |
| `pgmpy/readwrite/XDSL.py` | `XDSLWriter` | pgmpy 모델을 XDSL 형식으로 저장한다. |
| `pgmpy/readwrite/XMLBIF.py` | `XMLBIFReader` | XMLBIF 형식의 베이지안 네트워크 파일을 읽어 들인다. |
| `pgmpy/readwrite/XMLBIF.py` | `XMLBIFWriter` | pgmpy 모델을 XMLBIF 형식으로 저장한다. |
| `pgmpy/readwrite/XMLBeliefNetwork.py` | `XBNReader` | XML Belief Network(XBN) 형식 파일을 pgmpy 모델로 읽어 들인다. |
| `pgmpy/readwrite/XMLBeliefNetwork.py` | `XBNWriter` | pgmpy 모델을 XBN 형식으로 저장한다. |
| `pgmpy/sampling/Sampling.py` | `BayesianModelSampling` | 전방 샘플링, rejection sampling, likelihood weighting을 제공한다. |
| `pgmpy/sampling/Sampling.py` | `GibbsSampling` | 베이지안/마르코프 네트워크에서 Gibbs sampling을 수행한다. |
| `pgmpy/sampling/base.py` | `BaseGradLogPDF` | 연속 분포의 log-density와 그 기울기를 계산하는 기반 클래스다. |
| `pgmpy/sampling/base.py` | `BaseSimulateHamiltonianDynamics` | 해밀토니안 동역학 시뮬레이션 기반 제안 분포의 공통 틀을 제공한다. |
| `pgmpy/sampling/base.py` | `BayesianModelInference` | 베이지안 네트워크 샘플링에 필요한 확률 테이블 전처리를 제공하는 기본 추론 클래스다. |
| `pgmpy/sampling/base.py` | `GradLogPDFGaussian` | 가우시안 분포에 대한 log-density와 기울기를 계산한다. |
| `pgmpy/sampling/base.py` | `LeapFrog` | 해밀토니안 동역학을 leapfrog 적분으로 시뮬레이션한다. |
| `pgmpy/utils/state_name.py` | `StateNameMixin` | 상태 이름(state name)과 정수 인덱스 사이의 매핑을 관리하는 믹스인이다. |
