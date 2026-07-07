---
source: https://moveit.picknik.ai/main/doc/examples/move_group_interface/move_group_interface_tutorial.html
---

# Move Group C++ 인터페이스[](<move_group_interface_tutorial.md#move-group-c-interface> "링크 - 이 제목으로 이동")

[![../../../_images/move_group_interface_tutorial_start_screen.png](../../../_images/move_group_interface_tutorial_start_screen.png) ](<../../../_images/move_group_interface_tutorial_start_screen.png>)

MoveIt에서 가장 간단한 사용자 인터페이스는 [MoveGroupInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning_interface/move_group_interface/include/moveit/move_group_interface/move_group_interface.hpp>) 클래스를 통해 제공됩니다. 사용자가 수행하고자 하는 대부분의 작업, 즉 조인트 또는 자세 목표 설정, 동작 계획 수립, 로봇 이동, 환경에 객체 추가 및 로봇에서 객체 부착/분리에 대한 편리한 기능을 제공합니다. 이 인터페이스는 ROS 토픽, 서비스 및 작업을 통해 [MoveGroup](<https://github.com/moveit/moveit2/blob/main/moveit_ros/move_group/src/move_group.cpp>) 노드와 통신합니다.

다음 [YouTube 비디오 데모](<https://youtu.be/_5siHkFQPBQ>)를 시청하여 move group 인터페이스의 기능을 확인해 보세요!

## 시작하기[](<move_group_interface_tutorial.md#getting-started> "링크 - 이 제목으로 이동")

아직 수행하지 않았다면, [시작하기](../../tutorials/getting_started/getting_started.md)의 단계를 완료했는지 확인하세요.

## 코드 실행하기[](<move_group_interface_tutorial.md#running-the-code> "링크 - 이 제목으로 이동")

두 개의 셸을 엽니다. 첫 번째 셸에서 RViz를 시작하고 모든 것이 로드될 때까지 기다립니다:
    
    
    ros2 launch moveit2_tutorials move_group.launch.py
    

두 번째 셸에서 실행 파일을 실행합니다:
    
    
    ros2 launch moveit2_tutorials move_group_interface_tutorial.launch.py
    

잠시 후 RViz 창이 나타나며 이 페이지 상단의 창과 유사해야 합니다. 데모의 각 단계를 진행하려면 RVizVisualToolsGui 패널 하단의 **다음** 버튼을 누르거나, 화면 상단의 도구 패널에서 **키 도구**를 선택한 다음 RViz에 포커스가 맞춰진 상태에서 키보드의 **0**을 누르세요.

## 예상 출력[](<move_group_interface_tutorial.md#expected-output> "링크 - 이 제목으로 이동")

이 튜토리얼 상단의 [YouTube 비디오](<https://youtu.be/_5siHkFQPBQ>)에서 예상 출력을 확인할 수 있습니다. RViz에서는 다음과 같은 내용을 볼 수 있어야 합니다:
    

  1. 로봇이 팔 delanter에 있는 자세 목표로 이동합니다.

  2. 로봇이 팔 측면에 있는 조인트 목표로 이동합니다.

  3. 엔드 이펙터 수평을 유지하면서 로봇이 팔 뒤로 새로운 자세 목표로 이동합니다.

  4. 로봇이 원하는 카르테시안 경로를 따라 팔 이동 (아래쪽, 오른쪽, 위쪽+왼쪽 삼각형).

  5. 로봇이 장애물 없이 간단한 목표로 팔 이동.

  6. 팔 오른쪽에 상자 객체가 환경에 추가됩니다. ![B](../../../_images/move_group_interface_tutorial_robot_with_box.png)

  7. 로봇이 상자와 충돌을 피하면서 자세 목표로 팔 이동.

  8. 객체가 손목에 부착됨 (색상이 보라색/주황색/녹색으로 변경됨).

  9. 로봇이 부착된 객체와 함께 상자와 충돌을 피하면서 자세 목표로 팔 이동.

  10. 객체가 손목에서 분리됨 (색상이 다시 녹색으로 변경됨).

  11. 객체가 환경에서 제거됨.




## 전체 코드[](<move_group_interface_tutorial.md#the-entire-code> "링크 - 이 제목으로 이동")

전체 코드는 [MoveIt GitHub 프로젝트에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/move_group_interface/src/move_group_interface_tutorial.cpp>)에서 확인할 수 있습니다. 다음으로, 코드를 조각별로 나누어 기능을 설명합니다.

### 설정[](<move_group_interface_tutorial.md#setup> "링크 - 이 제목으로 이동")

MoveIt은 "플래닝 그룹"이라고 하는 조인트 집합을 사용하여 작동하며, 이를 `JointModelGroup` 객체에 저장합니다. MoveIt 전반에서 "플래닝 그룹"과 "조인트 모델 그룹"이라는 용어는 서로 interchangeably 사용됩니다.
    
    
    static const std::string PLANNING_GROUP = "panda_arm";
    

[MoveGroupInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning_interface/move_group_interface/include/moveit/move_group_interface/move_group_interface.hpp>) 클래스는 제어하고 계획하고자 하는 플래닝 그룹의 이름만으로 쉽게 설정할 수 있습니다.
    
    
    moveit::planning_interface::MoveGroupInterface move_group(move_group_node, PLANNING_GROUP);
    

[PlanningSceneInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning_interface/planning_scene_interface/include/moveit/planning_scene_interface/planning_scene_interface.hpp>) 클래스를 사용하여 "가상 세계" 장면에서 충돌 객체를 추가하고 제거합니다.
    
    
    moveit::planning_interface::PlanningSceneInterface planning_scene_interface;
    

성능을 위해 원시 포인터가 플래닝 그룹을 참조하는 데 자주 사용됩니다.
    
    
    const moveit::core::JointModelGroup* joint_model_group =
        move_group.getCurrentState()->getJointModelGroup(PLANNING_GROUP);
    

### 시각화[](<move_group_interface_tutorial.md#visualization> "링크 - 이 제목으로 이동")
    
    
    namespace rvt = rviz_visual_tools;
    moveit_visual_tools::MoveItVisualTools visual_tools(move_group_node, "panda_link0", "move_group_tutorial",
                                                        move_group.getRobotModel());
    
    visual_tools.deleteAllMarkers();
    
    /* Remote control is an introspection tool that allows users to step through a high level script */
    /* via buttons and keyboard shortcuts in RViz */
    visual_tools.loadRemoteControl();
    

RViz는 다양한 유형의 마커를 제공하며, 이 데모에서는 텍스트, 원통, 구를 사용합니다
    
    
    Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
    text_pose.translation().z() = 1.0;
    visual_tools.publishText(text_pose, "MoveGroupInterface_Demo", rvt::WHITE, rvt::XLARGE);
    

대규모 시각화에 대해 RViz로 전송되는 메시지 수를 줄이기 위해 배치 퍼블리싱이 사용됩니다
    
    
    visual_tools.trigger();
    

### 기본 정보 가져오기[](<move_group_interface_tutorial.md#getting-basic-information> "링크 - 이 제목으로 이동")

이 로봇의 참조 프레임 이름을 출력할 수 있습니다.
    
    
    RCLCPP_INFO(LOGGER, "Planning frame: %s", move_group.getPlanningFrame().c_str());
    

이 그룹의 엔드 이펙터 링크 이름을 출력할 수도 있습니다.
    
    
    RCLCPP_INFO(LOGGER, "End effector link: %s", move_group.getEndEffectorLink().c_str());
    

로봇의 모든 그룹 목록을 가져올 수 있습니다:
    
    
    RCLCPP_INFO(LOGGER, "Available Planning Groups:");
    std::copy(move_group.getJointModelGroupNames().begin(), move_group.getJointModelGroupNames().end(),
              std::ostream_iterator<std::string>(std::cout, ", "));
    

### 데모 시작[](<move_group_interface_tutorial.md#start-the-demo> "링크 - 이 제목으로 이동")
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to start the demo");
    

### 자세 목표로 계획하기[](<move_group_interface_tutorial.md#planning-to-a-pose-goal> "링크 - 이 제목으로 이동")

엔드 이펙터에 대한 원하는 자세로 이 그룹의 동작을 계획할 수 있습니다.
    
    
    geometry_msgs::msg::Pose target_pose1;
    target_pose1.orientation.w = 1.0;
    target_pose1.position.x = 0.28;
    target_pose1.position.y = -0.2;
    target_pose1.position.z = 0.5;
    move_group.setPoseTarget(target_pose1);
    

이제 플래너를 호출하여 계산을 수행하고 계획을 시각화합니다. 참고: 실제로 로봇을 이동하도록 요청하는 것이 아니라 계획만 수행하고 있습니다.
    
    
    moveit::planning_interface::MoveGroupInterface::Plan my_plan;
    
    bool success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    
    RCLCPP_INFO(LOGGER, "Visualizing plan 1 (pose goal) %s", success ? "" : "FAILED");
    

### 계획 시각화[](<move_group_interface_tutorial.md#visualizing-plans> "링크 - 이 제목으로 이동")

RViz에서 마커를 사용한 선으로 계획도 시각화할 수 있습니다.
    
    
    RCLCPP_INFO(LOGGER, "Visualizing plan 1 as trajectory line");
    visual_tools.publishAxisLabeled(target_pose1, "pose1");
    visual_tools.publishText(text_pose, "Pose_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 자세 목표로 이동하기[](<move_group_interface_tutorial.md#moving-to-a-pose-goal> "링크 - 이 제목으로 이동")

자세 목표로 이동하는 것은 위에서 설명한 단계와 유사하지만, 이번에는 `move()` 함수를 사용합니다. 참고: 이전에 설정한 자세 목표가 여전히 활성 상태이므로 로봇은 해당 목표로 이동하려고 시도합니다. 이 튜토리얼에서는 이 함수를 사용하지 않습니다. 왜냐하면 이 함수는 블로킹 함수이며, 컨트롤러가 활성 상태이고 trajectory 실행 시 성공을 보고해야 하기 때문입니다.
    
    
    /* Uncomment below line when working with a real robot */
    /* move_group.move(); */
    

### 조인트 공간 목표로 계획하기[](<move_group_interface_tutorial.md#planning-to-a-joint-space-goal> "링크 - 이 제목으로 이동")

조인트 공간 목표를 설정하고 그에 따라 이동해 보겠습니다.これによって上で設定したポーズターゲットが置き換えられます。

まず、現在のロボットの状態を参照するポインタを作成します。RobotState は現在の位置/速度/加速度データを含むオブジェクトです。
    
    
    moveit::core::RobotStatePtr current_state = move_group.getCurrentState(10);
    

次に、グループの現在のジョイント値のセットを取得します。
    
    
    std::vector<double> joint_group_positions;
    current_state->copyJointGroupPositions(joint_model_group, joint_group_positions);
    

次に、ジョイントの一つを修正し、新しいジョイント空間ゴールに対して計画を立て、計画を視覚化します。
    
    
    joint_group_positions[0] = -1.0;  // radians
    bool within_bounds = move_group.setJointValueTarget(joint_group_positions);
    if (!within_bounds)
    {
      RCLCPP_WARN(LOGGER, "Target joint position(s) were outside of limits, but we will plan and clamp to the limits ");
    }
    

許可される最大速度と加速度を最大値の5%に下げます。デフォルト値は10% (0.1) です。ロボットの moveit_config の joint_limits.yaml ファイルでデフォルトを設定したり、ロボットをより速く動かしたい場合はコードで明示的なファクターを設定してください。
    
    
    move_group.setMaxVelocityScalingFactor(0.05);
    move_group.setMaxAccelerationScalingFactor(0.05);
    
    success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    RCLCPP_INFO(LOGGER, "Visualizing plan 2 (joint space goal) %s", success ? "" : "FAILED");
    

RViz에서 계획 시각화:
    
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishText(text_pose, "Joint_Space_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 경로 제약 조건으로 계획하기[](<move_group_interface_tutorial.md#planning-with-path-constraints> "링크 - 이 제목으로 이동")

경로 제약 조건은 로봇의 링크에 쉽게 지정할 수 있습니다. 우리 그룹에 경로 제약 조건과 자세 목표를 지정해 보겠습니다. 먼저 경로 제약 조건을 정의합니다.
    
    
    moveit_msgs::msg::OrientationConstraint ocm;
    ocm.link_name = "panda_link7";
    ocm.header.frame_id = "panda_link0";
    ocm.orientation.w = 1.0;
    ocm.absolute_x_axis_tolerance = 0.1;
    ocm.absolute_y_axis_tolerance = 0.1;
    ocm.absolute_z_axis_tolerance = 0.1;
    ocm.weight = 1.0;
    

이제 이를 그룹의 경로 제약 조건으로 설정합니다.
    
    
    moveit_msgs::msg::Constraints test_constraints;
    test_constraints.orientation_constraints.push_back(ocm);
    move_group.setPathConstraints(test_constraints);
    

### 관절 공간에서 계획 강제하기[](<move_group_interface_tutorial.md#enforce-planning-in-joint-space> "링크 - 이 제목으로 이동")

계획 문제에 따라 MoveIt은 문제 표현을 위해 `joint space` 또는 `cartesian space` 중 하나를 선택합니다. ompl_planning.yaml 파일에서 그룹 매개변수 `enforce_joint_model_state_space:true` 를 설정하면 모든 계획에 대해 `joint space` 사용을 강제합니다.

기본적으로 방향 경로 제약 조건이 있는 계획 요청은 IK가 생성형 샘플러로서 호출되도록 `cartesian space`에서 샘플링됩니다.

`joint space`를 강제하면 계획 프로세스가 유효한 요청을 찾기 위해 거부 샘플링을 사용합니다. 이로 인해 계획 시간이 상당히 늘어날 수 있음을 참고하세요.

이전에 설정했던 목표를 재사용하고 그에 대해 계획해 보겠습니다. 현재 상태가 이미 경로 제약 조건을 만족해야만 작동하므로 시작 상태를 새로운 자세로 설정해야 합니다.
    
    
    moveit::core::RobotState start_state(*move_group.getCurrentState());
    geometry_msgs::msg::Pose start_pose2;
    start_pose2.orientation.w = 1.0;
    start_pose2.position.x = 0.55;
    start_pose2.position.y = -0.05;
    start_pose2.position.z = 0.8;
    start_state.setFromIK(joint_model_group, start_pose2);
    move_group.setStartState(start_state);
    

이제 우리가 새로 만든 시작 상태에서 이전에 설정한 자세 목표로 계획을 세웁니다.
    
    
    move_group.setPoseTarget(target_pose1);
    

제약 조건 하에서 계획 수립은 매 샘플마다 역기학 솔버를 호출해야 하기 때문에 느릴 수 있습니다. 계획에 충분히 시간을 주기 위해 기본 계획 시간 5초에서 10초로 늘립니다.
    
    
    move_group.setPlanningTime(10.0);
    
    success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    RCLCPP_INFO(LOGGER, "Visualizing plan 3 (constraints) %s", success ? "" : "FAILED");
    

RViz에서 계획 시각화:
    
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishAxisLabeled(start_pose2, "start");
    visual_tools.publishAxisLabeled(target_pose1, "goal");
    visual_tools.publishText(text_pose, "Constrained_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

경로 제약 조건 사용이 끝났으면 반드시 지워주세요.
    
    
    move_group.clearPathConstraints();
    

### 카르테시안 경로[](<move_group_interface_tutorial.md#cartesian-paths> "링크 - 이 제목으로 이동")

엔드 이펙터가 통과해야 하는 웨이포인트 목록을 지정하여 카르테시안 경로를 직접 계획할 수 있습니다. 참고: 위에서 설정한 새로운 시작 상태에서 시작하고 있습니다. 초기 자세(시작 상태)는 웨이포인트 목록에 추가할 필요가 없지만 시각화에 도움이 될 수 있으면 추가할 수 있습니다
    
    
    std::vector<geometry_msgs::msg::Pose> waypoints;
    waypoints.push_back(start_pose2);
    
    geometry_msgs::msg::Pose target_pose3 = start_pose2;
    
    target_pose3.position.z -= 0.2;
    waypoints.push_back(target_pose3);  // down
    
    target_pose3.position.y -= 0.2;
    waypoints.push_back(target_pose3);  // right
    
    target_pose3.position.z += 0.2;
    target_pose3.position.y += 0.2;
    target_pose3.position.x -= 0.2;
    waypoints.push_back(target_pose3);  // up and left
    

카르테시안 경로를 1cm 해상도로 보간하고 싶으므로, 카르테시안 이동의 최대 단계로 0.01을 지정합니다.
    
    
    const double eef_step = 0.01;
    moveit_msgs::msg::RobotTrajectory trajectory;
    double fraction = move_group.computeCartesianPath(waypoints, eef_step, trajectory);
    RCLCPP_INFO(LOGGER, "Visualizing plan 4 (Cartesian path) (%.2f%% achieved)", fraction * 100.0);
    

RViz에서 계획 시각화
    
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishText(text_pose, "Cartesian_Path", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishPath(waypoints, rvt::LIME_GREEN, rvt::SMALL);
    for (std::size_t i = 0; i < waypoints.size(); ++i)
      visual_tools.publishAxisLabeled(waypoints[i], "pt" + std::to_string(i), rvt::SMALL);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

카르테시안 움직임은 물체에 접근할 때와 같이 종종 느려야 합니다. 카르테시안 계획의 속도는 현재 maxVelocityScalingFactor를 통해 설정할 수 없으며, [여기](<https://groups.google.com/forum/#!topic/moveit-users/MOoFxy2exT4>)에 설명된 대로 수동으로 trajectory의 타이밍을 맞춰야 합니다. 풀 리퀘스트는 언제나 환영입니다.

이와 같이 궤적을 실행할 수 있습니다.
    
    
    /* move_group.execute(trajectory); */
    

### 환경에 객체 추가하기[](<move_group_interface_tutorial.md#adding-objects-to-the-environment> "링크 - 이 제목으로 이동")

먼저, 장애물이 없는 간단한 목표로 계획을 세워봅시다.
    
    
    move_group.setStartState(*move_group.getCurrentState());
    geometry_msgs::msg::Pose another_pose;
    another_pose.orientation.w = 0;
    another_pose.orientation.x = -1.0;
    another_pose.position.x = 0.7;
    another_pose.position.y = 0.0;
    another_pose.position.z = 0.59;
    move_group.setPoseTarget(another_pose);
    
    success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    RCLCPP_INFO(LOGGER, "Visualizing plan 5 (with no obstacles) %s", success ? "" : "FAILED");
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishText(text_pose, "Clear_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishAxisLabeled(another_pose, "goal");
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

결과는 다음과 같을 수 있습니다:

![animation showing the arm moving relatively straight toward the goal](../../../_images/move_group_interface_tutorial_clear_path.gif)

이제 로봇이 피해야 할 충돌 객체 ROS 메시지를 정의해 보겠습니다.
    
    
    moveit_msgs::msg::CollisionObject collision_object;
    collision_object.header.frame_id = move_group.getPlanningFrame();
    

객체의 ID는それを識別するために使用されます。
    
    
    collision_object.id = "box1";
    

월드에 상자를 추가하기 위해 정의합니다.
    
    
    shape_msgs::msg::SolidPrimitive primitive;
    primitive.type = primitive.BOX;
    primitive.dimensions.resize(3);
    primitive.dimensions[primitive.BOX_X] = 0.1;
    primitive.dimensions[primitive.BOX_Y] = 1.5;
    primitive.dimensions[primitive.BOX_Z] = 0.5;
    

프레임_ID 상대적인 박스의 포즈를 정의합니다。
    
    
    geometry_msgs::msg::Pose box_pose;
    box_pose.orientation.w = 1.0;
    box_pose.position.x = 0.48;
    box_pose.position.y = 0.0;
    box_pose.position.z = 0.25;
    
    collision_object.primitives.push_back(primitive);
    collision_object.primitive_poses.push_back(box_pose);
    collision_object.operation = collision_object.ADD;
    
    std::vector<moveit_msgs::msg::CollisionObject> collision_objects;
    collision_objects.push_back(collision_object);
    

이제 충돌 객체를 세계에 추가해 봅시다 (추가 객체를 포함할 수 있는 벡터를 사용합니다)
    
    
    RCLCPP_INFO(LOGGER, "Add an object into the world");
    planning_scene_interface.addCollisionObjects(collision_objects);
    

RViz에서 상태를 텍스트로 표시하고 MoveGroup이 충돌 객체 메시지를 수신하고 처리할 때까지 기다립니다
    
    
    visual_tools.publishText(text_pose, "Add_object", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to once the collision object appears in RViz");
    

이제 trajectories을 계획할 때 장애물을 피하게 될 것입니다.
    
    
    success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    RCLCPP_INFO(LOGGER, "Visualizing plan 6 (pose goal move around cuboid) %s", success ? "" : "FAILED");
    visual_tools.publishText(text_pose, "Obstacle_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window once the plan is complete");
    

결과는 다음과 같을 수 있습니다:

![animation showing the arm moving avoiding the new obstacle](../../../_images/move_group_interface_tutorial_avoid_path.gif)

### 로봇에 객체 부착하기[](<move_group_interface_tutorial.md#attaching-objects-to-the-robot> "링크 - 이 제목으로 이동")

로봇에 객체를 부착하여 로봇 기하학과 함께 움직일 수 있습니다. 이는 객체를 들어 올려 조작하는 것을 시뮬레이션합니다. bewegungsplanung은 객체 간 충돌도 피해야 합니다.
    
    
    moveit_msgs::msg::CollisionObject object_to_attach;
    object_to_attach.id = "cylinder1";
    
    shape_msgs::msg::SolidPrimitive cylinder_primitive;
    cylinder_primitive.type = primitive.CYLINDER;
    cylinder_primitive.dimensions.resize(2);
    cylinder_primitive.dimensions[primitive.CYLINDER_HEIGHT] = 0.20;
    cylinder_primitive.dimensions[primitive.CYLINDER_RADIUS] = 0.04;
    

이 실린더가 그리퍼에 나타나도록 프레임/포즈를 정의합니다.
    
    
    object_to_attach.header.frame_id = move_group.getEndEffectorLink();
    geometry_msgs::msg::Pose grab_pose;
    grab_pose.orientation.w = 1.0;
    grab_pose.position.z = 0.2;
    

먼저, 벡터를 사용하지 않고 객체를 세계에 추가합니다.
    
    
    object_to_attach.primitives.push_back(cylinder_primitive);
    object_to_attach.primitive_poses.push_back(grab_pose);
    object_to_attach.operation = object_to_attach.ADD;
    planning_scene_interface.applyCollisionObject(object_to_attach);
    

그런 다음, "접착"이라고 하는 객체를 로봇에 부착합니다. 이 때 frame_id를 사용하여 어느 로봇 링크에 부착되는지 판단합니다. 또한 그립퍼의 손가락 링크와 객체가 충돌할 수 있도록 MoveIt에 알려야 합니다. 직접 객체를 로봇에 부착하려면 applyAttachedCollisionObject를 사용할 수도 있습니다.
    
    
    RCLCPP_INFO(LOGGER, "Attach the object to the robot");
    std::vector<std::string> touch_links;
    touch_links.push_back("panda_rightfinger");
    touch_links.push_back("panda_leftfinger");
    move_group.attachObject(object_to_attach.id, "panda_hand", touch_links);
    
    visual_tools.publishText(text_pose, "Object_attached_to_robot", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    
    /* Wait for MoveGroup to receive and process the attached collision object message */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window once the new object is attached to the robot");
    

이제 손에 든 객체와 함께 계획을 다시 세워보겠습니다.
    
    
    move_group.setStartStateToCurrentState();
    success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    RCLCPP_INFO(LOGGER, "Visualizing plan 7 (move around cuboid with cylinder) %s", success ? "" : "FAILED");
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window once the plan is complete");
    

결과는 다음과 비슷할 수 있습니다:

![animation showing the arm moving differently once the object is attached](../../../_images/move_group_interface_tutorial_attached_object.gif)

### 객체 분리 및 제거[](<move_group_interface_tutorial.md#detaching-and-removing-objects> "링크 - 이 제목으로 이동")

이제 로봇의 그리퍼에서 실린더를 분리해 보겠습니다.
    
    
    RCLCPP_INFO(LOGGER, "Detach the object from the robot");
    move_group.detachObject(object_to_attach.id);
    

RViz에서 상태를 텍스트로 표시합니다
    
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishText(text_pose, "Object_detached_from_robot", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    
    /* Wait for MoveGroup to receive and process the attached collision object message */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window once the new object is detached from the robot");
    

이제 세계에서 객체들을 제거해 보겠습니다.
    
    
    RCLCPP_INFO(LOGGER, "Remove the objects from the world");
    std::vector<std::string> object_ids;
    object_ids.push_back(collision_object.id);
    object_ids.push_back(object_to_attach.id);
    planning_scene_interface.removeCollisionObjects(object_ids);
    

RViz에서 상태를 텍스트로 표시합니다
    
    
    visual_tools.publishText(text_pose, "Objects_removed", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    
    /* Wait for MoveGroup to receive and process the attached collision object message */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to once the collision object disappears");
    

## 런치 파일[](<move_group_interface_tutorial.md#the-launch-file> "링크 - 이 제목으로 이동")

전체 런치 파일은 [GitHub에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/move_group_interface/launch/move_group_interface_tutorial.launch.py>)에 있습니다. 이 튜토리얼의 모든 코드는 여러분의 MoveIt 설정의 일부인 **moveit2_tutorials** 패키지에서 실행할 수 있습니다.

## 허용오차 설정 시 주의 사항[](<move_group_interface_tutorial.md#a-note-on-setting-tolerances> "링크 - 이 제목으로 이동")

[MoveGroupInterface의](<https://github.com/moveit/moveit2/blob/ed844d4b46f70ed6e97d0c1f971ab2b9a45f156d/moveit_ros/planning_interface/move_group_interface/include/moveit/move_group_interface/move_group_interface.h#L293>) _setGoalTolerance()_ 및 관련 메서드는 **계획**에 대한 허용오차를 설정하는 것이며, 실행에 대한 허용오차는 설정하지 않습니다.

실행 허용오차를 구성하려면 FollowJointTrajectory 컨트롤러를 사용하는 경우 _controller.yaml_ 파일을 편집하거나, 플래너로부터 생성된 궤적 메시지에 수동으로 추가해야 합니다.
