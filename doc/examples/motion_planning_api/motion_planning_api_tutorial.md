---
source: https://moveit.picknik.ai/main/doc/examples/motion_planning_api/motion_planning_api_tutorial.html
---

# Motion Planning API[](<motion_planning_api_tutorial.md#motion-planning-api> "링크로 이동")

[![../../../_images/motion_planning_api_tutorial_robot_move_arm_1st.png](../../../_images/motion_planning_api_tutorial_robot_move_arm_1st.png) ](<../../../_images/motion_planning_api_tutorial_robot_move_arm_1st.png>)

MoveIt에서 모션 플래너는 플러그인 인프라스트럭처를 사용하여 로드됩니다. 이를 통해 MoveIt은 런타임 시 모션 플래너를 로드할 수 있습니다. 이 예제에서는 이 작업을 수행하기 위해 필요한 C++ 코드를 단계별로 살펴볼 것입니다.

## 시작하기[](<motion_planning_api_tutorial.md#getting-started> "링크로 이동")

이미 하지 않았다면, [시작하기](../tutorials/getting_started/getting_started.md)에서 설명한 단계를 완료했는지 확인하세요.

## 데모 실행[](<motion_planning_api_tutorial.md#running-the-demo> "링크로 이동")

두 개의 셸을 엽니다. 첫 번째 셸에서는 RViz를 시작하고 모든 것이 로드될 때까지 기다립니다:
    
    
    ros2 launch moveit2_tutorials move_group.launch.py
    

두 번째 셸에서는 다음을 실행합니다:
    
    
    ros2 launch moveit2_tutorials motion_planning_api_tutorial.launch.py
    

