---
source: https://moveit.picknik.ai/main/doc/examples/time_parameterization/time_parameterization_tutorial.html
---

# 시간 매개변수화[](<time_parameterization_tutorial.md#time-parameterization> "이 제목으로 링크")

MoveIt은 현재 주로 _운동학_ 동작 계획 프레임워크입니다. 즉, 속도나 가속도는 고려하지 않고 관절 또는 엔드 이펙터 위치에 대한 계획을 수행합니다. 그러나 MoveIt은 후처리를 활용하여 속도와 가속도 값으로 운동학적 궤적을 시간 매개변수화합니다. 아래에서는 MoveIt의 이 부분에 관련된 설정과 구성 요소를 설명합니다.

## 속도 제어[](<time_parameterization_tutorial.md#speed-control> "이 제목으로 링크")

### 파일에서[](<time_parameterization_tutorial.md#from-file> "이 제목으로 링크")

기본적으로 MoveIt은 관절 궤적의 관절 속도 및 가속도 한계를 로봇의 URDF 또는 `joint_limits.yaml`에서 허용되는 기본 값으로 설정합니다. `joint_limits.yaml`은 설정 어시스턴트에서 생성되며 초기에는 URDF 내의 값과 정확히 일치하는 복사본입니다. 사용자는 특수한 제약 조건이 필요한 경우 해당 값을 원래 URDF 값보다 작게 수정할 수 있습니다. 특정 관절 속성은 `max_position, min_position, max_velocity, max_acceleration, max_jerk` 키를 사용하여 변경할 수 있습니다. 관절 한계는 `has_velocity_limits, has_acceleration_limits, has_jerk_limits` 키를 사용하여 켜거나 끌 수 있습니다.

### 런타임 중[](<time_parameterization_tutorial.md#during-runtime> "이 제목으로 링크")

매개변수화된 운동학적 궤적의 속도는 런타임 중 구성 값에 설정된 최대 속도 및 가속도의 비율로 0-1 사이의 값으로 수정할 수도 있습니다. 이동 계획 단위로 속도를 변경하려면 [MotionPlanRequest.msg](<http://docs.ros.org/noetic/api//moveit_msgs/html/msg/MotionPlanRequest.html>)에 설명된 대로 두 배율 요소를 설정할 수 있습니다. 두 요소를 설정하기 위한 스핀박스는 [MoveIt MotionPlanning RViz 플러그인](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)에서도 사용할 수 있습니다.

## 시간 매개변수화 알고리즘[](<time_parameterization_tutorial.md#time-parameterization-algorithms> "이 제목으로 링크")

MoveIt은 운동학적 궤적에 타임스탬프와 속도/가속도 값을 추가하는 후처리를 위한 다양한 알고리즘을 지원할 수 있습니다. 현재 MoveIt에는 오직 하나의 옵션만 있습니다:

  * [시간 최적 궤적 생성](<https://github.com/moveit/moveit2/blob/main/moveit_core/trajectory_processing/src/time_optimal_trajectory_generation.cpp>)




시간 최적 궤적 생성(TOTG)은 PR [#809](<https://github.com/moveit/moveit/pull/809>) 및 [#1365](<https://github.com/moveit/moveit/pull/1365>)에서 도입되었습니다. 매우 매끄럽고 연속적인 속도 프로파일을 가진 궤적을 생성합니다. 이 방법은 원래 궤적의 경로 세그먼트에 맞춤을 fitting한 다음 최적화된 경로에서 새로운 웨이포인트를 샘플링하는 방식으로 동작합니다. 결과 웨이포인트가 특정 허용 오차 내에서 원래 궤적에서 벗어날 수 있기 때문에 엄격한 시간 매개변수화 방법과 다릅니다. 따라서 이 방법을 사용할 때는 추가적인 충돌 검사가 필요할 수 있습니다. MoveIt 2에서는 기본적으로 everywhere에서 사용됩니다.

시간 매개변수화 알고리즘을 Planning Request Adapter로 사용하는 방법은 [이 튜토리얼](<../motion_planning_pipeline/motion_planning_pipeline_tutorial.md#using-a-planning-request-adapter>)에서 문서화되어 있습니다.

## 급도 제한 궤적 스무딩[](<time_parameterization_tutorial.md#jerk-limited-trajectory-smoothing> "이 제목으로 링크")

TOTG와 같은 시간 매개변수화 알고리즘은 궤적의 속도와 가속도를 계산하지만, jerk 제한을 지원하는 시간 매개변수화 알고리즘은 없습니다. 이는 이상적이지 않습니다 – 궤적에서의 큰 jerk는 jerk가 있는 움직임이나 하드웨어 손상을 일으킬 수 있습니다. 따라서 추가 후처리 단계로 Ruckig jerk 제한 스무딩 알고리즘을 적용하여 궤적 전반에 걸쳐 관절 jerk를 제한할 수 있습니다.

Ruckig 스무딩 알고리즘을 적용하려면 `joint_limits.yaml` 파일에 jerk 제한을 정의해야 합니다. 어떤 관절에도 jerk 제한을 지정하지 않으면 합리적인 기본값이 적용되고 경고가 출력됩니다.

마지막으로, Ruckig 스무딩 알고리즘을 계획 요청 어댑터 목록에 추가합니다(일반적으로 `ompl_planning.yaml`에). Ruckig 스무딩 알고리즘은 마지막에 실행되어야 하므로 목록의 맨 위에 배치해야 합니다:
    
    
    response_adapters:
      - default_planning_request_adapters/AddRuckigTrajectorySmoothing
      - default_planning_request_adapters/AddTimeOptimalParameterization
      ...
    
