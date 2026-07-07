---
source: https://moveit.picknik.ai/main/doc/examples/planning_scene_monitor/planning_scene_monitor_tutorial.html
---

# Planning Scene Monitor[](<planning_scene_monitor_tutorial.md#planning-scene-monitor> "Link to this heading")

[PlanningSceneMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>)는 최신 상태의 계획 장면을 유지하는 데 권장되는 인터페이스입니다. [RobotState](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_state/include/moveit/robot_state/robot_state.hpp>), [CurrentStateMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/current_state_monitor.hpp>), [PlanningScene](<https://github.com/moveit/moveit2/blob/main/moveit_core/planning_scene/include/moveit/planning_scene/planning_scene.hpp>), [PlanningSceneMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>), 그리고 [PlanningSceneInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning_interface/planning_scene_interface/include/moveit/planning_scene_interface/planning_scene_interface.hpp>) 간의 관계는 처음에 매우 혼란스러울 수 있습니다. 이 튜토리얼은 이러한 핵심 개념을 명확히 설명하는 것을 목표로 합니다.

## RobotState[](<planning_scene_monitor_tutorial.md#robotstate> "Link to this heading")

[RobotState](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_state/include/moveit/robot_state/robot_state.hpp>)는 로봇의 스냅샷입니다. [RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>)과 관절 값의 집합을 포함합니다.

## CurrentStateMonitor[](<planning_scene_monitor_tutorial.md#currentstatemonitor> "Link to this heading")

[CurrentStateMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/current_state_monitor.hpp>)(CSM)는 로봇 상태의 ROS 래퍼로 생각할 수 있습니다. 단일 자유도 액추에이터(예: 회전 또는 직동 관절)에 대한 최신 센서 값을 제공하는 [JointState](<https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/JointState.msg>) 메시지를 구독하는 주제를 통해 CSM은 내부 RobotState를 해당 관절 값으로 업데이트합니다. 단일 자유도 관절 외에도 로봇은 부동 및 평면 관절과 같이 여러 자유도를 갖는 관절을 가질 수 있습니다. 여러 자유도를 갖는 관절에 연결된 링크 및 기타 프레임의 최신 변환 정보를 유지하기 위해 CSM은 TF2 [Buffer](<https://docs.ros.org/en/rolling/Tutorials/Writing-A-Simple-Cpp-Service-And-Client.html#cppsrvcli>)를 저장하며, 이 버퍼는 TF2 [TransformListener](<https://docs.ros.org/en/rolling/Tutorials/Tf2/Writing-A-Tf2-Listener-Cpp.html#writingatf2listenercpp>)를 사용하여 내부 데이터에 해당 변환을 설정합니다.

## PlanningScene[](<planning_scene_monitor_tutorial.md#planningscene> "Link to this heading")

[PlanningScene](<https://github.com/moveit/moveit2/blob/main/moveit_core/planning_scene/include/moveit/planning_scene/planning_scene.hpp>)는 로봇 상태와 다수의 충돌 객체를 포함하는 세계의 스냅샷입니다. 계획 장면을 충돌 검사뿐만 아니라 환경에 대한 정보를 얻는 데 사용할 수 있습니다.

## PlanningSceneMonitor[](<planning_scene_monitor_tutorial.md#planningscenemonitor> "Link to this heading")

[PlanningSceneMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>)는 PlanningScene을 감싸 ROS 인터페이스를 제공하여 계획 장면을 최신 상태로 유지합니다. PlanningSceneMonitor의 기반이 되는 PlanningScene에 접근하려면 제공된 [LockedPlanningSceneRW](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>) 및 [LockedPlanningSceneRO](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>) 클래스를 사용합니다.

PlanningSceneMonitor는 계획 장면의 하위 구성 요소를 최신 상태로 유지하는 자체 ROS 인터페이스를 가진 다음과 같은 객체를 가지고 있습니다:

>   * [CurrentStateMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/current_state_monitor.hpp>)`robot_state_subscriber_` 및 `tf_buffer_`를 통해 RobotState의 업데이트를 추적하고, 다른 발행자로부터의 계획 장면 차이(diff)를 수신하기 위한 계획 장면 구독자도 포함합니다.
> 
>   * OccupancyMapMonitor은 ROS 토픽 및 서비스를 통해 OccupancyMap의 업데이트를 추적합니다.
> 
> 


PlanningSceneMonitor는 다음과 같은 구독자를 가지고 있습니다:

>   * `collision_object_subscriber_` \- 제공된 토픽에서 [CollisionObject](<https://github.com/moveit/moveit_msgs/blob/ros2/msg/CollisionObject.msg>) 메시지를 수신하여 계획 장면의 충돌 객체를 추가, 제거, 또는 수정할 수 있으며, 이를 감시 중인 계획 장면으로 전달합니다.
> 
>   * `planning_scene_world_subscriber_` \- 제공된 토픽에서 [PlanningSceneWorld](<https://github.com/moveit/moveit_msgs/blob/ros2/msg/PlanningSceneWorld.msg>) 메시지를 수신하여 충돌 객체 정보 및/또는 옥트맵 정보를 포함할 수 있으며, 이는 계획 장면 모니터 동기화에 유용합니다.
> 
>   * `attached_collision_object_subscriber_` \- 제공된 토픽에서 [AttachedCollisionObject](<https://github.com/moveit/moveit_msgs/blob/ros2/msg/AttachedCollisionObject.msg>) 메시지를 수신하여 로봇 상태의 링크에 객체를 연결하거나 분리하는 것을 결정합니다.
> 
> 


PlanningSceneMonitor는 다음과 같은 서비스를 가지고 있습니다:

>   * `get_scene_service_` \- 전체 계획 장면 상태를 얻기 위한 선택적 서비스입니다.
> 
> 


PlanningSceneMonitor는 다음과 같이 초기화됩니다:

>   * `startSceneMonitor` \- `planning_scene_subscriber_`를 시작합니다.
> 
>   * `startWorldGeometryMonitor` \- `collision_object_subscriber_`, `planning_scene_world_subscriber_`, 그리고 OccupancyMapMonitor을 시작합니다.
> 
>   * `startStateMonitor` \- CurrentStateMonitor와 `attached_collision_object_subscriber_`를 시작합니다.
> 
>   * `startPublishingPlanningScene` \- 다른 PlanningSceneMonitor가 구독할 수 있도록 제공된 토픽에서 전체 계획 장면을 게시하는 다른 스레드를 시작합니다.
> 
>   * `providePlanningSceneService` \- `get_scene_service_`를 시작합니다.
> 
> 


## PlanningSceneInterface[](<planning_scene_monitor_tutorial.md#planningsceneinterface> "Link to this heading")

[PlanningSceneInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning_interface/planning_scene_interface/include/moveit/planning_scene_interface/planning_scene_interface.hpp>)는 자체 구독자 및 서비스 클라이언트를 생성하지 않고도 C++ API를 통해 MoveGroup의 [PlanningSceneMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>)에 업데이트를 게시하는 유용한 클래스입니다. MoveGroup 또는 MoveItCpp 없이 작동하지 않을 수 있습니다.