**참고:** 이 튜토리얼은 데모를 단계별로 진행하기 위해 **RvizVisualToolsGui** 패널을 사용합니다. RViz에 이 패널을 추가하려면 [시각화 튜토리얼](../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md#rviz-visual-tools)의 지침을 따르세요.

잠시 후 RViz 창이 나타났으며 이 페이지 상단의 이미지와 비슷해야 합니다. 데모의 각 단계를 진행하려면 화면 하단의 **RvizVisualToolsGui** 패널에서 **다음** 버튼을 누르거나, 화면 상단의 **도구** 패널에서 **키 도구**를 선택한 다음 RViz에 포커스를 맞춘 상태에서 키보드의 **N**을 누르세요.

## 예상 출력[](<motion_planning_api_tutorial.md#expected-output> "링크로 이동")

RViz에서는 결국 네 개의 궤적이 재생되는 것을 볼 수 있어야 합니다:

>   1. 로봇은 팔로 첫 번째 포즈 목표로 이동합니다,
> 
> [![A](../../../_images/motion_planning_api_tutorial_robot_move_arm_1st.png)](<../../../_images/motion_planning_api_tutorial_robot_move_arm_1st.png>)
> 
>   2. 로봇은 팔로 조인트 목표로 이동합니다,
> 
> [![B](../../../_images/motion_planning_api_tutorial_robot_move_arm_2nd.png)](<../../../_images/motion_planning_api_tutorial_robot_move_arm_2nd.png>)
> 
>   3. 로봇은 팔로 원래의 포즈 목표로 다시 이동합니다,
> 
>   4. 로봇은 엔드 이펙터를 수평으로 유지하면서 새로운 포즈 목표로 팔을 이동시킵니다.
> 
> [![C](../../../_images/motion_planning_api_tutorial_robot_move_arm_3rd.png)](<../../../_images/motion_planning_api_tutorial_robot_move_arm_3rd.png>)
> 
> 


## 전체 코드[](<motion_planning_api_tutorial.md#the-entire-code> "링크로 이동")

전체 코드는 [moveit_tutorials GitHub 프로젝트에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/motion_planning_api>)에서 확인할 수 있습니다.

### 시작[](<motion_planning_api_tutorial.md#start> "링크로 이동")

플래너를 사용하기 시작하는 설정은 довольно 간단합니다. 플래너는 MoveIt에서 플러그인으로 설정되며, ROS pluginlib 인터페이스를 사용하여 사용하려는 어떤 플래너든 로드할 수 있습니다. 플래너를 로드하기 전에, RobotModel과 PlanningScene이라는 두 개의 객체가 필요합니다. 먼저 [RobotModelLoader](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/robot_model_loader/include/moveit/robot_model_loader/robot_model_loader.hpp>) 객체를 인스턴스화하여 ROS 파라미터 서버에서 로봇 설명을 찾고, 우리가 사용할 [RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>)을 구성하도록 합니다.
    
    
    const std::string PLANNING_GROUP = "panda_arm";
    robot_model_loader::RobotModelLoader robot_model_loader(motion_planning_api_tutorial_node, "robot_description");
    const moveit::core::RobotModelPtr& robot_model = robot_model_loader.getModel();
    /* 현재 로봇 자세와 계획 그룹을 추적하기 위해 RobotState와 JointModelGroup을 생성합니다*/
    moveit::core::RobotStatePtr robot_state(new moveit::core::RobotState(robot_model));
    const moveit::core::JointModelGroup* joint_model_group = robot_state->getJointModelGroup(PLANNING_GROUP);
    

[RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>)를 사용하여, 세계의 상태(로봇 포함)를 유지하는 [PlanningScene](<https://github.com/moveit/moveit2/blob/main/moveit_core/planning_scene/include/moveit/planning_scene/planning_scene.hpp>)을 구성할 수 있습니다.
    
    
    planning_scene::PlanningScenePtr planning_scene(new planning_scene::PlanningScene(robot_model));
    

유효한 로봇 상태 구성
    
    
    planning_scene->getCurrentStateNonConst().setToDefaultValues(joint_model_group, "ready");
    

이제 이름을 사용하여 플래너를 로드하기 위한 로더를 구성할 것입니다. 여기서 ROS pluginlib 라이브러리를 사용하고 있음을 주의하세요.
    
    
    std::unique_ptr<pluginlib::ClassLoader<planning_interface::PlannerManager>> planner_plugin_loader;
    planning_interface::PlannerManagerPtr planner_instance;
    std::vector<std::string> planner_plugin_names;
    

ROS 파라미터 서버에서 로드하려는 계획 플러그인의 이름을 가져오고, 모든 예외를 잡으면서 플래너를 로드할 것입니다.
    
    
    if (!motion_planning_api_tutorial_node->get_parameter("ompl.planning_plugins", planner_plugin_names))
      RCLCPP_FATAL(LOGGER, "Could not find planner plugin names");
    try
    {
      planner_plugin_loader.reset(new pluginlib::ClassLoader<planning_interface::PlannerManager>(
          "moveit_core", "planning_interface::PlannerManager"));
    }
    catch (pluginlib::PluginlibException& ex)
    {
      RCLCPP_FATAL(LOGGER, "Exception while creating planning plugin loader %s", ex.what());
    }
    
    if (planner_plugin_names.empty())
    {
      RCLCPP_ERROR(LOGGER,
                   "No planner plugins defined. Please make sure that the planning_plugins parameter is not empty.");
      return -1;
    }
    
    const auto& planner_name = planner_plugin_names.at(0);
    try
    {
      planner_instance.reset(planner_plugin_loader->createUnmanagedInstance(planner_name));
      if (!planner_instance->initialize(robot_model, motion_planning_api_tutorial_node,
                                        motion_planning_api_tutorial_node->get_namespace()))
        RCLCPP_FATAL(LOGGER, "Could not initialize planner instance");
      RCLCPP_INFO(LOGGER, "Using planning interface '%s'", planner_instance->getDescription().c_str());
    }
    catch (pluginlib::PluginlibException& ex)
    {
      const std::vector<std::string>& classes = planner_plugin_loader->getDeclaredClasses();
      std::stringstream ss;
      for (const auto& cls : classes)
        ss << cls << " ";
      RCLCPP_ERROR(LOGGER, "Exception while loading planner '%s': %s\nAvailable plugins: %s", planner_name.c_str(),
                   ex.what(), ss.str().c_str());
    }
    
    moveit::planning_interface::MoveGroupInterface move_group(motion_planning_api_tutorial_node, PLANNING_GROUP);
    

### 시각화[](<motion_planning_api_tutorial.md#visualization> "링크로 이동")

MoveItVisualTools 패키지는 RViz에서 객체, 로봇 및 궤적을 시각화하는 많은 기능을 제공하며, 스크립트의 단계별 내러시션과 같은 디버깅 도구도 제공합니다.
    
    
    namespace rvt = rviz_visual_tools;
    moveit_visual_tools::MoveItVisualTools visual_tools(motion_planning_api_tutorial_node, "panda_link0",
                                                        "move_group_tutorial", move_group.getRobotModel());
    visual_tools.enableBatchPublishing();
    visual_tools.deleteAllMarkers();  // clear all old markers
    visual_tools.trigger();
    
    /* 원격 제어는 버튼과 RViz에서의 키보드 단축키를 통해 높은 레벨의 스크립트를 단계별로 진행할 수 있게 하는 내러시션 도구입니다 */
    visual_tools.loadRemoteControl();
    
    /* RViz는 많은 유형의 마커를 제공하며, 이 데모에서는 텍스트, 원통 및 구체를 사용합니다*/
    Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
    text_pose.translation().z() = 1.75;
    visual_tools.publishText(text_pose, "Motion Planning API Demo", rvt::WHITE, rvt::XLARGE);
    
    /* 대량 publicados는 큰 시각화에 대해 RViz로 전송되는 메시지 수를 줄이기 위해 사용됩니다 */
    visual_tools.trigger();
    
    /* visual_tools를 사용하여 사용자 입력을 기다릴 수도 있습니다 */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to start the demo");
    

### 포즈 목표[](<motion_planning_api_tutorial.md#pose-goal> "링크로 이동")

이제 판다의 팔을 위한 모션 플랜 요청을 생성하고, 엔드 이펙터의 원하는 포즈를 입력으로 지정할 것입니다.
    
    
    visual_tools.trigger();
    planning_interface::MotionPlanRequest req;
    planning_interface::MotionPlanResponse res;
    geometry_msgs::msg::PoseStamped pose;
    pose.header.frame_id = "panda_link0";
    pose.pose.position.x = 0.3;
    pose.pose.position.y = 0.4;
    pose.pose.position.z = 0.75;
    pose.pose.orientation.w = 1.0;
    

위치는 0.01 m, 방향은 0.01 라디안의 허용 오차가 지정됩니다
    
    
    std::vector<double> tolerance_pose(3, 0.01);
    std::vector<double> tolerance_angle(3, 0.01);
    

[kinematic_constraints](<https://github.com/moveit/moveit2/blob/main/moveit_core/kinematic_constraints/include/moveit/kinematic_constraints/kinematic_constraint.hpp>) 패키지에서 제공하는 헬퍼 함수를 사용하여 제약 조건으로서 요청을 생성할 것입니다.
    
    
    moveit_msgs::msg::Constraints pose_goal =
        kinematic_constraints::constructGoalConstraints("panda_link8", pose, tolerance_pose, tolerance_angle);
    
    req.group_name = PLANNING_GROUP;
    req.goal_constraints.push_back(pose_goal);
    

작업 공간 경계 정의
    
    
    req.workspace_parameters.min_corner.x = req.workspace_parameters.min_corner.y =
        req.workspace_parameters.min_corner.z = -5.0;
    req.workspace_parameters.max_corner.x = req.workspace_parameters.max_corner.y =
        req.workspace_parameters.max_corner.z = 5.0;
    

이제 장면, 요청 및 응답을 캡슐화하는 계획 컨텍스트를 구성합니다. 이 계획 컨텍스트를 사용하여 플래너를 호출합니다
    
    
    planning_interface::PlanningContextPtr context =
        planner_instance->getPlanningContext(planning_scene, req, res.error_code);
    
    if (!context)
    {
      RCLCPP_ERROR(LOGGER, "Failed to create planning context");
      return -1;
    }
    context->solve(res);
    if (res.error_code.val != res.error_code.SUCCESS)
    {
      RCLCPP_ERROR(LOGGER, "Could not compute plan successfully");
      return -1;
    }
    

### 결과 시각화[](<motion_planning_api_tutorial.md#visualize-the-result> "링크로 이동")
    
    
    std::shared_ptr<rclcpp::Publisher<moveit_msgs::msg::DisplayTrajectory>> display_publisher =
        motion_planning_api_tutorial_node->create_publisher<moveit_msgs::msg::DisplayTrajectory>("/display_planned_path",
                                                                                                 1);
    moveit_msgs::msg::DisplayTrajectory display_trajectory;
    
    /* 궤적 시각화 */
    moveit_msgs::msg::MotionPlanResponse response;
    res.getMessage(response);
    
    display_trajectory.trajectory_start = response.trajectory_start;
    display_trajectory.trajectory.push_back(response.trajectory);
    visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
    visual_tools.trigger();
    display_publisher->publish(display_trajectory);
    
    /* 마지막 계획의 최종 상태로 계획 장면의 상태를 설정합니다 */
    robot_state->setJointGroupPositions(joint_model_group, response.trajectory.joint_trajectory.points.back().positions);
    planning_scene->setCurrentState(*robot_state.get());
    

목표 상태 표시
    
    
    visual_tools.publishAxisLabeled(pose.pose, "goal_1");
    visual_tools.publishText(text_pose, "Pose Goal (1)", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    
    /* 사용자 입력을 기다리기 위해 visual_tools를 사용할 수도 있습니다 */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 관절 공간 목표[](<motion_planning_api_tutorial.md#joint-space-goals> "링크로 이동")

이제 관절 공간 목표를 설정합니다
    
    
    moveit::core::RobotState goal_state(robot_model);
    std::vector<double> joint_values = { -1.0, 0.7, 0.7, -1.5, -0.7, 2.0, 0.0 };
    goal_state.setJointGroupPositions(joint_model_group, joint_values);
    moveit_msgs::msg::Constraints joint_goal =
        kinematic_constraints::constructGoalConstraints(goal_state, joint_model_group);
    req.goal_constraints.clear();
    req.goal_constraints.push_back(joint_goal);
    

플래너를 호출하고 궤적을 시각화
    
    
    /* 계획 컨텍스트를 다시 구성합니다 */
    context = planner_instance->getPlanningContext(planning_scene, req, res.error_code);
    /* 플래너 호출 */
    context->solve(res);
    /* 계획이 성공했는지 확인 */
    if (res.error_code.val != res.error_code.SUCCESS)
    {
      RCLCPP_ERROR(LOGGER, "Could not compute plan successfully");
      return -1;
    }
    /* 궤적 시각화 */
    res.getMessage(response);
    display_trajectory.trajectory.push_back(response.trajectory);
    
    /* 이제 두 개의 계획된 궤적이 연속으로 보여야 합니다*/
    visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
    visual_tools.trigger();
    display_publisher->publish(display_trajectory);
    
    /* 더 많은 목표를 추가하겠습니다. 하지만 먼저, 계획 장면의 상태를 마지막 계획의 최종 상태로 설정합니다 */
    robot_state->setJointGroupPositions(joint_model_group, response.trajectory.joint_trajectory.points.back().positions);
    planning_scene->setCurrentState(*robot_state.get());
    

목표 상태 표시
    
    
    visual_tools.publishAxisLabeled(pose.pose, "goal_2");
    visual_tools.publishText(text_pose, "Joint Space Goal (2)", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    
    /* 사용자 입력 대기 */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    
    /* 이제, 방향 제한된 계획을 위해 첫 번째 목표로 다시 이동합니다 */
    req.goal_constraints.clear();
    req.goal_constraints.push_back(pose_goal);
    context = planner_instance->getPlanningContext(planning_scene, req, res.error_code);
    context->solve(res);
    res.getMessage(response);
    
    display_trajectory.trajectory.push_back(response.trajectory);
    visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
    visual_tools.trigger();
    display_publisher->publish(display_trajectory);
    
    /* 계획 장면의 상태를 마지막 계획의 최종 상태로 설정 */
    robot_state->setJointGroupPositions(joint_model_group, response.trajectory.joint_trajectory.points.back().positions);
    planning_scene->setCurrentState(*robot_state.get());
    

목표 상태 표시
    
    
    visual_tools.trigger();
    
    /* 사용자 입력 대기 */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 경로 제한 추가[](<motion_planning_api_tutorial.md#adding-path-constraints> "링크로 이동")

다시 새로운 포즈 목표를 추가해 보겠습니다. 이번에는 이동에 경로 제한도 추가할 것입니다.
    
    
    /* 새로운 포즈 목표를 생성해 봅시다 */
    
    pose.pose.position.x = 0.32;
    pose.pose.position.y = -0.25;
    pose.pose.position.z = 0.65;
    pose.pose.orientation.w = 1.0;
    moveit_msgs::msg::Constraints pose_goal_2 =
        kinematic_constraints::constructGoalConstraints("panda_link8", pose, tolerance_pose, tolerance_angle);
    
    /* 이제 이 새로운 포즈 목표로 이동해 보겠습니다*/
    req.goal_constraints.clear();
    req.goal_constraints.push_back(pose_goal_2);
    
    /* 하지만, 이동에 경로 제한을 가해 보겠습니다.
       여기서는 엔드 이펙터가 수평을 유지하도록 요청하고 있습니다*/
    geometry_msgs::msg::QuaternionStamped quaternion;
    quaternion.header.frame_id = "panda_link0";
    req.path_constraints = kinematic_constraints::constructGoalConstraints("panda_link8", quaternion);
    

경로 제한을 적용하면 플래너는 엔드 이펙터의 가능한 위치 공간(로봇의 작업 공간)에서 추론해야 하므로, 허용되는 계획 볼륨의 경계를 지정해야 합니다. 참고: 기본 경계는 WorkspaceBounds 요청 어댑터(OMPL 파이프라인의 일부이지만 이 예제에서는 사용되지 않음)에서 자동으로 채워집니다. 여기서는 팔을 위한 접근 가능한 공간을 확실히 포함하는 경계를 사용합니다. 이는 팔을 계획할 때 이 볼륨 내에서 샘플링이 수행되지 않기 때문에 문제가 되지 않습니다; 경계는 샘플된 구성이 유효한지 판단하는 데만 사용됩니다.
    
    
    req.workspace_parameters.min_corner.x = req.workspace_parameters.min_corner.y =
        req.workspace_parameters.min_corner.z = -2.0;
    req.workspace_parameters.max_corner.x = req.workspace_parameters.max_corner.y =
        req.workspace_parameters.max_corner.z = 2.0;
    

지금까지 생성된 모든 계획을 호출하고 시각화
    
    
    context = planner_instance->getPlanningContext(planning_scene, req, res.error_code);
    context->solve(res);
    res.getMessage(response);
    display_trajectory.trajectory.push_back(response.trajectory);
    visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
    visual_tools.trigger();
    display_publisher->publish(display_trajectory);
    
    /* 마지막 계획의 최종 상태로 계획 장면의 상태를 설정 */
    robot_state->setJointGroupPositions(joint_model_group, response.trajectory.joint_trajectory.points.back().positions);
    planning_scene->setCurrentState(*robot_state.get());
    

목표 상태 표시
    
    
    visual_tools.publishAxisLabeled(pose.pose, "goal_3");
    visual_tools.publishText(text_pose, "Orientation Constrained Motion Plan (3)", rvt::WHITE, rvt::XLARGE);
    visual_tools.trigger();
    

## 런치 파일[](<motion_planning_api_tutorial.md#the-launch-file> "링크로 이동")

전체 런치 파일은 [GitHub에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/motion_planning_api/launch/motion_planning_api_tutorial.launch.py>)에서 확인할 수 있습니다. 이 튜토리얼의 모든 코드는 moveit_tutorials 패키지에서 컴파일하고 실행할 수 있습니다.
