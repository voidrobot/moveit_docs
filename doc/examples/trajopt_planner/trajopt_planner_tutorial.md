---
source: https://moveit.picknik.ai/main/doc/examples/trajopt_planner/trajopt_planner_tutorial.html
---

# TrajOpt Planner[](<trajopt_planner_tutorial.md#trajopt-planner> "링크 이동")

참고

TrajOpt 플래너는 2019년 여름 인턴 프로젝트에서 시작한 MoveIt의 알파 기능이며, 추가적인 안정화가 필요합니다. 추가 개발에 관심이 있다면 [hello@picknik.ai](<mailto:hello%40picknik.ai>)로 문의해 주세요.

TrajOpt는 비볼록, 비선형 등식 및 부등식 제약 조건을 완화하고, 선형 근사화 및 볼록화하여 목적 함수를 만드는 순차 볼록 최적화 알고리즘입니다. 이 작업은 [[schulman2013]](<trajopt_planner_tutorial.md#schulman2013>) 및 [원본 구현](<https://github.com/ros-industrial-consortium/trajopt_ros>)을 기반으로 합니다. 순차 볼록 프로그래밍은 간단히 말해 볼록 모델을 사용하고 반복적으로 최소화하는 것을 의미합니다. 다음 비볼록 문제를 고려해 보세요:

[![../../../_images/non_convex.png](../../../_images/non_convex.png) ](<../../../_images/non_convex.png>)

여기서 _f(x)_ 은 다음과 같이 주어진 최소 길이 경로입니다:

[![../../../_images/fx.png](../../../_images/fx.png) ](<../../../_images/fx.png>)

기본 아이디어는 솔루션의 추정값과 해당 솔루션을 신뢰하는 볼록 신뢰 영역을 유지하면서 반복하는 것입니다. 두 가지 핵심 사항은 다음과 같습니다:

  * 신뢰 영역에서 _f(x)_ 및 _g(x)_ 의 볼록 근사화. 근사된 값은 벌금 함수로 변환됩니다.

  * 신뢰 영역에서 _h(x)_ 의 친선 근사화. 근사된 _h(x)_ 는 절대값을 고려하여 벌금 함수로 변환됩니다.




> 다음 그림은 TrajOpt 알고리즘의 작동 방식을 보여줍니다

[![../../../_images/algorithm.png](../../../_images/algorithm.png) ](<../../../_images/algorithm.png>)

볼드 이탤릭 파라미터는 YAML 파일에서 로드된 것들입니다. 장애물 회피, 관절 제한, 관절 공간 또는 카르테시안 공간의 대상 자세와 같은 모든 제약 조건은 벌금 함수로 변환되어 최종 목적 함수를 구성합니다. 가장 안쪽 루프에서는 신뢰 영역 방법으로 순차 제2차 프로그래밍이 사용되며, 상자 신뢰 영역에서 2차 테일러 근사를 계산합니다.

TrajOpt의 중요한 부분 중 하나는 장애물 회피 제약 조건이 어떻게 구성되는지입니다. 이산 경우, 제약 조건은 로봇 링크 자체 또는 장애물과의 부호 거리와 안전 값의 차이입니다. 연속 경우, 부호 거리는 두 웨이포인트의 볼록 껍질과 장애물 사이의 거리입니다.

**참고:** 현재 TrajOpt 구현은 관절 공간에서의 제약 조건만 지원합니다.

## 시작하기[](<trajopt_planner_tutorial.md#getting-started> "링크 이동")

아직 수행하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

[Visualization with MoveIt RViz Plugin](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)의 단계를 따라야 합니다.

## 사전 조건[](<trajopt_planner_tutorial.md#prerequisites> "링크 이동")

TrajOpt을 로봇과 함께 사용하려면 먼저 해당 로봇용 MoveIt 구성 패키지가 있어야 합니다. 예를 들어, 팬더 로봇이 있다면 `panda_moveit_config`라고 합니다. 이는 일반적으로 [MoveIt Setup Assistant](<../setup_assistant/setup_assistant_tutorial.md>)를 사용하여 구성됩니다.

**참고:** 이 튜토리얼에서는 [moveit/panda_moveit_config](<https://github.com/moveit/panda_moveit_config>) 저장소의 `panda_moveit_config`를 사용합니다. 이 저장소에는 trajopt 플래너에 필요한 구성 파일이 포함되어 있습니다.

## 데모 실행하기[](<trajopt_planner_tutorial.md#running-the-demo> "링크 이동")

예제를 실행하려면 먼저 [moveit/panda_moveit_config](<https://github.com/moveit/panda_moveit_config>) 저장소에서 `trajopt`를 플래너로 전달하여 `panda_moveit_config`를 실행해야 합니다.
    
    
    roslaunch panda_moveit_config demo.launch  pipeline:=trajopt
    

그런 다음 [moveit/moveit_tutorials](<https://github.com/moveit/moveit_tutorials>)에서 trajopt 예제를 실행할 수 있습니다.
    
    
    roslaunch moveit_tutorials trajopt_example_launch.launch
    

## TrajOpt 작동 방식[](<trajopt_planner_tutorial.md#how-trajopt-works> "링크 이동")

TrajOpt에서의 움직임 계획 문제는 `ConstructProblem` 함수를 통해 `TrajOptProblem`에 추가된 비용(COST) 및 제약 조건(CNT) 함수들의 집합으로 정의됩니다. 이 함수는 문제 정보(`ProblemInfo`)를 받으며, 이 정보에는 다음과 같은 다양한 유형의 정보가 포함됩니다:

  * **BasicInfo** : 최적화 알고리즘의 일반적인 정보를 보유합니다. (이러한 매개변수는 다음 섹션에서 자세히 조사됩니다): 
    * `n_steps`: 시작부터 목표까지의 단계 수
    * `convex_solver`: 사용할 볼록 솔버
    * `use_time`: 단위 없는 시간 단계를 사용하려면 `false`로 설정합니다. x1-x0이 속도입니다
    * `start_fixed`: 현재 관절 값에 대한 제약 조건을 추가하려면 `true`로 설정합니다

  * **InitInfo** : 최적화 문제를 초기화하는 방법을 정의합니다. 초기화는 현재 상태의 추정 경로를 행렬 형태로 설정하며, 행의 수는 타임스텝 수와 같고, 열의 수는 자유도와 같습니다. 초기화에는 세 가지 유형이 있습니다:

    * _STATIONARY_ : 모든 타임스텝에 대해 현재 상태의 관절 값으로 초기화 행렬이 채워집니다.

    * _JOINT_INTERPOLATED_ : 초기화 행렬은 현재 상태와 사용자가 `data` 멤버에 제공하는 관절 상태 사이를 보간한 경로입니다.

    * _GIVEN_TRAJ_ : 사용자가 `data` 멤버에 전체 경로를 제공합니다.

  * **TermInfo** : `cost_infos` 및 `cnt_infos` 멤버에 의해 전달되는 모든 유형의 COST 및 CNT 함수의 기본 구조입니다. COST 함수는 최소화해야 하는 목표이고, CNT 함수는 반드시 만족해야 하는 제약 조건입니다. 현재 구현에는 `JointPoseTermInfo`, `JointVelTermInfo` (하드코딩됨) 및 `CartPoseTermInfo` (부분적으로 구현됨)가 포함됩니다. 멤버 `_term_type_` 은 추가하는 항의 유형을 결정하며, `TT_COST` 또는 `TT_CNT` 일 수 있습니다. 이는 각각 비용 항 또는 제약 항을 의미합니다. 또한 `TT_USE_TIME` 를 선택하여 시간 매개변수를 사용할 수 있으며, 이 경우 `BasicInfo`의 `_use_time_` 도 `true`로 설정해야 합니다. 이 항의 기타 매개변수(설정이 필요한 것들)는 `trajopt_planning.yaml` 파일에서 로드됩니다. 다음 목록은 이러한 매개변수들을 설명합니다:

    * _coeffs_ : 관절에 대한 가중 계수

    * _targets_ : 제약 조건에서의 관절 값

    * _upper_tols_ : 제약 조건에서의 관절 값 상한

    * _lower_tols_ : 제약 조건에서의 관절 값 하한

    * _first_step_ : 항이 적용되는 첫 번째 단계

    * _last_step_ : 항이 적용되는 마지막 단계




또한, 알고리즘은 `BasicTrustRegionSQP`에 특정한 매개변수가 필요하며, 이러한 매개변수는 `_trajopt_param_` 아래의 YAML 파일에 정의됩니다.

다음 흐름도는 문제 구축 과정을 보여줍니다:

[![../../../_images/trajopt.png](../../../_images/trajopt.png) ](<../../../_images/trajopt.png>)

## TrajOpt 사용 방법[](<trajopt_planner_tutorial.md#how-to-use-trajopt> "링크 이동")

이 섹션에서는 MoveIt의 요청을 TrajOpt 제약 조건으로 변환하는 방법을 설명합니다. 먼저 중요한 점은 TrajOpt에서 시작 상태가 현재 상태와 다를 수 있다는 것입니다. 로봇이 통과해야 하는任何 관절 상태는 목적 함수에 추가되어야 하는 제약 조건입니다. 이 관절 상태는 MoveIt의 `MotionPlanRequest`에서의 시작 상태 또는 계획 장면의 현재 상태에서 받을 수 있습니다. MoveIt에서 TrajOpt의 설계된 아키텍처는 `MotionPlanRequest`의 `_goal_constraints_` 및 `_start_state_`의 모든 제약 조건에 대해 `JointPoseTermInfo`를 생성합니다. 반면에, 사용자가 로봇이 현재 상태에서 시작하기를 원하는 경우 현재 상태도 `JointPoseTermInfo` 로 제약 조건으로 추가할 수 있습니다. 두 개의 목표 제약 조건이 있는 예시는 다음 그림을 참조하세요:

[![../../../_images/req_traj.png](../../../_images/req_traj.png) ](<../../../_images/req_traj.png>)

`_start_fixed_` 매개변수는 현재 상태와 시작 상태 간의 관계를 결정합니다. `true`로 설정되면 알고리즘은 현재 상태에서 시작하도록 경로를 제한하는 제약 조건을 추가합니다. `false`로 설정되면 경로는 요청 시작 상태에서 시작됩니다. 다음 두 GIF는 위의 예시를 보여줍니다. 현재 상태에서 시작하는 경우(왼쪽)와 요청 시작 상태에서 시작하는 경우(오른쪽)의 차이를 주목하세요:

[![../../../_images/start_fixed_true.gif](../../../_images/start_fixed_true.gif>) [![../../../_images/start_fixed_false.gif](../../../_images/start_fixed_false.gif>]

이 매개변수의 사용 사례는 연마와 같은 프로세스를 실행할 때입니다. 여기서는 프로세스 경로에 도달하는 방법이 아니라 실제 프로세스 경로 자체가 중요합니다. 따라서 프로세스 경로를 먼저 계획하고 시작을 자유롭게 하여 가장 최적의 경로를 얻고, 그 다음 현재 위치에서 시작을 고정한 채 프로세스 경로의 시작점까지 계획합니다.

두 가지 다른 중요한 매개변수는 `_first_timestep_` 및 `_last_timestep_`입니다. 이들은 특정 `TermInfo`가 적용되어야 하는 단계입니다. 이 섹션의 예시에서는 요청 시작 상태에서의 제약 조건 하나와 목표 제약 조건 두 개, 그리고 현재 상태 제약 조건이 있습니다. 단계 수(`_num_stpes_`)가 20으로 설정된 경우, 마지막 목표 제약 조건이 적용되는 단계 인덱스는 19입니다. 사용자는 `_start_fixed=true_` 로 생성된 현재 상태 제약 조건의 매개변수를 설정하지 않으며, 이 조건의 타임스텝은 기본적으로 0으로 설정됩니다. 따라서 위의 그림에 각 제약 조건이 적용되는 단계를 추가하면 다음과 같이 변경됩니다:

[![../../../_images/req_traj_steps.png](../../../_images/req_traj_steps.png) ](<../../../_images/req_traj_steps.png>)

위의 제약 조건의 `_term_type_` 은 정확히 해당 상태를 통과하도록 하기 위해 `_TT_CNT_` 로 설정해야 합니다.

참고: RViz의 MotionPlanning 표시를 통해 TrajOpt을 사용하려면 `_start_fixed_` 를 `false` 로 설정해야 합니다.这是因为此时机器人的当前状态通过请求起始状态发送，意味着当前状态和起始状态相同，因此不需要为同一状态添加两个相同的约束。在这种情况下，不要忘记将起始状态约束的 `_first_timestep_` 和 `_last_timestep_` 设置为零。因此，我们上面的示例将变为以下情况：

[![../../../_images/req_traj_start.png](../../../_images/req_traj_start.png) ](<../../../_images/req_traj_start.png>)

새로운 관절 제약 조건이 추가될 때마다 해당 정보를 YAML 파일에 추가해야 합니다. 현재 구현에서는 `JointPoseTermInfo` 로부터 관절 공간 제약 조건만 처리할 수 있습니다. 추가해야 하는 나머지 제약 조건은 `JointAccTermInfo`, `JointJerkTermInfo`, `CartPoseTermInfo`, `TotalTimeTermInfo` 및 `CollisionTermInfo`입니다.

## 참조[](<trajopt_planner_tutorial.md#references> "링크 이동")

[[schulman2013](<trajopt_planner_tutorial.md#id1>)]

Schulman, John & Ho, Jonathan & Lee, Alex & Awwal, Ibrahim & Bradlow, Henry & Abbeel, Pieter. (2013). Finding Locally Optimal, Collision-Free Trajectories with Sequential Convex Optimization. 10.15607/RSS.2013.IX.031.
