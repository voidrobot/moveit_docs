---
source: https://moveit.picknik.ai/main/doc/how_to_guides/chomp_planner/chomp_planner_tutorial.html
---

# CHOMP 플래너 사용[](<chomp_planner_tutorial.md#using-chomp-planner> "이Heading에 링크")

[![../../../_images/chomp.png](../../../_images/chomp.png) ](<../../../_images/chomp.png>)

Covariant Hamiltonian Optimization for Motion Planning (CHOMP)는 경사 기반의 궤적 최적화 절차로, 많은 일상적인 움직임 계획 문제를 간단하고 학습 가능하게 만듭니다 (Ratliff et al., 2009c). 대부분의 고차원 움직임 플래너가 궤적 생성을 별도의 계획 및 최적화 단계로 나누는 반면, 이 알고리즘은 공변 경도와 함수적 경도 접근 방식을 최적화 단계에 적용하여 궤적 최적화만을 기반으로 한 움직임 계획 알고리즘을 설계합니다. 실행 불가능한 초기 궤적이 주어지면, CHOMP는 주변 환경에 반응하여 궤적을 충돌에서 빠르게 벗어나게 하면서 동시에 관절 속도 및 가속도와 같은 동적 양을 최적화합니다. 로봇에서 효율적으로 실행할 수 있는 매끄럽고 충돌이 없는 궤적으로 빠르게 수렴합니다. [자세한 내용](<http://www.nathanratliff.com/thesis-research/chomp>)

## 시작하기[](<chomp_planner_tutorial.md#getting-started> "이Heading에 링크")

아직 하지 않았다면, [시작하기](../../tutorials/getting_started/getting_started.md)의 단계를 완료했는지 확인하세요.

또한 [MoveIt RViz 플러그인을 사용한 시각화](../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md)의 단계를 완료했어야 합니다.

## 전제 조건[](<chomp_planner_tutorial.md#prerequisites> "이Heading에 링크")

로봇과 함께 CHOMP를 사용하려면 로봇용 MoveIt 구성 패키지가 있어야 합니다. 예를 들어, Panda 로봇이 있다면 `panda_moveit_config`라고 하며 [여기](<https://github.com/moveit/moveit_resources/tree/ros2/panda_moveit_config/>)에서 찾을 수 있습니다. 이들은 일반적으로 [MoveIt 설정 어시스턴트](../../examples/setup_assistant/setup_assistant_tutorial.md)를 사용하여 구성됩니다.

## 로봇과 함께 CHOMP 사용[](<chomp_planner_tutorial.md#using-chomp-with-your-robot> "이Heading에 링크")

**참고:** [moveit/moveit_resources](<https://github.com/moveit/moveit_resources/tree/ros2>) 저장소의 `panda_moveit_config` 패키지를 사용할 계획이라면, 이 단계들은 이미 수행된 것이며 이 섹션을 건너뛸 수 있습니다. 그렇지 않다면, 로봇용 구성을 추가하려면 다음을 수행해야 합니다.

  1. MoveIt 구성 패키지의 launch 디렉터리에 [chomp_demo.launch.py](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/chomp_planner/launch/chomp_demo.launch.py>) 파일을 생성합니다.

  2. `chomp_demo.launch.py`에서 모든 Panda 참조를 사용자 정의 구성 대신 가리키도록 수정합니다.

  3. MoveIt 구성 패키지의 config 디렉터리에 [chomp_planning.yaml](<https://github.com/moveit/moveit_resources/tree/ros2/panda_moveit_config/config/chomp_planning.yaml>) 파일이 포함되어 있는지 확인합니다.

  4. 좋아하는 편집기로 `chomp_planning.yaml`을 열고 `animate_endeffector_segment: "panda_rightfinger"`을 로봇에 적절한 링크로 변경하십시오. 필요에 맞게 더 적절하다고 생각되는 모든 매개변수를 자유롭게 수정하십시오.




## 데모 실행[](<chomp_planner_tutorial.md#running-the-demo> "이Heading에 링크")

[moveit/moveit_resources](<https://github.com/moveit/moveit_resources/tree/ros2>) 저장소의 `panda_moveit_config`과 `moveit2_tutorials`이 함께 있다면 다음을 실행하여 데모를 실행할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials chomp_demo.launch.py rviz_tutorial:=True
    

참고: 편의를 위해 사용할 수 있는 RViz 구성이 제공되었지만, `rviz_tutorial`을 `False`로 설정하거나 단순히 생략하면 개인 취향에 따라 RViz를 설정할 수 있습니다.

### 장면의 장애물 추가[](<chomp_planner_tutorial.md#adding-obstacles-to-the-scene> "이Heading에 링크")

장면에 장애물을 추가하려면 [이 노드](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/collision_environments/src/collision_scene_example.cpp>)를 사용하여 장애물이 있는 장면을 만들 수 있습니다.

장애물이 있는 환경에서 CHOMP 플래너를 실행하려면 두 번째 셸을 엽니다. 첫 번째 셸(이전 단계의 셸을 닫았다면)에서 RViz를 실행하고 모든 것이 로드될 때까지 기다립니다:
    
    
    ros2 launch moveit2_tutorials chomp_demo.launch.py rviz_tutorial:=True
    

두 번째 셸에서 다음 명령을 실행합니다:
    
    
    ros2 run moveit2_tutorials collision_scene_example
    

다음으로, RViz에서 컨텍스트 탭의 MotionPlanning 패널에서 CHOMP를 선택합니다. 마커를 움직여 엔드 이펙터를 움직여 원하는 시작 및 목표 상태를 설정한 다음, MotionPlanning 패널의 계획 탭 아래에 있는 계획 버튼을 클릭하여 계획을 시작합니다. 플래너는 이제 주어진 시작 위치와 종료 위치 사이에서 실행 가능한 솔루션을 찾으려고 시도합니다.

## CHOMP 매개변수 수정[](<chomp_planner_tutorial.md#modifying-the-parameters-for-chomp> "이Heading에 링크")

CHOMP에는 다음과 같은 최적화 매개변수가 있습니다. 이러한 매개변수는 일반적으로 작업 중인 환경/로봇에 맞게 수정할 수 있으며, 작업 중인 로봇의 config 폴더에 있는 [chomp_planning.yaml](<https://github.com/moveit/moveit_resources/tree/ros2/panda_moveit_config/config/chomp_planning.yaml>) 파일에 일반적으로 존재합니다. 이 파일이 로봇에 없는 경우, 이를 생성하고 원하는 대로 매개변수 값을 설정할 수 있습니다. 다음은 `chomp_planning.yaml` 파일의 매개변수 용도에 대한 몇 가지 통찰을 제공할 수 있습니다:

  * _planning_time_limit_ : 솔루션을 찾기 전에 종료되기 전까지 최적화자가 취할 수 있는 최대 시간.

  * _max_iterations_ : 최적화 과정에서 좋은 솔루션을 찾기 위해 플래너가 취할 수 있는 최대 반복 횟수.

  * _max_iterations_after_collision_free_ : 충돌이 없는 경로를 찾은 후에 수행할 수 있는 최대 반복 횟수.

  * _smoothness_cost_weight_ : CHOMP가 최적화하는 최종 비용 함수에서 부드러움의 가중치.

  * _obstacle_cost_weight_ : CHOMP가 최적화하는 최종 비용에서 장애물에 부여되는 가중치. 예를 들어, 0.0은 장애물을 무시함을 의미하고, 1.0은 강제 제약을 의미합니다.

  * _learning_rate_ : 최적화자가 전체 비용을 줄이며 로컬/전역 최소값을 찾기 위해 사용하는 비율.

  * _smoothness_cost_velocity, smoothness_cost_acceleration, smoothness_cost_jerk_ : 속도, 가속도 및 저크와 관련된 비용과 연결된 변수.

  * _ridge_factor_ : 목적 함수의 총 [2차 비용 행렬](<https://github.com/moveit/moveit2/blob/main/moveit_planners/chomp/chomp_motion_planner/src/chomp_cost.cpp#L62/>)의 대각선에 추가되는 노이즈. 작은 노이즈(예: 0.001)를 추가하면 부드러움의 대가로 CHOMP가 장애물을 피할 수 있습니다.

  * _use_pseudo_inverse_ : `true`일 때 의사 역 계산 활성화.

  * _pseudo_inverse_ridge_factor_ : 의사 역이 활성화된 경우 ridge 요소 설정.

  * _joint_update_limit_ : 로봇 관절의 업데이트 제한.

  * _collision_clearance_ : 충돌을 피하기 위해 장애물로부터 필요한 최소 거리.

  * _collision_threshold_ : 충돌을 피하기 위해 유지해야 하는 비용 임계값.

  * _use_stochastic_descent_ : `true`로 설정될 때 비용 최적화 중 확률적 하강 사용. 확률적 하강에서는 모든 궤적 점 대신 궤적의 무작위 점을 사용합니다. 이는 더 빠르게 수렴을 보장하지만 최악의 경우 더 많은 반복이 필요할 수 있습니다.

  * _enable_failure_recovery_ : `true`일 때, 기본 `chomp_planning.yaml` 파일에 지정된 매개변수로 솔루션이 존재하지 않을 경우, CHOMP가 특정 매개변수를 조정하여 솔루션을 찾으려고 시도합니다.

  * _max_recovery_attempts_ : 첫 번째 시도에서 기본 매개변수로 실패한 후, 다양한 매개변수 세트로 CHOMP를 실행할 수 있는 최대 횟수.

  * _trajectory_initializaiton_method_ : CHOMP에 제공되는 궤적 초기화 유형으로, `quintic-spline`, `linear`, `cubic` 또는 `fillTrajectory`일 수 있습니다. 첫 세 가지 옵션은 시작 및 목표 상태 간 궤적 초기화에 사용되는 보간 방법을 나타냅니다. `fillTrajectory`는 기존 움직임 계획자(OMPL 등)에서 계산된 경로로 궤적을 초기화하는 옵션을 제공합니다.




CHOMP에 대한 매개변수 선택은 계획 환경에 대한 직관이 필요합니다. 예를 들어, 장애물이 없는 환경에서는 CHOMP의 기본 매개변수가 잘 작동하지만, 많은 장애물이 있는 환경에서는 기본 매개변수로 인해 CHOMP가 로컬 최소값에 갇힐 가능성이 높습니다. 매개변수를 조정함으로써 CHOMP가 생성하는 계획의 품질을 향상시킬 수 있습니다.

사용되지 않거나 주석 처리된 일부 매개변수는 다음과 같습니다: _hmc_stochasticity_, _hmc_annealing_factor_, _hmc_discretization_, _use_hamiltonian_montecarlo_, _animate_endeffector_, _animate_endeffector_segment_, _animate_path_, _random_jump_amount_, _add_randomness_.

## CHOMP와 OMPL이 얻은 계획의 차이[](<chomp_planner_tutorial.md#difference-between-plans-obtained-by-chomp-and-ompl> "이Heading에 링크")

최적화 플래너는 비용 함수를 최적화하므로, 때로는 모든 충돌을 피하는 긴, 구불구불한 궤적보다 얇은 장애물을 통과하는 것이 비용이 낮을 수 있습니다. 이 섹션에서는 CHOMP에서 얻은 경로와 OMPL에서 얻은 경로를 구별합니다.

OMPL은 샘플링 기반/랜덤 움직임 계획 알고리용 오픈 소스 라이브러리입니다. 샘플링 기반 알고리즘은 확률적으로 완전합니다: 해결책이 존재하면 결국 찾을 수 있지만, 해결책이 존재하지 않는다는 것을 보고할 수는 없습니다. 이러한 알고리즘은 효율적이며通常해결책을 빠르게 찾습니다. OMPL은 충돌 검사 또는 시각화와 관련된 코드를 포함하지 않으며, 이는 OMPL의 설계자가 특정 충돌 검사기나 시각화 프론트엔드에 얽매이고 싶지 않았기 때문입니다. 라이브러리는 추가 구성 요소를 제공하는 시스템에 쉽게 통합될 수 있도록 설계되었습니다. MoveIt은 OMPL과 직접 통합되어 OMPL의 움직임 플래너를 기본 플래너 세트로 사용합니다. OMPL의 플래너는 추상적입니다: 즉, OMPL에는 로봇의 개념이 없습니다. 대신, MoveIt은 OMPL을 구성하고 로봇 문제를 해결하기 위한 백엔드를 제공합니다.

CHOMP: 대부분의 고차원 움직임 플래너가 궤적 생성을 별도의 계획 및 최적화 단계로 나누는 반면, CHOMP는 공변 경도와 함수적 경도 접근 방식을 최적화 단계에 적용하여 궤적 최적화만을 기반으로 한 움직임 계획 알고리즘을 설계합니다. 실행 불가능한 초기 궤적이 주어지면, CHOMP는 주변 환경에 반응하여 궤적을 충돌에서 빠르게 벗어나게 하면서 동시에 관절 속도 및 가속도와 같은 동적 양을 최적화합니다. 로봇에서 효율적으로 실행할 수 있는 매끄럽고 충돌이 없는 궤적으로 빠르게 수렴합니다. 공변 업데이트 규칙은 CHOMP가 국소적으로 최적인 궤적으로 빠르게 수렴하도록 보장합니다.

장애물이 포함된 장면에서, CHOMP는 종종 _ridge_factor_를 비용 함수에 추가하여(로봇의 동적 양인 가속도, 속도 등에 대해) 부드러운 궤적을 선호하지 않는 경로를 생성합니다. CHOMP는 대부분의 경우 장애물을 피할 수 있지만, 궤적에 대한 잘못된 초기 추측으로 인해 로컬 최소값에 갇혀 실패할 수 있습니다. 이 문제를 완화하기 위해 OMPL을 사용하여 CHOMP의 시드 궤적으로 사용할 수 있는 충돌이 없는 궤적을 생성할 수 있습니다.
