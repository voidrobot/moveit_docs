---
source: https://moveit.picknik.ai/main/doc/how_to_guides/kinematics_cost_function/kinematics_cost_function_tutorial.html
---

# Kinematics 비용 함수[](<kinematics_cost_function_tutorial.md#kinematics-cost-functions> "링크: 이 제목으로")

목표 포즈 또는 카르테시안 경로 목표에 대한 IK 솔루션을 쿼리할 때, 솔루션의 적합성을 평가하는 데 사용될 _비용 함수_를 지정할 수 있습니다.

## 시작하기[](<kinematics_cost_function_tutorial.md#getting-started> "링크: 이 제목으로")

아직 수행하지 않았다면, [시작하기](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

이 튜토리얼은 [bio_ik](<https://github.com/PickNikRobotics/bio_ik>)를 역운동학 플러그인으로 사용해야 합니다. 먼저, 워크스페이스의 **src** 디렉터리에 이 저장소의 "ros2" 브랜치를 클론하세요:
    
    
    git clone -b ros2 https://github.com/PickNikRobotics/bio_ik.git
    

그런 다음, 작업 공간의 `moveit_resources/panda_moveit_config/config/kinematics.yaml`에 다음을 복사하여 판다 로봇의 키네матикс 플러그인을 변경하세요:
    
    
    panda_arm:
        kinematics_solver: bio_ik/BioIKKinematicsPlugin
        kinematics_solver_search_resolution: 0.005
        kinematics_solver_timeout: 0.005
        kinematics_solver_attempts: 1
        mode: gd_c # 경사하강 솔버 사용
    

이러한 변경 후 워크스페이스를 다시 빌드하세요:
    
    
    colcon build --mixin release
    

## 코드 실행[](<kinematics_cost_function_tutorial.md#running-the-code> "링크: 이 제목으로")

두 개의 셸을 엽니다. 첫 번째 셸에서 RViz를 시작하고 모든 것이 로드될 때까지 기다리세요:
    
    
    ros2 launch moveit2_tutorials move_group.launch.py
    

두 번째 셸에서 튜토리얼 런치 파일을 실행하세요:
    
    
    ros2 launch moveit2_tutorials kinematics_cost_function_tutorial.launch.py
    

각 데모 단계를 진행하려면 화면 하단의 **RvizVisualToolsGui** 패널에서 **다음** 버튼을 누르거나, 화면 상단의 **도구** 패널에서 **키 도구**를 선택한 후 RViz에 포커스가 맞춰진 상태에서 키보드의 **0**을 누르세요.

## 예상 출력[](<kinematics_cost_function_tutorial.md#expected-output> "링크: 이 제목으로")

RViz에서 다음을 확인할 수 있어야 합니다:
    

  1. 로봇은 오른쪽에 있는 목표 포즈로 팔을 움직입니다. 비용 함수를 지정했을 때와 지정하지 않았을 때의 관절 이동의 L2 노름이 튜토리얼 터미널에 기록됩니다.

  2. 로봇은 왼쪽에 있는 목표 포즈까지 직선 카르테시안 이동으로 팔을 움직입니다.




## 전체 코드[](<kinematics_cost_function_tutorial.md#the-entire-code> "링크: 이 제목으로")

전체 코드는 [MoveIt GitHub 프로젝트에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/kinematics_cost_function/src/kinematics_cost_function_tutorial.cpp>)에서 확인할 수 있습니다. 다음으로, 코드를 조각별로 단계별로 살펴보며 기능을 설명하겠습니다.

### 설정[](<kinematics_cost_function_tutorial.md#setup> "링크: 이 제목으로")

MoveIt은 "플래닝 그룹"이라고 하는 조인트 집합에서 작동하며, 이를 `JointModelGroup` 객체에 저장합니다. MoveIt 전체에서 "플래닝 그룹"과 "조인트 모델 그룹"이라는 용어는 교환 가능하게 사용됩니다.
    
    
    static const std::string PLANNING_GROUP = "panda_arm";
    

[MoveGroupInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning_interface/move_group_interface/include/moveit/move_group_interface/move_group_interface.hpp>) 클래스는 계획하려는 컨트롤할 플래닝 그룹의 이름만으로 쉽게 설정할 수 있습니다.
    
    
    moveit::planning_interface::MoveGroupInterface move_group(node, PLANNING_GROUP);
    

성능 향상을 위해 원시 포인터가 플래닝 그룹을 참조하는 데 자주 사용됩니다.
    
    
    const moveit::core::JointModelGroup* joint_model_group =
        move_group.getCurrentState()->getJointModelGroup(PLANNING_GROUP);
    

### 시각화[](<kinematics_cost_function_tutorial.md#visualization> "링크: 이 제목으로")
    
    
    namespace rvt = rviz_visual_tools;
    moveit_visual_tools::MoveItVisualTools visual_tools(node, "panda_link0", "move_group_tutorial",
                                                        move_group.getRobotModel());
    
    visual_tools.deleteAllMarkers();
    visual_tools.loadRemoteControl();
    
    Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
    text_pose.translation().z() = 1.0;
    visual_tools.publishText(text_pose, "KinematicsCostFn_Demo", rvt::WHITE, rvt::XLARGE);
    
    visual_tools.trigger();
    

### 데모 시작[](<kinematics_cost_function_tutorial.md#start-the-demo> "링크: 이 제목으로")
    
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to start the demo");
    

### 비용 함수 사용한 IK 솔루션 계산[](<kinematics_cost_function_tutorial.md#computing-ik-solutions-with-cost-functions> "링크: 이 제목으로")

목표 포즈에 대한 IK 솔루션을 계산할 때, 특정 솔루션의 "적합성"을 평가하는 데 사용될 비용 함수를 지정할 수 있습니다. 이 튜토리얼을 작성하는 시점에서 이는 bio_ik 키네матикс 플러그인에서만 지원됩니다.

시작하기 위해 현재 로봇의 상태를 참조하는 두 개의 포인터를 생성합니다. RobotState 객체는 현재 위치/속도/가속도 데이터를 모두 포함합니다. 두 개의 복사본을 만들어 비용 함수를 포함하거나 포함하지 않은 IK 호출 사이의 차이를 테스트할 수 있습니다.
    
    
    moveit::core::RobotStatePtr current_state = move_group.getCurrentState(10);
    moveit::core::RobotStatePtr copy_state = move_group.getCurrentState(10);
    

나중에 성능을 평가하기 위해 시작 관절 위치를 저장합니다.
    
    
    std::vector<double> start_joint_positions;
    current_state->copyJointGroupPositions(joint_model_group, start_joint_positions);
    

IK를 풀고자 하는 목표 포즈를 설정합니다.
    
    
    geometry_msgs::msg::Pose target_pose;
    target_pose.orientation.w = 1.0;
    target_pose.position.x = 0.28;
    target_pose.position.y = -0.2;
    target_pose.position.z = 0.5;
    
    moveit::core::GroupStateValidityCallbackFn callback_fn;
    

비용 함수는 일반적으로 근사 IK 솔루션을 수용해야 합니다.
    
    
    kinematics::KinematicsQueryOptions opts;
    opts.return_approximate_solution = true;
    

우리의 비용 함수는 최소 관절 이동을 최적화합니다. 주의할 점은 이것이 IK 호출에 직접 전달하는 비용 함수가 아니라, 솔루션을 평가하는 데에도 사용할 수 있는 헬퍼 함수라는 것입니다.
    
    
    const auto compute_l2_norm = [](std::vector<double> solution, std::vector<double> start) {
      double sum = 0.0;
      for (size_t ji = 0; ji < solution.size(); ji++)
      {
        double d = solution[ji] - start[ji];
        sum += d * d;
      }
      return sum;
    };
    

비용 함수의 가중치는 종종 튜닝이 필요합니다. 솔루션 포즈의 정확도와 IK 솔버가 비용 함수를 따르는 정도 사이의 트레이드오프가 존재합니다.
    
    
    const double weight = 0.0005;
    const auto cost_fn = [&weight, &compute_l2_norm](const geometry_msgs::msg::Pose& /*goal_pose*/,
                                                     const moveit::core::RobotState& solution_state,
                                                     moveit::core::JointModelGroup const* jmg,
                                                     const std::vector<double>& seed_state) {
      std::vector<double> proposed_joint_positions;
      solution_state.copyJointGroupPositions(jmg, proposed_joint_positions);
      double cost = compute_l2_norm(proposed_joint_positions, seed_state);
      return weight * cost;
    };
    

이제 동일한 포즈에 대해 IK 솔루션을 두 번 요청합니다. 한 번은 비용 함수와 함께, 한 번은 비용 함수 없이요.
    
    
    current_state->setFromIK(joint_model_group, target_pose, 0.0 /* timeout */, callback_fn, opts, cost_fn);
    copy_state->setFromIK(joint_model_group, target_pose, 0.0 /* timeout */, callback_fn, opts);
    
    std::vector<double> solution;
    current_state->copyJointGroupPositions(joint_model_group, solution);
    
    std::vector<double> solution_no_cost_fn;
    copy_state->copyJointGroupPositions(joint_model_group, solution_no_cost_fn);
    

이제 앞서 만든 헬퍼 함수를 사용하여 비용 함수의 효과를 평가할 수 있습니다.
    
    
    double l2_solution = compute_l2_norm(solution, start_joint_positions);
    RCLCPP_INFO_STREAM(LOGGER, "L2 norm of the solution WITH a cost function is " << l2_solution);
    l2_solution = compute_l2_norm(solution_no_cost_fn, start_joint_positions);
    RCLCPP_INFO_STREAM(LOGGER, "L2 norm of the solution WITHOUT a cost function is " << l2_solution);
    

솔루션에 만족하면 이를 관절 값 타겟으로 설정할 수 있습니다.
    
    
    move_group.setJointValueTarget(solution);
    

허용되는 최대 속도와 가속도를 최대값의 5%로 낮춥니다. 기본값은 10% (0.1)입니다. 로봇의 moveit_config의 joint_limits.yaml 파일에서 기본 설정을 선호하는 값으로 설정하거나, 로봇을 더 빠르게 움직여야 하는 경우 코드에서 명시적인 요인을 설정할 수 있습니다.
    
    
    move_group.setMaxVelocityScalingFactor(0.05);
    move_group.setMaxAccelerationScalingFactor(0.05);
    
    moveit::planning_interface::MoveGroupInterface::Plan my_plan;
    bool success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);
    RCLCPP_INFO(LOGGER, "Visualizing plan 1 (joint space goal with cost function) %s", success ? "" : "FAILED");
    

RViz에서 플랜을 시각화합니다:
    
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishAxisLabeled(target_pose, "goal_pose");
    visual_tools.publishText(text_pose, "Joint_Space_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    

움직임을 실행하고 싶다면 주석 해제하세요:
    
    
    /*
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to execute the motion");
    move_group.execute(my_plan);
    */
    
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue.");
    

카르테시안 경로를 따라야 하는 로봇 궤적을 계산할 때도 비용 함수를 지정할 수 있습니다. 먼저, 이전 동작 계획이 실행되었다면 여전히 이동할 위치가 있도록 경로 끝의 목표 포즈를 변경해 보겠습니다.
    
    
    target_pose.position.y += 0.4;
    target_pose.position.z -= 0.1;
    target_pose.orientation.w = 0;
    target_pose.orientation.x = -1.0;
    Eigen::Isometry3d target;
    tf2::fromMsg(target_pose, target);
    
    auto start_state = move_group.getCurrentState(10.0);
    std::vector<moveit::core::RobotStatePtr> traj;
    moveit::core::MaxEEFStep max_eef_step(0.01, 0.1);
    moveit::core::CartesianPrecision cartesian_precision{ .translational = 0.001,
                                                          .rotational = 0.01,
                                                          .max_resolution = 1e-3 };
    

경로의 목표 포즈인 `target`로 향하는 여러 웨이포인트를 포함하는 궤적 `traj`가 `computeCartesianPath`에 전달됩니다. 각 웨이포인트에 대해 주어진 비용 함수를 사용해 IK 솔버가 쿼리됩니다.
    
    
    const auto frac = moveit::core::CartesianInterpolator::computeCartesianPath(
        start_state.get(), joint_model_group, traj, joint_model_group->getLinkModel("panda_link8"), target, true,
        max_eef_step, cartesian_precision, callback_fn, opts, cost_fn);
    
    RCLCPP_INFO(LOGGER, "Computed %f percent of cartesian path.", frac.value * 100.0);
    

카르테시안 경로의 포인트를 계산한 후에는 실행에 사용할 타임스탬프를 각 포인트에 추가해야 합니다.
    
    
    robot_trajectory::RobotTrajectory rt(start_state->getRobotModel(), PLANNING_GROUP);
    for (const moveit::core::RobotStatePtr& traj_state : traj)
      rt.addSuffixWayPoint(traj_state, 0.0);
    trajectory_processing::TimeOptimalTrajectoryGeneration time_param;
    time_param.computeTimeStamps(rt, 1.0);
    
    moveit_msgs::msg::RobotTrajectory rt_msg;
    rt.getRobotTrajectoryMsg(rt_msg);
    
    visual_tools.deleteAllMarkers();
    visual_tools.publishTrajectoryLine(rt, joint_model_group);
    visual_tools.publishText(text_pose, "Cartesian_Path_Goal", rvt::WHITE, rvt::XLARGE);
    visual_tools.publishAxisLabeled(target_pose, "cartesian_goal_pose");
    visual_tools.trigger();
    

타임스탬프를 계산한 후에는 이동 그룹에 궤적을 전달하여 실행할 수 있습니다.
    
    
    move_group.execute(rt_msg);
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to end the demo.");
    

## 런치 파일[](<kinematics_cost_function_tutorial.md#the-launch-file> "링크: 이 제목으로")

전체 런치 파일은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/kinematics_cost_function/launch/kinematics_cost_function_tutorial.launch.py>)에 있습니다. GitHub에서. 이 튜토리얼의 모든 코드는 MoveIt 설정의 일부인 **moveit2_tutorials** 패키지에서 실행할 수 있습니다.
