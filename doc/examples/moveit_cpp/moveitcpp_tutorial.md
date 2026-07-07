---
source: https://moveit.picknik.ai/main/doc/examples/moveit_cpp/moveitcpp_tutorial.html
---

# MoveItCpp 튜토리얼[](<moveitcpp_tutorial.md#moveitcpp-tutorial> "이 제목으로 링크")

## 소개[](<moveitcpp_tutorial.md#introduction> "이 제목으로 링크")

MoveItCpp는 ROS 액션, 서비스, 메시지를 사용하지 않고도 핵심 MoveIt 기능에 접근할 수 있는 새로운 고수준 인터페이스이며, 기존 [MoveGroup API](<../move_group_interface/move_group_interface_tutorial.md>)의 대안(완전한 대체물이 아님)입니다. 실시간 제어가 필요한 고급 사용자나 산업 애플리케이션에 이 인터페이스를 권장합니다. 이 인터페이스는 PickNik Robotics에서 상용 애플리케이션을 위해 필요에 의해 개발되었습니다.

[![../../../_images/moveitcpp_start.png](../../../_images/moveitcpp_start.png) ](<../../../_images/moveitcpp_start.png>)

## 시작하기[](<moveitcpp_tutorial.md#getting-started> "이 제목으로 링크")

이미 하지 않았다면 [시작하기](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 코드 실행하기[](<moveitcpp_tutorial.md#running-the-code> "이 제목으로 링크")

셸을 열고 런치 파일을 실행합니다:
    
    
    ros2 launch moveit2_tutorials moveit_cpp_tutorial.launch.py
    

잠시 후 RViz 창이 나타나서 이 페이지 상단의 창과 비슷해야 합니다. 각 데모 단계를 진행하려면 화면 하단의 **RvizVisualToolsGui** 패널에서 **다음** 버튼을 누르거나, 화면 상단의 **도구** 패널에서 **키 도구**를 선택한 다음 RViz에 포커스가 맞춰진 상태에서 키보드의 **0**을 누르세요.

## 전체 코드[](<moveitcpp_tutorial.md#the-entire-code> "이 제목으로 링크")

전체 코드는 [MoveIt GitHub 프로젝트 여기서](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/moveit_cpp/src/moveit_cpp_tutorial.cpp >) 확인할 수 있습니다. 이제 코드를 조각별로 단계별로見て 기능 설명을 이어가겠습니다.

### 설정[](<moveitcpp_tutorial.md#setup> "이 제목으로 링크")
    
    
    static const std::string PLANNING_GROUP = "panda_arm";
    static const std::string LOGNAME = "moveit_cpp_tutorial";
    

ros2_controllers
    
    
    static const std::vector<std::string> CONTROLLERS(1, "panda_arm_controller");
    
    /* 그렇지 않으면 로봇에 zeros joint_states */
    rclcpp::sleep_for(std::chrono::seconds(1));
    
    RCLCPP_INFO(LOGGER, "Starting MoveIt Tutorials...");
    
    auto moveit_cpp_ptr = std::make_shared<moveit_cpp::MoveItCpp>(node);
    moveit_cpp_ptr->getPlanningSceneMonitorNonConst()->providePlanningSceneService();
    
    auto planning_components = std::make_shared<moveit_cpp::PlanningComponent>(PLANNING_GROUP, moveit_cpp_ptr);
    auto robot_model_ptr = moveit_cpp_ptr->getRobotModel();
    auto robot_start_state = planning_components->getStartState();
    auto joint_model_group_ptr = robot_model_ptr->getJointModelGroup(PLANNING_GROUP);
    

### 시각화[](<moveitcpp_tutorial.md#visualization> "이 제목으로 링크")

MoveItVisualTools 패키지는 RViz에서 객체, 로봇, 궤적을 시각화하는 다양한 기능과 스크립트의 단계별 내부 검토 같은 디버깅 도구를 제공합니다.
    
    
    moveit_visual_tools::MoveItVisualTools visual_tools(node, "panda_link0", "moveit_cpp_tutorial",
                                                        moveit_cpp_ptr->getPlanningSceneMonitorNonConst());
    visual_tools.deleteAllMarkers();
    visual_tools.loadRemoteControl();
    
    Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
    text_pose.translation().z() = 1.75;
    visual_tools.publishText(text_pose, "MoveItCpp_Demo", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    

### 데모 시작[](<moveitcpp_tutorial.md#start-the-demo> "이 제목으로 링크")
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to start the demo");
    

### MoveItCpp로 계획하기[](<moveitcpp_tutorial.md#planning-with-moveitcpp> "이 제목으로 링크")

시작 상태와 목표 상태를 설정하는 방법은 여러 가지가 있으며, 다음 계획 예시에서 이를 보여줍니다.

### 계획 #1[](<moveitcpp_tutorial.md#plan-1> "이 제목으로 링크")

계획의 시작 상태를 로봇의 현재 상태로 설정할 수 있습니다.
    
    
    planning_components->setStartStateToCurrentState();
    

계획의 목표를 설정하는 첫 번째 방법은 geometry_msgs::PoseStamped ROS 메시지 유형을 사용하는 것입니다.
    
    
    geometry_msgs::msg::PoseStamped target_pose1;
    target_pose1.header.frame_id = "panda_link0";
    target_pose1.pose.orientation.w = 1.0;
    target_pose1.pose.position.x = 0.28;
    target_pose1.pose.position.y = -0.2;
    target_pose1.pose.position.z = 0.5;
    planning_components->setGoal(target_pose1, "panda_link8");
    

이제 PlanningComponents를 호출하여 계획을 계산하고 시각화합니다. 참고로 우리는 단지 계획만 수행하고 있습니다.
    
    
    const planning_interface::MotionPlanResponse plan_solution1 = planning_components->plan();
    

PlanningComponents가 계획을 찾는 데 성공했는지 확인합니다.
    
    
    if (plan_solution1)
    {
    

RViz에서 시작 자세 시각화
    
    
    visual_tools.publishAxisLabeled(robot_start_state->getGlobalLinkTransform("panda_link8"), "start_pose");
    

RViz에서 목표 자세 시각화
    
    
    visual_tools.publishAxisLabeled(target_pose1.pose, "target_pose");
    visual_tools.publishText(text_pose, "setStartStateToCurrentState", rvt::WHITE, rvt::XLARGE);
    

RViz에서 궤적 시각화
    
    
      visual_tools.publishTrajectoryLine(plan_solution1.trajectory, joint_model_group_ptr);
      visual_tools.trigger();
    
      /* 계획 실행 시 주석 해제 */
      /* bool blocking = true; */
      /* moveit_controller_manager::ExecutionStatus result = moveit_cpp_ptr->execute(plan_solution1.trajectory, blocking, CONTROLLERS); */
    }
    

계획 #1 시각화:

[![../../../_images/moveitcpp_plan1.png](../../../_images/moveitcpp_plan1.png) ](<../../../_images/moveitcpp_plan1.png>)

다음 계획 시작
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    visual_tools.deleteAllMarkers();
    visual_tools.trigger();
    

### 계획 #2[](<moveitcpp_tutorial.md#plan-2> "이 제목으로 링크")

여기서는 moveit::core::RobotState를 사용하여 계획의 현재 상태를 설정합니다.
    
    
    auto start_state = *(moveit_cpp_ptr->getCurrentState());
    geometry_msgs::msg::Pose start_pose;
    start_pose.orientation.w = 1.0;
    start_pose.position.x = 0.55;
    start_pose.position.y = 0.0;
    start_pose.position.z = 0.6;
    
    start_state.setFromIK(joint_model_group_ptr, start_pose);
    
    planning_components->setStartState(start_state);
    

기존에 사용했던 목표를 재사용하여 그에 대한 계획을 세웁니다.
    
    
    auto plan_solution2 = planning_components->plan();
    if (plan_solution2)
    {
      moveit::core::RobotState robot_state(robot_model_ptr);
      moveit::core::robotStateMsgToRobotState(plan_solution2.start_state, robot_state);
    
      visual_tools.publishAxisLabeled(robot_state.getGlobalLinkTransform("panda_link8"), "start_pose");
      visual_tools.publishAxisLabeled(target_pose1.pose, "target_pose");
      visual_tools.publishText(text_pose, "moveit::core::RobotState_Start_State", rvt::WHITE, rvt::XLARGE);
      visual_tools.publishTrajectoryLine(plan_solution2.trajectory, joint_model_group_ptr);
      visual_tools.trigger();
    
      /* 계획 실행 시 주석 해제 */
      /* bool blocking = true; */
      /* moveit_cpp_ptr->execute(plan_solution2.trajectory, blocking, CONTROLLERS); */
    }
    

계획 #2 시각화:

[![../../../_images/moveitcpp_plan2.png](../../../_images/moveitcpp_plan2.png) ](<../../../_images/moveitcpp_plan2.png>)

다음 계획 시작
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    visual_tools.deleteAllMarkers();
    visual_tools.trigger();
    

### 계획 #3[](<moveitcpp_tutorial.md#plan-3> "이 제목으로 링크")

moveit::core::RobotState를 사용하여 계획의 목표를 설정할 수도 있습니다.
    
    
    auto target_state = *robot_start_state;
    geometry_msgs::msg::Pose target_pose2;
    target_pose2.orientation.w = 1.0;
    target_pose2.position.x = 0.55;
    target_pose2.position.y = -0.05;
    target_pose2.position.z = 0.8;
    
    target_state.setFromIK(joint_model_group_ptr, target_pose2);
    
    planning_components->setGoal(target_state);
    

기존에 사용했던 시작 상태를 재사용하여 그에 대한 계획을 세웁니다.
    
    
    auto plan_solution3 = planning_components->plan();
    if (plan_solution3)
    {
      moveit::core::RobotState robot_state(robot_model_ptr);
      moveit::core::robotStateMsgToRobotState(plan_solution3.start_state, robot_state);
    
      visual_tools.publishAxisLabeled(robot_state.getGlobalLinkTransform("panda_link8"), "start_pose");
      visual_tools.publishAxisLabeled(target_pose2, "target_pose");
      visual_tools.publishText(text_pose, "moveit::core::RobotState_Goal_Pose", rvt::WHITE, rvt::XLARGE);
      visual_tools.publishTrajectoryLine(plan_solution3.trajectory, joint_model_group_ptr);
      visual_tools.trigger();
    
      /* 계획 실행 시 주석 해제 */
      /* bool blocking = true; */
      /* moveit_cpp_ptr->execute(plan_solution3.trajectory, blocking, CONTROLLERS); */
    }
    

계획 #3 시각화:

[![../../../_images/moveitcpp_plan3.png](../../../_images/moveitcpp_plan3.png) ](<../../../_images/moveitcpp_plan3.png>)

다음 계획 시작
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    visual_tools.deleteAllMarkers();
    visual_tools.trigger();
    

### 계획 #4[](<moveitcpp_tutorial.md#plan-4> "이 제목으로 링크")

계획의 시작 상태를 로봇의 현재 상태로 설정할 수 있습니다. 팬다 로봇의 그룹 상태 이름을 사용하여 목표를 설정할 수 있습니다. "panda_arm" 계획 그룹에 대한 이름 지정 로봇 상태인 "ready"를 참조하세요. [panda_arm.xacro](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/config/panda_arm.xacro#L13>)
    
    
    /* // 이름 지정 로봇 상태에서 계획의 시작 상태 설정 */
    /* planning_components->setStartState("ready"); // 아직 구현되지 않음 */
    

이름 지정 로봇 상태에서 계획의 목표 상태 설정
    
    
    planning_components->setGoal("ready");
    

다시 말해 기존에 사용했던 시작 상태를 재사용하여 그에 대한 계획을 세웁니다.
    
    
    auto plan_solution4 = planning_components->plan();
    if (plan_solution4)
    {
      moveit::core::RobotState robot_state(robot_model_ptr);
      moveit::core::robotStateMsgToRobotState(plan_solution4.start_state, robot_state);
    
      visual_tools.publishAxisLabeled(robot_state.getGlobalLinkTransform("panda_link8"), "start_pose");
      visual_tools.publishAxisLabeled(robot_start_state->getGlobalLinkTransform("panda_link8"), "target_pose");
      visual_tools.publishText(text_pose, "Goal_Pose_From_Named_State", rvt::WHITE, rvt::XLARGE);
      visual_tools.publishTrajectoryLine(plan_solution4.trajectory, joint_model_group_ptr);
      visual_tools.trigger();
    
      /* 계획 실행 시 주석 해제 */
      /* bool blocking = true; */
      /* moveit_cpp_ptr->execute(plan_solution4.trajectory, blocking, CONTROLLERS); */
    }
    

계획 #4 시각화:

[![../../../_images/moveitcpp_plan4.png](../../../_images/moveitcpp_plan4.png) ](<../../../_images/moveitcpp_plan4.png>)

다음 계획 시작
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    visual_tools.deleteAllMarkers();
    visual_tools.trigger();
    

### 계획 #5[](<moveitcpp_tutorial.md#plan-5> "이 제목으로 링크")

충돌 장면의 객체 주변에서 mouvement 계획을 생성할 수도 있습니다.

먼저 충돌 객체를 생성합니다.
    
    
    moveit_msgs::msg::CollisionObject collision_object;
    collision_object.header.frame_id = "panda_link0";
    collision_object.id = "box";
    
    shape_msgs::msg::SolidPrimitive box;
    box.type = box.BOX;
    box.dimensions = { 0.1, 0.4, 0.1 };
    
    geometry_msgs::msg::Pose box_pose;
    box_pose.position.x = 0.4;
    box_pose.position.y = 0.0;
    box_pose.position.z = 1.0;
    
    collision_object.primitives.push_back(box);
    collision_object.primitive_poses.push_back(box_pose);
    collision_object.operation = collision_object.ADD;
    

계획 장면의 객체 추가
    
    
    {  // PlanningScene 잠금
      planning_scene_monitor::LockedPlanningSceneRW scene(moveit_cpp_ptr->getPlanningSceneMonitorNonConst());
      scene->processCollisionObjectMsg(collision_object);
    }  // PlanningScene 잠금 해제
    planning_components->setStartStateToCurrentState();
    planning_components->setGoal("extended");
    
    auto plan_solution5 = planning_components->plan();
    if (plan_solution5)
    {
      visual_tools.publishText(text_pose, "Planning_Around_Collision_Object", rvt::WHITE, rvt::XLARGE);
      visual_tools.publishTrajectoryLine(plan_solution5.trajectory, joint_model_group_ptr);
      visual_tools.trigger();
    
      /* 계획 실행 시 주석 해제 */
      /* bool blocking = true; */
      /* moveit_cpp_ptr->execute(plan_solution5.trajectory, blocking, CONTROLLERS); */
    }
    

계획 #5 시각화:

[![../../../_images/moveitcpp_plan5.png](../../../_images/moveitcpp_plan5.png) ](<../../../_images/moveitcpp_plan5.png>)

## 런치 파일[](<moveitcpp_tutorial.md#the-launch-file> "이 제목으로 링크")

전체 런치 파일은 [여기에서 GitHub](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/moveit_cpp/launch/moveit_cpp_tutorial.launch.py>)를 확인할 수 있습니다. 이 튜토리얼의 모든 코드는 MoveIt 설정의 일부인 **moveit2_tutorials** 패키지에서 실행할 수 있습니다.
