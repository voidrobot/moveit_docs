---
source: https://moveit.picknik.ai/main/doc/examples/motion_planning_pipeline/motion_planning_pipeline_tutorial.html
---

# Motion Planning Pipeline[](<motion_planning_pipeline_tutorial.md#motion-planning-pipeline> "이 제목으로 링크")

MoveIt에서 모션 플래너는 경로를 계획하도록 설정됩니다. 그러나 종종 모션 계획 요청을 사전 처리하거나 계획된 경로를 사후 처리해야 할 때가 있습니다(예: 시간 매개변수화). 이러한 경우, 모션 플래너와 사전 처리 및 사후 처리 단계를 연결하는 계획 파이프라인을 사용합니다. 사전 및 사후 처리 단계(계획 요청 어댑터라고 함)는 ROS 매개변수 서버에서 이름으로 구성할 수 있습니다. 이 튜토리얼에서는 그러한 계획 파이프라인을 인스턴스화하고 호출하는 C++ 코드를 안내합니다.

## 시작하기[](<motion_planning_pipeline_tutorial.md#getting-started> "이 제목으로 링크")

아직 수행하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 코드 실행하기[](<motion_planning_pipeline_tutorial.md#running-the-code> "이 제목으로 링크")

두 개의 셸을 엽니다. 첫 번째 셸에서 RViz를 시작하고 모든 것이 완전히 로드될 때까지 기다립니다:
    
    
    ros2 launch moveit2_tutorials move_group.launch.py
    

두 번째 셸에서 런치 파일을 실행합니다:
    
    
    ros2 launch moveit2_tutorials motion_planning_pipeline_tutorial.launch.py
    

**참고:** 이 튜토리얼은 데모를 단계별로 진행하기 위해 **RvizVisualToolsGui** 패널을 사용합니다. RViz에 이 패널을 추가하려면 [시각화 튜토리얼](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md#rviz-visual-tools>)의 지침을 따르세요.

잠시 후 RViz 창이 나타나고 이 페이지 상단의 창과 비슷해야 합니다. 데모의 각 단계를 진행하려면 화면 하단의 **RvizVisualToolsGui** 패널에서 **다음** 버튼을 누르거나 화면 상단의 **도구** 패널에서 **키 도구**를 선택한 후 RViz에 포커스를 맞춘 상태에서 키보드의 **N**을 누르세요.

## 예상 출력[](<motion_planning_pipeline_tutorial.md#expected-output> "이 제목으로 링크")

RViz에서 결국 세 개의 궤적이 재생되는 것을 볼 수 있어야 합니다:

>   1. 로봇이 앞쪽에 있는 포즈 목표로 오른팔을 움직입니다,
> 
>   2. 로봇이 오른팔을 측면의 조인트 목표로 움직입니다,
> 
>   3. 로봇이 오른팔을 앞쪽에 있는 원래 포즈 목표로 되돌립니다,
> 
> 


## 전체 코드[](<motion_planning_pipeline_tutorial.md#the-entire-code> "이 제목으로 링크")

전체 코드는 [MoveIt GitHub 프로젝트 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/motion_planning_pipeline>)에서 볼 수 있습니다.

### 시작[](<motion_planning_pipeline_tutorial.md#start> "이 제목으로 링크")

계획 파이프라인을 사용하기 시작하는 설정은 매우 간단합니다. 플래너를 로드하기 전에 RobotModel과 PlanningScene 두 개의 객체가 필요합니다.

[RobotModelLoader](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/robot_model_loader/include/moveit/robot_model_loader/robot_model_loader.hpp>) 객체를 인스턴스화하기 시작합니다. 이 객체는 ROS 매개변수 서버에서 로봇 설명을 찾아서 사용하기 위한 [RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>)을 구성합니다.
    
    
    robot_model_loader::RobotModelLoaderPtr robot_model_loader(
        new robot_model_loader::RobotModelLoader(node, "robot_description"));
    

RobotModelLoader를 사용하여 계획 장면 모니터를 구성할 수 있습니다. 이 모니터는 계획 장면을 생성하고, 계획 장면 차이를 모니터링하며, 차이를 내부 계획 장면에 적용합니다. 그런 다음 startSceneMonitor, startWorldGeometryMonitor 및 startStateMonitor를 호출하여 계획 장면 모니터를 완전히 초기화합니다
    
    
    planning_scene_monitor::PlanningSceneMonitorPtr psm(
        new planning_scene_monitor::PlanningSceneMonitor(node, robot_model_loader));
    
    /* listen for planning scene messages on topic /XXX and apply them to the internal planning scene
                         the internal planning scene accordingly */
    psm->startSceneMonitor();
    /* listens to changes of world geometry, collision objects, and (optionally) octomaps
                                  world geometry, collision objects and optionally octomaps */
    psm->startWorldGeometryMonitor();
    /* listen to joint state updates as well as changes in attached collision objects
                          and update the internal planning scene accordingly*/
    psm->startStateMonitor();
    
    /* We can also use the RobotModelLoader to get a robot model which contains the robot's kinematic information */
    moveit::core::RobotModelPtr robot_model = robot_model_loader->getModel();
    
    /* We can get the most up to date robot state from the PlanningSceneMonitor by locking the internal planning scene
       for reading. This lock ensures that the underlying scene isn't updated while we are reading it's state.
       RobotState's are useful for computing the forward and inverse kinematics of the robot among many other uses */
    moveit::core::RobotStatePtr robot_state(
        new moveit::core::RobotState(planning_scene_monitor::LockedPlanningSceneRO(psm)->getCurrentState()));
    
    /* Create a JointModelGroup to keep track of the current robot pose and planning group. The Joint Model
       group is useful for dealing with one set of joints at a time such as a left arm or a end effector */
    const moveit::core::JointModelGroup* joint_model_group = robot_state->getJointModelGroup("panda_arm");
    

이제 PlanningPipeline 객체를 설정할 수 있습니다. 이 객체는 ROS 매개변수 서버를 사용하여 요청 어댑터 세트와 사용할 계획 플러그인을 결정합니다
    
    
    planning_pipeline::PlanningPipelinePtr planning_pipeline(
        new planning_pipeline::PlanningPipeline(robot_model, node, "ompl"));
    

### 시각화[](<motion_planning_pipeline_tutorial.md#visualization> "이 제목으로 링크")

MoveItVisualTools 패키지는 RViz에서 객체, 로봇 및 궤적을 시각화하고 스크립트의 단계별 내시각과 같은 디버깅 도구를 제공하는 다양한 기능을 제공합니다.
    
    
    namespace rvt = rviz_visual_tools;
    moveit_visual_tools::MoveItVisualTools visual_tools(node, "panda_link0", "move_group_tutorial", psm);
    visual_tools.deleteAllMarkers();
    
    /* Remote control is an introspection tool that allows users to step through a high level script
       via buttons and keyboard shortcuts in RViz */
    visual_tools.loadRemoteControl();
    
    /* RViz provides many types of markers, in this demo we will use text, cylinders, and spheres*/
    Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
    text_pose.translation().z() = 1.75;
    visual_tools.publishText(text_pose, "Motion Planning Pipeline Demo", rvt::WHITE, rvt::XLARGE);
    
    /* Batch publishing is used to reduce the number of messages being sent to RViz for large visualizations */
    visual_tools.trigger();
    
    /* We can also use visual_tools to wait for user input */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to start the demo");
    

### 포즈 목표[](<motion_planning_pipeline_tutorial.md#pose-goal> "이 제목으로 링크")

이제 오른쪽 팔의 엔드 이펙터 원하는 포즈를 입력으로 지정하여 팬더 로봇의 오른쪽 팔에 대한 모션 계획 요청을 생성합니다.
    
    
    planning_interface::MotionPlanRequest req;
    req.pipeline_id = "ompl";
    req.planner_id = "RRTConnectkConfigDefault";
    req.allowed_planning_time = 1.0;
    req.max_velocity_scaling_factor = 1.0;
    req.max_acceleration_scaling_factor = 1.0;
    planning_interface::MotionPlanResponse res;
    geometry_msgs::msg::PoseStamped pose;
    pose.header.frame_id = "panda_link0";
    pose.pose.position.x = 0.3;
    pose.pose.position.y = 0.0;
    pose.pose.position.z = 0.75;
    pose.pose.orientation.w = 1.0;
    

위치는 0.01 m, 방향은 0.01 라디안의 허용 오차가 지정됩니다
    
    
    std::vector<double> tolerance_pose(3, 0.1);
    std::vector<double> tolerance_angle(3, 0.1);
    

[kinematic_constraints](<https://github.com/moveit/moveit2/blob/main/moveit_core/kinematic_constraints/include/moveit/kinematic_constraints/kinematic_constraint.hpp>) 패키지에서 제공하는 헬퍼 함수를 사용하여 제약 조건으로서 요청을 생성합니다.
    
    
    req.group_name = "panda_arm";
    moveit_msgs::msg::Constraints pose_goal =
        kinematic_constraints::constructGoalConstraints("panda_link8", pose, tolerance_pose, tolerance_angle);
    req.goal_constraints.push_back(pose_goal);
    

계획하기 전에 계획 상황을 읽기 전용으로 잠급하여 계획 중에 세계 표현이 수정되지 않도록 해야 합니다
    
    
    {
      planning_scene_monitor::LockedPlanningSceneRO lscene(psm);
      /* Now, call the pipeline and check whether planning was successful. */
      /* Check that the planning was successful */
      if (!planning_pipeline->generatePlan(lscene, req, res) || res.error_code.val != res.error_code.SUCCESS)
      {
        RCLCPP_ERROR(LOGGER, "Could not compute plan successfully");
        rclcpp::shutdown();
        return -1;
      }
    }
    

### 결과 시각화[](<motion_planning_pipeline_tutorial.md#visualize-the-result> "이 제목으로 링크")
    
    
    rclcpp::Publisher<moveit_msgs::msg::DisplayTrajectory>::SharedPtr display_publisher =
        node->create_publisher<moveit_msgs::msg::DisplayTrajectory>("/display_planned_path", 1);
    moveit_msgs::msg::DisplayTrajectory display_trajectory;
    
    /* Visualize the trajectory */
    RCLCPP_INFO(LOGGER, "Visualizing the trajectory");
    moveit_msgs::msg::MotionPlanResponse response;
    res.getMessage(response);
    
    display_trajectory.trajectory_start = response.trajectory_start;
    display_trajectory.trajectory.push_back(response.trajectory);
    display_publisher->publish(display_trajectory);
    visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
    visual_tools.trigger();
    
    /* Wait for user input */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 관절 공간 목표[](<motion_planning_pipeline_tutorial.md#joint-space-goals> "이 제목으로 링크")
    
    
    /* First, set the state in the planning scene to the final state of the last plan */
    robot_state = planning_scene_monitor::LockedPlanningSceneRO(psm)->getCurrentStateUpdated(response.trajectory_start);
    robot_state->setJointGroupPositions(joint_model_group, response.trajectory.joint_trajectory.points.back().positions);
    moveit::core::robotStateToRobotStateMsg(*robot_state, req.start_state);
    

이제 관절 공간 목표를 설정합니다
    
    
    moveit::core::RobotState goal_state(*robot_state);
    std::vector<double> joint_values = { -1.0, 0.7, 0.7, -1.5, -0.7, 2.0, 0.0 };
    goal_state.setJointGroupPositions(joint_model_group, joint_values);
    moveit_msgs::msg::Constraints joint_goal =
        kinematic_constraints::constructGoalConstraints(goal_state, joint_model_group);
    
    req.goal_constraints.clear();
    req.goal_constraints.push_back(joint_goal);
    

계획하기 전에 계획 상황을 읽기 전용으로 잠급하여 계획 중에 세계 표현이 수정되지 않도록 해야 합니다
    
    
    {
      planning_scene_monitor::LockedPlanningSceneRO lscene(psm);
      /* Now, call the pipeline and check whether planning was successful. */
      if (!planning_pipeline->generatePlan(lscene, req, res) || res.error_code.val != res.error_code.SUCCESS)
      {
        RCLCPP_ERROR(LOGGER, "Could not compute plan successfully");
        rclcpp::shutdown();
        return -1;
      }
    }
    /* Visualize the trajectory */
    RCLCPP_INFO(LOGGER, "Visualizing the trajectory");
    res.getMessage(response);
    display_trajectory.trajectory_start = response.trajectory_start;
    display_trajectory.trajectory.push_back(response.trajectory);
    

이제 두 개의 계획된 궤적이 연속해서 표시되어야 합니다
    
    
    display_publisher->publish(display_trajectory);
    visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
    visual_tools.trigger();
    
    /* Wait for user input */
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 계획 요청 어댑터 사용하기[](<motion_planning_pipeline_tutorial.md#using-a-planning-request-adapter> "이 제목으로 링크")

계획 요청 어댑터를 사용하면 계획이 이루어지기 전에 또는 계획이 이루어진 결과 경로 후에 발생해야 하는 일련의 작업을 지정할 수 있습니다
    
    
    /* First, set the state in the planning scene to the final state of the last plan */
    robot_state = planning_scene_monitor::LockedPlanningSceneRO(psm)->getCurrentStateUpdated(response.trajectory_start);
    robot_state->setJointGroupPositions(joint_model_group, response.trajectory.joint_trajectory.points.back().positions);
    moveit::core::robotStateToRobotStateMsg(*robot_state, req.start_state);
    

이제 하나의 조인트를 상한 제한보다 약간 높게 설정합니다
    
    
    const moveit::core::JointModel* joint_model = joint_model_group->getJointModel("panda_joint3");
    const moveit::core::JointModel::Bounds& joint_bounds = joint_model->getVariableBounds();
    std::vector<double> tmp_values(1, 0.0);
    tmp_values[0] = joint_bounds[0].min_position_ - 0.01;
    robot_state->setJointPositions(joint_model, tmp_values);
    
    req.goal_constraints.clear();
    req.goal_constraints.push_back(pose_goal);
    

계획하기 전에 계획 상황을 읽기 전용으로 잠급하여 계획 중에 세계 표현이 수정되지 않도록 해야 합니다
    
    
      {
        planning_scene_monitor::LockedPlanningSceneRO lscene(psm);
        /* Now, call the pipeline and check whether planning was successful. */
        if (!planning_pipeline->generatePlan(lscene, req, res) || res.error_code.val != res.error_code.SUCCESS)
        {
          RCLCPP_ERROR(LOGGER, "Could not compute plan successfully");
          rclcpp::shutdown();
          return -1;
        }
      }
      /* Visualize the trajectory */
      RCLCPP_INFO(LOGGER, "Visualizing the trajectory");
      res.getMessage(response);
      display_trajectory.trajectory_start = response.trajectory_start;
      display_trajectory.trajectory.push_back(response.trajectory);
      /* Now you should see three planned trajectories in series*/
      display_publisher->publish(display_trajectory);
      visual_tools.publishTrajectoryLine(display_trajectory.trajectory.back(), joint_model_group);
      visual_tools.trigger();
    
      /* Wait for user input */
      visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to finish the demo");
    
      RCLCPP_INFO(LOGGER, "Done");
    
      rclcpp::shutdown();
      return 0;
    }
    

## 런치 파일[](<motion_planning_pipeline_tutorial.md#the-launch-file> "이 제목으로 링크")

전체 런치 파일은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/motion_planning_pipeline/launch/motion_planning_pipeline_tutorial.launch.py>)에서 GitHub에서 확인할 수 있습니다. 이 튜토리얼의 모든 코드는 MoveIt 설정의 일부인 moveit_tutorials 패키지에서 컴파일하고 실행할 수 있습니다.
