---
source: https://moveit.picknik.ai/main/doc/examples/ompl_interface/ompl_interface_tutorial.html
---

# OMPL 플래너[](<ompl_interface_tutorial.md#ompl-planner> "Link to this heading")

Open Motion Planning Library는 최첨단 샘플링 기반 모션 계획 알고리즘의 강력한 모음이며, MoveIt의 기본 플래너입니다. 자세한 정보는 [프로젝트 웹페이지](<http://ompl.kavrakilab.org/>)를 참조하세요.

## OMPL 설정[](<ompl_interface_tutorial.md#ompl-settings> "Link to this heading")

여기서는 OMPL에 중요한 구성 설정을 검토합니다. 이러한 설정은 일반적으로 로봇의 `moveit_config` 패키지에 위치한 `ompl_planning.yaml` 파일에서 찾을 수 있습니다.

### 최장 유효 세그먼트 분수[](<ompl_interface_tutorial.md#longest-valid-segment-fraction> "Link to this heading")

`longest_valid_segment_fraction`은 충돌 검사에 사용되는 로봇 움직임의 이산화를 정의하며, OMPL 기반 솔루션의 성능과 신뢰도에 큰 영향을 미칩니다. 여기서 `motion`은 그래프에서 두 노드 사이의 간선으로 생각할 수 있으며, 노드는 경로상의 웨이포인트입니다. OMPL의 기본 움직임 충돌 검사기는 단순히 간선을 여러 하위 상태로 이산화하여 충돌 검사를 수행합니다. 현재 OMPL/MoveIt에서는 연속 충돌 검사가 제공되지 않지만, 이는 현재 [논의](<https://github.com/moveit/moveit/issues/29>) 중인 영역입니다.

구체적으로, `longest_valid_segment_fraction`은 로봇이 현재 충돌 중이 아니라고 가정할 때, 로봇이 충돌 없이 이동할 수 있다고 가정하는 로봇 상태 공간의 분수입니다. 예를 들어, `longest_valid_segment_fraction = 0.01`이라면, 두 노드 사이의 간선이 상태 공간의 1/100 미만이라면, 그 간선을 따라 하위 상태를 명시적으로 확인할 필요 없이 두 노드만 연결해서 확인한다고 가정한다는 뜻입니다.

`ompl_planning.yaml` 파일의 `longest_valid_segment_fraction` 매개변수 외에도, [다이나믹 리코너피그레이션 파일](<https://github.com/moveit/moveit/blob/master/moveit_planners/ompl/ompl_interface/cfg/OMPLDynamicReconfigure.cfg#L9>)에 있는 `maximum_waypoint_distance`도 마찬가지 방식으로 로봇 움직임의 이산화를 정의하지만, 이는 상태 공간의 분수가 아닌 절대 단위로 정의됩니다. 예를 들어, `maximum_waypoint_distance = 0.1`이라면, 상태 공간 거리에서 간선이 0.1보다 짧다면, 그 간선을 따라 하위 상태를 명시적으로 확인하지 않는다는 의미입니다.

`longest_valid_segment_fraction`과 `maximum_waypoint_distance`가 모두 설정되어 있다면, 주어진 간선에 대해 충돌 검사를 위한 상태를 가장 많이 생성하는(가장 보수적인 이산화를 만드는) 변수가 선택됩니다.

`longest_valid_segment_fraction`(또는 `maximum_waypoint_distance`)을 너무 낮게 설정하면 충돌 검사 및 모션 계획이 매우 느려집니다. 너무 높게 설정하면 작은 또는 좁은 객체 주변에서 충돌이 놓칠 수 있습니다. 또한, 충돌 검사 해상도가 높으면 경로 스무더가 잘못된 경로를 "잡아" 그것 주위를 샘플링하여 수정하려고 시도하지만 불완전하게 수행하기 때문에 이해할 수 없는 동작을 출력할 수 있습니다.

이 파라미터가 MoveIt 튜토리얼 예시 두 개에 미치는 영향에 대한 빠른 분석은 [여기](<https://github.com/moveit/moveit/pull/337>)에서 문서화되어 있습니다.

### 프로젝션 평가기[](<ompl_interface_tutorial.md#projection-evaluator> "Link to this heading")

`projection_evaluator`는 구성 공간의 커버리지를 근사하기 위해 조인트 또는 링크 목록을 입력으로 받을 수 있습니다. 이 설정은 KPIECE, BKPIECE, LBKPIECE, PDST와 같은 플래너에서 사용됩니다. 자세한 내용은 해당 논문을 참조하세요.

### 조인트 공간에서 계획 강제[](<ompl_interface_tutorial.md#enforce-planning-in-joint-space> "Link to this heading")

계획 문제에 따라 MoveIt은 문제 표현을 위해 `joint space`와 `cartesian space` 사이에서 선택합니다. 그룹 파라미터 `enforce_joint_model_state_space`를 설정하면 모든 계획에 `joint space` 사용을 강제합니다.

기본적으로 방향 경로 제약이 있는 계획 요청은 IK를 생성 샘플러로 호출하기 위해 `cartesian space`에서 샘플링됩니다.

`joint space`를 강제하면 계획 프로세스는 유효한 요청을 찾기 위해 거부 샘플링을 사용하게 됩니다. 이로 인해 계획 시간이 considérablement 증가할 수 있음을 주의하세요.

### 기타 설정[](<ompl_interface_tutorial.md#other-settings> "Link to this heading")

사용 중인 플래너에 따라 튜닝/매개변수 스위핑을 위한 기타 설정이 제공됩니다. 이러한 설정의 기본값은 MoveIt Setup Assistant에서 자동 생성되어 `ompl_planning.yaml` 파일에 나열되며, 사용자는 이를 조정하는 것이 권장됩니다.

## 속도와 최적성의 trade-off[](<ompl_interface_tutorial.md#trade-offs-in-speed-and-optimality> "Link to this heading")

OMPL의 많은 플래너(기본 플래너 포함)는 경로 품질보다 해결 경로를 찾는 속도를 선호합니다. 실행 가능한 경로는 후처리 단계에서 부드럽게 하고 단축하여 최적에 가까운 경로를 얻습니다. 그러나 OMPL의 알고리즘이 확률적이므로 전역 최적이 보장되지 않거나 매번 동일한 해가 나오지 않을 수 있습니다. 다른 라이브러리인 Search Based Planning Library(SBPL)는 동일한 환경, 시작, 목표가 주어지면 항상 동일한 경로를 제공하는 결정적 결과를 제공합니다. SBPL은 A*-기반이므로 선택한 해상도까지 최적 결과를 제공합니다. 그러나 SBPL에는 상태 공간 격자를 적절한 해상도로 정의하는 difficoltà(예: 관절 각도나 엔드 이펙터 포즈의 좋은 이산화를 어떻게 정의하는가?)와 특수 휴리스틱 튜닝과 같은 단점도 있습니다.

OMPL에는 _이론적 최적성 보장_ 을 제공할 수 있는 플래너가 여러 개 있지만, 대부분 점근적입니다: 최적 해에 수렴하지만 수렴 속도가 느릴 수 있습니다. 이러한 플래너에서 사용하는 최적화 목표는 일반적으로 경로 길이 최소화이지만, 다른 최적화 목표도 사용할 수 있습니다.

### OMPL 최적화 목표[](<ompl_interface_tutorial.md#ompl-optimization-objectives> "Link to this heading")

OMPL 계획 라이브러리의 일부 플래너는 지정된 최적화 목표에 대해 최적화할 수 있습니다. 이 튜토리얼에서는 이러한 목표를 구성하기 위한 단계를 설명합니다. 현재 MoveIt에 노출된 점근적(근접-)최적 플래너는 다음과 같습니다:

  * RRT*

  * PRM*

  * LazyPRM*

  * BFMT

  * FMT

  * Lower Bound Tree RRT (LBTRRT)

  * SPARS

  * SPARS2

  * Transition-based RRT (T-RRT)




OMPL은 AnytimePathShortening이라는 메타 최적화 알고리즘도 제공합니다. 이 알고리즘은 여러 플래너를 병렬로 실행하면서 경로 단축 및 경로 하이브리다이징을 교차시켜 수행합니다. 경로 단축과 경로 하이브리다이징은 솔루션 경로를 지역적으로 최적화하는 두 가지 기술입니다. _증명된 최적_ 은 아니지만, 실무에서 근접 최적 솔루션 경로를 얻는 효과적인 전략인 경우가 많습니다.

MoveIt에서 아직 노출되지 않은 OMPL의 다른 최적 플래너는 다음과 같습니다:

  * RRT#

  * RRTX

  * Informed RRT*

  * Batch Informed Trees (BIT*)

  * Sparse Stable RRT

  * CForest




그리고 다음과 같은 최적화 목표를 사용할 수 있습니다:

  * PathLengthOptimizationObjective (기본값)

  * MechanicalWorkOptimizationObjective

  * MaximizeMinClearanceObjective

  * StateCostIntegralObjective

  * MinimaxObjective




이러한 최적화 목표의 구성은 `_ompl_planning.yaml_`에서 수행할 수 있습니다. **optimization_objective** 라는 이름의 파라미터가 구성 파라미터로 추가됩니다. 이 파라미터의 값은 선택된 최적화 목표의 이름으로 설정됩니다. 예를 들어, RRTstar가 _MaximizeMinClearanceObjective_ 를 사용하도록 구성하려면, ompl_planning.yaml의 플래너 항목은 다음과 같이 보일 것입니다:
    
    
    RRTstarkConfigDefault:
        type: geometric::RRTstar
        optimization_objective: MaximizeMinClearanceObjective
        range: 0.0
        goal_bias: 0.05
        delay_collision_checking: 1
    

다른 최적화 목표는 프로그래밍 방식으로 정의할 수 있습니다. OMPL 최적 플래너에 대한 자세한 내용은 [OMPL - 최적 계획 문서](<http://ompl.kavrakilab.org/optimalPlanning.html>)를 참조하세요.

### OMPL 플래너 종료 조건[](<ompl_interface_tutorial.md#ompl-planner-termination-conditions> "Link to this heading")

OMPL의 플래너는 일반적으로 주어진 시간 제한을 초과하면 종료됩니다. 그러나 `ompl_planning.yaml`의 플래너 구성에서 `termination_condition` 파라미터를 통해 추가 플래너 종료 조건을 지정할 수 있습니다. 가능한 값은 다음과 같습니다:

  * `Iteration[num]`: `num` 반복 후 종료됩니다. 여기서 `num`은 양의 정수로 대체되어야 합니다.

  * `CostConvergence[solutionsWindow,epsilon]`: 최적화 목표로 지정된 비용(비용)이 수렴했을 때 종료됩니다. 파라미터 `solutionsWindow`는 플래너가 수렴했는지 판단하기 위해 사용할 솔루션의 최소 수를 지정합니다. 파라미터 `epsilon`은 수렴을 판단하는 임계값으로, 0에 가까운 양수여야 합니다. 더 나은 새로운 솔루션이 발견된 후 누적 이동 평균이 epsilon의 상대 분수만큼 변하지 않으면 수렴에 도달한 것으로 간주됩니다. _이 종료 조건은 OMPL 1.5.0 이상에서만 사용할 수 있습니다._

  * `ExactSolution`: 정확한 솔루션이 발견되거나 타임아웃이 발생하면 즉시 종료됩니다. 이는 anytime/최적화 플래너의 동작을 수정하여 첫 번째 실행 가능한 솔루션을 발견했을 때 종료하도록 합니다.




모든 경우에서, 플래너는 사용자 지정 종료 조건이 충족되거나 MotionPlanRequest 메시지의 `allowed_planning_time`에 도달할 때 중 먼저 발생하는 쪽에 따라 종료됩니다.

예를 들어, RRTstar가 수렴 시 종료되도록 지정하려면 다음과 같은 설정을 사용할 수 있습니다:
    
    
    RRTstarkConfigDefault:
        type: geometric::RRTstar
        termination_condition: CostConvergence[10,.1]
        range: 0.0
        goal_bias: 0.05
        delay_collision_checking: 1
    

참고: 최적화 목표가 지정되지 않았기 때문에 기본값인 PathLengthOptimizationObjective가 사용됩니다.

### 후처리 스무딩[](<ompl_interface_tutorial.md#post-processing-smoothing> "Link to this heading")

스무딩이 간접 경로를 줄이는 데 도움이 될 수 있는 정도에는 한계가 있음을 참고하세요. 또한 여기서 논의하는 스무딩은 기하학적(운동학적) 기반 스무딩만 해당됩니다. 속도/가속도/저크 스무딩은 다른 곳에서 처리되며, [시간 매개변수화](<../time_parameterization/time_parameterization_tutorial.md>)를 참조하세요.

초기 계획이 발견된 후 `allowed_planning_time`이 소진되기 전까지 남은 시간을 늘려서 MoveIt이 스무딩에 소비하는 시간을 조정할 수 있습니다. MoveIt은 또한 경로 하이브리다이징을 수행하여 N개의 다른 계획 실행에서 가장 좋은 부분을 결합합니다. 따라서 `num_planning_attempts`도 품질에 영향을 미칩니다.

현재 MoveIt의 상위 수준에서는 노출되지 않지만(TODO), `model_based_planning_context.cpp`에서 간소화 기간을 0(무제한)으로 설정하면 더 많은 스무딩을 달성할 수 있습니다. 이렇게 하면 OMPL의 `simplifyMax()` 함수가 활성화됩니다.

내부 OMPL 스무더 외에도, 최근에는 STOMP/CHOMP를 사용한 후처리 시도가 이루어졌습니다. 관련 내용은 [이 블로그 게시물](<http://moveit.ros.org/moveit!/ros/2018/10/25/gsoc-motion-planning-support.html>)을 참조하세요.

## 영구 로드맵[](<ompl_interface_tutorial.md#persistent-roadmaps> "Link to this heading")

기본적으로 계획 알고리즘은 각 모션 계획 요청마다 처음부터 시작합니다. 그러나 환경을 로드맵으로 구축하는 특정 플래너의 경우, 계획 장면이 정적이고 변경이 적다면 이전 요청의 로드맵을 재사용하는 것이 유리할 수 있습니다. 다음 계획 구성을 고려해 보세요:
    
    
    PersistentLazyPRMstar: # use this with a representative environment to create a roadmap
        type: geometric::LazyPRMstar
        multi_query_planning_enabled: 1
        store_planner_data: 1
        load_planner_data: 0
        planner_data_path: /tmp/roadmap.graph
    PersistentLazyPRM: # use this to load a previously created roadmap
        type: geometric::LazyPRM
        multi_query_planning_enabled: 1
        store_planner_data: 0
        load_planner_data: 1
        planner_data_path: /tmp/roadmap.graph
    SemiPersistentLazyPRMstar: # reuses roadmap during lifetime of node but doesn't save/load roadmap to/from disk
        type: geometric::LazyPRMstar
        multi_query_planning_enabled: 1
        store_planner_data: 0
        load_planner_data: 0
    SemiPersistentLazyPRM: # reuses roadmap during lifetime of node but doesn't save/load roadmap to/from disk
        type: geometric::LazyPRM
        multi_query_planning_enabled: 1
        store_planner_data: 0
        load_planner_data: 0
    

첫 번째 플래너 구성인 `PersistentLazyPRMstar`는 샘플된 로봇 구성 간에 점근적으로 최적 경로를 가진 로드맵을 LazyPRM*로 계속 확장합니다. 플래너 인스턴스가 소멸될 때, 로드맵을 디스크에 저장합니다. `PersistentLazyPRM` 구성은 유사하지만, 디스크에서 로드맵을 _로드_ 하고 소멸 시에는 _저장하지_ 않습니다. `SemiPersistent` 플래너 구성은 로드맵을 디스크에 저장/로드하지 않지만, 각 모션 계획 요청 시 로드맵을 확장하여 유지합니다(기본 동작인 계획 전에 로드맵을 지우는 것과는 대조적입니다). 지속 계획 기능을 지원하는 플래너는 PRM, PRM*, LazyPRM, LazyPRM* 네 가지이며, 중요한 차이는 lazy 버전이 로드맵에서 유효 경로를 찾을 때 필요에 따라 노드와 에지의 유효성을 재검증한다는 점입니다. 비 lazy 버전은 현재 환경에 대해 로드맵이 여전히 유효한지 확인하지 않습니다. 즉, 비 lazy 버전은 정적 환경에, lazy 버전은 작은 변화가 있는 환경에 사용하고, 환경이 크게 변할 경우 비 지속 플래너를 사용하는 것이 좋습니다.

초기에 로드맵을 생성하고 저장하려면 점근적으로 최적인 플래너인 `PersistentLazyPRMstar` 또는 `PersistentPRMstar`을 사용하는 것이 적합합니다. 로드맵이 생성된 후에는 `PersistentLazyPRM` 또는 `PersistentPRM`을 향후 계획 시도에 사용하는 것이 일반적입니다. 이들은 `star` 변형보다 일반적으로 더 빠르게 계획하며, 캐시된 로드맵에서 시작하기 때문에 계획이 최적에 가까운 상태를 유지할 수 있습니다. 그러나 이 순서는 필수가 아닙니다.

_Note that saving and loading roadmaps is only available in OMPL 1.5.0 and newer._ -> _로드맵 저장 및 로드는 OMPL 1.5.0 이상에서만 사용할 수 있습니다._
