---
source: https://moveit.picknik.ai/main/doc/examples/examples.html
---

# Examples[](<examples.md#examples> "링크 이동")

이것은 아직 새 구조로 업데이트되지 않았거나 ROS 1에서 아직 이식되지 않은 페이지를 위한 종합적인 장소입니다.

이 페이지들을 새 구조로 이전하려면 [Contributing](<../how_to_contribute/how_to_contribute.md>) 아래의 적절한 페이지를 참조하세요.

## MoveGroup - C++ ROS 래퍼[](<examples.md#movegroup-ros-wrappers-in-c> "링크 이동")

스크립팅을 통해 MoveIt을 사용하는 가장 간단한 방법은 `move_group_interface`를 사용하는 것입니다. 이 인터페이스는 초보자에게 이상적이며 MoveIt의 많은 기능에 대한 통합된 접근을 제공합니다.

  * [Move Group C++ 인터페이스](<move_group_interface/move_group_interface_tutorial.md>)



## C++ API를 통해 직접 MoveIt 사용하기[](<examples.md#using-moveit-directly-through-the-c-api> "링크 이동")

MoveIt을 통해 복잡한 애플리케이션을 구축하는 데는 종종 MoveIt의 C++ API를 깊이 파고들어야 합니다. 추가로, C++ API를 직접 사용하면 많은 ROS 서비스/액션 레이어를 건너뛰어 성능이 크게 향상됩니다.

  * [로봇 모델과 로봇 상태](<robot_model_and_robot_state/robot_model_and_robot_state_tutorial.md>)
  * [플래닝 씬](<planning_scene/planning_scene_tutorial.md>)
  * [플래닝 씬 모니터](<planning_scene_monitor/planning_scene_monitor_tutorial.md>)
  * [플래닝 씬 ROS API](<planning_scene_ros_api/planning_scene_ros_api_tutorial.md>)
  * [모션 플래닝 API](<motion_planning_api/motion_planning_api_tutorial.md>)
  * [모션 플래닝 파이프라인](<motion_planning_pipeline/motion_planning_pipeline_tutorial.md>)
  * [MoveIt 플러그인 생성](<creating_moveit_plugins/plugin_tutorial.md>)
  * [충돌 시각화](<visualizing_collisions/visualizing_collisions_tutorial.md>)
  * [시간 매개변수화](<time_parameterization/time_parameterization_tutorial.md>)
  * [근사 제약 다양체를 이용한 플래닝](<planning_with_approximated_constraint_manifolds/planning_with_approximated_constraint_manifolds_tutorial.md>)
  * [픽 앤드 플레이스](<pick_place/pick_place_tutorial.md>)
  * [MoveIt Grasps](<moveit_grasps/moveit_grasps_tutorial.md>)
  * [MoveIt Deep Grasps](<moveit_deep_grasps/moveit_deep_grasps_tutorial.md>)
  * [서브프레임](<subframes/subframes_tutorial.md>)
  * [MoveItCpp 튜토리얼](<moveit_cpp/moveitcpp_tutorial.md>)
  * [Bullet을 사용한 충돌 검사](<bullet_collision_checker/bullet_collision_checker.md>)
  * [차동 구동 모바일 베이스를 위한 계획 및 팔](<mobile_base_arm/mobile_base_arm_tutorial.md>)



## Python API를 통해 직접 MoveIt 사용하기[](<examples.md#using-moveit-directly-through-the-python-api> "링크 이동")

MoveIt Python API는 C++ API의 부분 집합을 바인딩합니다. Python API는 빠른 프로토타이핑과 실험에 유용하거나 이미 Python 개발 환경에서 작업 중인 경우에 유용합니다.

  * [모션 플래닝 Python API](<motion_planning_python_api/motion_planning_python_api_tutorial.md>)
  * [Jupyter 노트북 프로토타이핑](<jupyter_notebook_prototyping/jupyter_notebook_prototyping_tutorial.md>)



## 새 로봇과의 통합[](<examples.md#integration-with-a-new-robot> "링크 이동")

MoveIt 2와 새 로봇을 통합하기 전에, 로봇이 이미 설정되었는지 확인하세요 ([MoveIt을 실행 중인 로봇 목록](<http://moveit.ros.org/robots/>) 참고). 그렇지 않은 경우, 이 섹션의 튜토리얼을 따라 로봇을 MoveIt과 통합하세요.

  * [MoveIt 설정 어시스턴트](<setup_assistant/setup_assistant_tutorial.md>)
  * [URDF 및 SRDF](<urdf_srdf/urdf_srdf_tutorial.md>)
  * [저레벨 컨트롤러](<controller_configuration/controller_configuration_tutorial.md>)
  * [인식 파이프라인 튜토리얼](<perception_pipeline/perception_pipeline_tutorial.md>)
  * [핸드-아이 캘리브레이션](<hand_eye_calibration/hand_eye_calibration_tutorial.md>)
  * [IKFast 기니매틱스 솔버](<ikfast/ikfast_tutorial.md>)



## 구성[](<examples.md#configuration> "링크 이동")

  * [기니매틱스 구성](<kinematics_configuration/kinematics_configuration_tutorial.md>)
  * [커스텀 제약 샘플러](<custom_constraint_samplers/custom_constraint_samplers_tutorial.md>)
  * [OMPL 플래너](<ompl_interface/ompl_interface_tutorial.md>)
  * [TrajOpt 플래너](<trajopt_planner/trajopt_planner_tutorial.md>)
  * [플래닝 어댑터 튜토리얼](<planning_adapters/planning_adapters_tutorial.md>)



## 기타[](<examples.md#miscellaneous> "링크 이동")

  * [MoveIt을 사용한 듀얼 암](<dual_arms/dual_arms_tutorial.md>)
  * [하이브리드 플래닝](<hybrid_planning/hybrid_planning_tutorial.md>)
  * [실시간 서보](<realtime_servo/realtime_servo_tutorial.md>)
  * [통합/단위 테스트](<tests/tests_tutorial.md>)


