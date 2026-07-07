---
source: https://moveit.picknik.ai/main/doc/how_to_guides/stomp_planner/stomp_planner.html
---

# STOMP Motion Planner[](<stomp_planner.md#stomp-motion-planner> "이 제목으로 링크")

[![../../../_images/stomp.gif](../../../_images/stomp.gif) ](<../../../_images/stomp.gif>)

Stochastic Trajectory Optimization for Motion Planning(STOMP)은 확률적 최적화 프레임워크([Kalakrishnan et al. 2011](<https://www.researchgate.net/publication/221078155_STOMP_Stochastic_trajectory_optimization_for_motion_planning>))입니다. STOMP는 합리적인 계획 시간 내에서 부드럽고 잘 동작하는 충돌 없는 경로를 생성합니다. 이 접근법은 초기(가능하지 않을 수 있는) 참조 경로 주변 공간을 탐색하기 위해 랜덤한 노이즈가 있는 궤적을 생성하여 비용이 낮은 새로운 합성 궤적을 생산합니다. 궤적 비용은 충돌, 웨이포인트 제약 조건 위반, 부드러움 및 제어 특성에 대한 웨이포인트 비용 패널티를 계산하는 문제별 비용 함수에 의해 계산됩니다. 최적화 과정은 반복적으로 실행되어 참조 경로가 점프를 도입하지 않고 지속적으로 개선됩니다.

STOMP는 최적화 알고리즘에 그라디언트 정보가 필요하지 않기 때문에, 도함수 계산을 지원하지 않는 비용 함수(예: 제약 조건 및 모터 토크에 해당하는 비용)를 포함할 수 있습니다. STOMP의 주요 장점은 토크 제한, 에너지 및 도구 제약 조건과 같은 추가 목적 함수를 포함할 수 있다는 점입니다. MoveIt의 계획 플러그인 API를 통해 사용자 정의 비용 함수 전달을 지원하는 것은 현재 조사 중입니다.

## 시작하기[](<stomp_planner.md#getting-started> "이 제목으로 링크")

이미 하지 않았다면, [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

또한 [Visualization with MoveIt RViz Plugin](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)의 단계를 완료했어야 합니다.

## 전제 조건[](<stomp_planner.md#prerequisites> "이 제목으로 링크")

>   1. ROS 2 배포판용 MoveIt `main`의 최근 빌드. STOMP 라이브러리는 지원되는 ROS 2 배포판을 위한 별도의 ROS 패키지로 제공되며 `rosdep`을 통해 설치되어야 합니다.
> 
>   2. STOMP를 로봇과 함께 사용하려면 로봇용 기능적인 MoveIt 구성 패키지로 시작하는 것이 가장 좋습니다. 테스트를 위해서는 이 튜토리얼에서 설명한 것처럼 [moveit/panda_moveit_config](<https://github.com/moveit/panda_moveit_config>)의 판다 로봇으로 시작할 수도 있습니다.
> 
> 

## 로봇과 함께 STOMP 사용하기[](<stomp_planner.md#using-stomp-with-your-robot> "이 제목으로 링크")

**참고:** 이 데모를 [moveit/panda_moveit_config](<https://github.com/moveit/panda_moveit_config>) 저장소의 `panda_moveit_config`를 사용하여 진행 중이라면, 이 단계들은 이미 수행되어 있으며 RViZ에서 STOMP를 테스트하기 위해 데모를 직접 실행할 수 있습니다.

  1. MoveIt 구성 패키지의 config 디렉터리에 [stomp_planning.yaml](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/config/stomp_planning.yaml>) 구성 파일을 단순히 추가합니다. 이 파일은 플러그인 식별자, 계획 파이프라인 어댑터 목록 및 STOMP 계획 매개변수를 포함합니다. 구성 파일은 아래 예시와 같아야 합니다:
         
         planning_plugins:
           - stomp_moveit/StompPlanner
         request_adapters:
           - default_planning_request_adapters/ResolveConstraintFrames
           - default_planning_request_adapters/ValidateWorkspaceBounds
           - default_planning_request_adapters/CheckStartStateBounds
           - default_planning_request_adapters/CheckStartStateCollision
         response_adapters:
           - default_planning_response_adapters/AddTimeOptimalParameterization
           - default_planning_response_adapters/ValidateSolution
           - default_planning_response_adapters/DisplayMotionPath
         
         stomp_moveit:
           num_timesteps: 60
           num_iterations: 40
           num_iterations_after_valid: 0
           num_rollouts: 30
           max_rollouts: 30
           exponentiated_cost_sensitivity: 0.5
           control_cost_weight: 0.1
           delta_t: 0.1
         

  2. MoveIt 구성 런치 문에 “stomp”를 “ompl” 및 다른 플래너 옆에 추가하여 STOMP 계획 파이프라인을 로드하도록 MoveIt을 구성합니다. 예를 들어, [demo.launch.py](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/launch/demo.launch.py#L42>)에서 판다 구성의 예를 찾을 수 있습니다.

## 데모 실행하기[](<stomp_planner.md#running-the-demo> "이 제목으로 링크")

[moveit/moveit_resources](<https://github.com/moveit/moveit_resources>) 저장소의 `panda_moveit_config`가 있다면, 데모 설정을 단순히 실행하여 RViZ에서 STOMP로 계획을 시작할 수 있습니다.
    
    
    ros2 launch moveit_resources_panda_moveit_config demo.launch.py
    

## STOMP 매개변수[](<stomp_planner.md#stomp-parameters> "이 제목으로 링크")

STOMP의 매개변수는 [stomp_planning.yaml](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/config/stomp_planning.yaml>)을 사용하여 구성할 수 있습니다. 모든 매개변수는 [stomp_moveit.yaml](<https://github.com/moveit/moveit2/blob/main/moveit_planners/stomp/res/stomp_moveit.yaml>)에 정의되어 있으며, 이는 [generate_parameter_library](<https://github.com/PickNikRobotics/generate_parameter_library>)의 입력으로 사용됩니다. 해당 파일에서는 기본값 및 허용 범위와 같은 추가 정보를 확인할 수 있습니다:

**최적화 매개변수** :

  * _num_timesteps_ : 궤적에 사용되는 타임스텝 수 - 이 숫자는 궤적 초기화, 계획 및 솔루션 출력 동안 고려되는 웨이포인트 수로 직접 변환됩니다.

  * _num_iterations_ : 최적화 중에 좋은 솔루션을 찾기 위해 플래너가 취할 수 있는 총 반복 횟수입니다.

  * _num_iterations_after_valid_ : 이미 유효한 솔루션을 찾은 후 플래너가 최적화를 계속하는 반복 횟수입니다.

  * _num_rollouts_ : 반복당 생성되는 노이즈 궤적 수입니다.

  * _max_rollouts_ : 어떤 반복에서든 최적화에 고려되는 새로운 및 기존 carry-over 롤아웃의 최대 합산 수입니다.

  * _exponentiated_cost_sensitivity:_ 확률 계산을 위해 사용되는 지수화된 비용을 조정하는 요인입니다. 더 높은 요인은 STOMP가 더 빨리 최적화하고 수렴하도록 만들지만, robust성이 낮아지고 결과가 weniger 반복 가능해지는 단점이 있습니다.

  * _control_cost_weight_ : 총 비용 계산에 적용될 제어 비용의 요인입니다. STOMP는 동등한 웨이포인트 타임스텝을 가정하여 필요한 제곱 가속도의 합을 최소화함으로써 резуль팅 궤적을 부드럽게 만들려고 시도합니다.

  * _delta_t_ : 연속 점 사이의 предполагаемое 시간 변경입니다.

  * _path_marker_topic_ : 경로 시각화를 위한 선택적 경로 시각화를 위해 RViZ가 구독하는 토픽 이름입니다. 설정되지 않은 경우, 경로가 시각화되지 않습니다.

제공된 기본 매개변수로는 대부분의 환경에서 STOMP가 잘 작동해야 합니다. 그러나 더 복잡한 환경에서 STOMP가 잘 작동하도록 타임스텝 수 또는 롤아웃 수를 늘릴 수 있습니다. 이는 STOMP가 종료되도록 허용된 계획 시간을 늘려야 할 수도 있습니다.

## STOMP, CHOMP 및 OMPL이 생성한 계획의 차이점[](<stomp_planner.md#difference-between-plans-obtained-by-stomp-chomp-and-ompl> "이 제목으로 링크")

이 섹션에서는 STOMP, CHOMP 및 OMPL에서 얻은 경로 간의 차이점을 다룹니다. 일부 MoveIt 플래너는 jerkiness(jerky movement)를 가진 궤적을 생성하고 불필요한 로봇 이동을 도입할 수 있습니다. 일반적으로 후처리 smoothing 단계가 필요합니다. 대조적으로, STOMP는 짧은 시간 내에 부드럽고 잘 동작하는 motion 계획을 생성하는 경향이 있으므로, 일부 다른 motion 플래너에서 요구되는 후처리 smoothing 단계가 필요하지 않을 수 있습니다.

CHOMP는 공변 및 함수 그라디언트 접근법을 기반으로 주어진 초기 naive 궤적을 최적화하는 최적화 플래너입니다.

OMPL은 랜덤 샘플링과 그래프 탐색에 주로 의존하는 샘플링 기반 운동 계획 알고리용 오픈 소스 라이브러리입니다. 샘플링 기반 알고리즘은 확률적으로 완전합니다: 해결책이 존재하면 결국 찾을 수 있지만, 해결책이 존재하지 않는 것을 보고할 수는 없습니다. 이러한 알고리즘은 효율적이며 일반적으로 빠르게 해결책을 찾습니다.

다음은 이러한 다양한 접근법의 플래너 품질을 비교한 짧은 개요입니다:

  * **Local Minima 처리** : STOMP는 확률적 특성 덕분에 지역 최소값을 피할 수 있습니다. CHOMP는 지역 최소값에 걸리기 쉬우며 종종 거기에 머무르므로 최적의 솔루션을 찾는 데 실패할 수 있습니다. STOMP 및 CHOMP 논문에 따르면, STOMP는 대부분의 경우에서 더 나은 성능을 보입니다.

  * **계획 시간** : STOMP와 CHOMP의 계획 시간은 비교 가능합니다.尽管 CHOMP가 성공을 달성하기 위해 더 많은 반복이 필요하다는 점에서도 말입니다. 이는 주로 각 STOMP 반복이 여러 번의 궤적 비용 평가를 필요로 하지만, CHOMP 그라디언트 업데이트 규칙보다 더 안정적인 방식으로 더 큰 단계를 만들 수 있기 때문입니다. 솔루션을 최적화하지 않는 OMPL 알고리즘 - 적어도 그 중 일부 - 은 일반적으로 더 빠르며, 어려운 계획 시나리오에서도 경로 길이 또는 부드러움과 같은 품질을 잠재적으로 희생하면서 비교적 덜 시간이 걸릴 수 있습니다.

  * **매개변수 조정** : CHOMP는 성공적인 솔루션을 얻기 위해 STOMP보다 일반적으로 더 많은 매개변수 조정이 필요합니다. OMPL은 많은 매개변수 조정이 필요하지 않으며, 기본 매개변수가 대부분의 상황에서 잘 작동합니다.

  * **장애물 처리** : 장애물이 있는 환경에서 STOMP는 확률적 특성 덕분에 종종 장애물을 성공적으로 피할 수 있습니다. CHOMP는 동적량(예: 가속도, 속도)에 대한 비용 함수에 일부 노이즈(_ridge_factor_)를 추가함으로써 부드러운 궤적을 선호하지 않는 경로를 생성합니다. OMPL도 장애물 존재 하에서 충돌 없는 부드러운 경로를 생성합니다.



