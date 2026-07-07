---
source: https://moveit.picknik.ai/main/doc/examples/planning_scene/planning_scene_tutorial.html
---

# Planning Scene[](<planning_scene_tutorial.md#planning-scene> "Link to this heading")

[PlanningScene](<https://github.com/moveit/moveit2/blob/main/moveit_core/planning_scene/include/moveit/planning_scene/planning_scene.hpp>) 클래스는 충돌 검사와 제약 조건 검사에 주로 사용하는 인터페이스를 제공합니다. 이 튜토리얼에서는 이 클래스의 C++ 인터페이스를 탐색합니다.

## 시작하기[](<planning_scene_tutorial.md#getting-started> "Link to this heading")

아직 수행하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 전체 코드[](<planning_scene_tutorial.md#the-entire-code> "Link to this heading")

전체 코드는 [MoveIt GitHub 프로젝트의 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/planning_scene>)에서 확인할 수 있습니다.

### 설정[](<planning_scene_tutorial.md#setup> "Link to this heading")

[PlanningScene](<https://github.com/moveit/moveit2/blob/main/moveit_core/planning_scene/include/moveit/planning_scene/planning_scene.hpp>) 클래스는 [RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>) 또는 URDF와 SRDF를 사용하여 쉽게 설정하고 구성할 수 있습니다. 그러나 이는 PlanningScene을 인스턴스화하는 권장 방식이 아닙니다. [PlanningSceneMonitor](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/planning_scene_monitor/include/moveit/planning_scene_monitor/planning_scene_monitor.hpp>)은 로봇의 관절과 센서 데이터를 사용하여 현재 계획 장면을 생성하고 유지하는 권장 방법입니다(다음 튜토리얼에서 자세히 다룸). 이 튜토리얼에서는 PlanningScene 클래스를 직접 인스턴스화하지만, 이 인스턴스화 방식은 설명 목적에만 사용됩니다.
    
    
    robot_model_loader::RobotModelLoader robot_model_loader(planning_scene_tutorial_node, "robot_description");
    const moveit::core::RobotModelPtr& kinematic_model = robot_model_loader.getModel();
    planning_scene::PlanningScene planning_scene(kinematic_model);
    

### 충돌 검사[](<planning_scene_tutorial.md#collision-checking> "Link to this heading")

#### 자체 충돌 검사[](<planning_scene_tutorial.md#self-collision-checking> "Link to this heading")

먼저 현재 상태의 로봇이 _자체 충돌_ 상태인지 확인합니다. 즉, 현재 로봇 구성으로 로봇의 부품들이 서로 충돌하는지 확인합니다. 이를 위해 [CollisionRequest](<https://github.com/moveit/moveit2/blob/main/moveit_core/collision_detection/include/moveit/collision_detection/collision_common.hpp>) 객체와 [CollisionResult](<https://github.com/moveit/moveit2/blob/main/moveit_core/collision_detection/include/moveit/collision_detection/collision_common.hpp>) 객체를 생성하고 충돌 검사 함수에 전달합니다. 결과에서 로봇이 자체 충돌 상태인지 여부를 확인할 수 있습니다. 자체 충돌 검사는 로봇의 _패딩되지 않은_ 버전을 사용하며, 즉 URDF에 제공된 충돌 메시를 직접 사용하고 추가 패딩을 더하지 않습니다.
    
    
    collision_detection::CollisionRequest collision_request;
    collision_detection::CollisionResult collision_result;
    planning_scene.checkSelfCollision(collision_request, collision_result);
    RCLCPP_INFO_STREAM(LOGGER, "Test 1: Current state is " << (collision_result.collision ? "in" : "not in")
                                                           << " self collision");
    

#### 상태 변경[](<planning_scene_tutorial.md#change-the-state> "Link to this heading")

이제 로봇의 현재 상태를 변경해 보겠습니다. 계획 장면은 현재 상태를 내부적으로 유지합니다. 이를 참조로 가져와 변경한 후, 새로운 로봇 구성에 대해 충돌 검사를 수행할 수 있습니다. 특히 새로운 충돌 검사 요청 전에 충돌_result를 초기화해야 함에 유의하세요.
    
    
    moveit::core::RobotState& current_state = planning_scene.getCurrentStateNonConst();
    current_state.setToRandomPositions();
    collision_result.clear();
    planning_scene.checkSelfCollision(collision_request, collision_result);
    RCLCPP_INFO_STREAM(LOGGER, "Test 2: Current state is " << (collision_result.collision ? "in" : "not in")
                                                           << " self collision");
    

#### 그룹에 대한 검사[](<planning_scene_tutorial.md#checking-for-a-group> "Link to this heading")

이제 팬더 로봇의 손만 충돌 검사를 수행해 보겠습니다. 즉, 손과 로봇 몸의 다른 부분 사이에 충돌이 있는지 확인합니다. 충돌 요청에 그룹 이름 "hand"을 추가하여 이를 구체적으로 요청할 수 있습니다.
    
    
    collision_request.group_name = "hand";
    current_state.setToRandomPositions();
    collision_result.clear();
    planning_scene.checkSelfCollision(collision_request, collision_result);
    RCLCPP_INFO_STREAM(LOGGER, "Test 3: Current state is " << (collision_result.collision ? "in" : "not in")
                                                           << " self collision");
    

#### 연락처 정보 얻기[](<planning_scene_tutorial.md#getting-contact-information> "Link to this heading")

먼저 팬더 팔을 내부(자체) 충돌이 발생하는 위치로 수동으로 설정합니다. 이 상태는 실제로 팬더의 관절 한계를 벗어나 있으며, 이를 직접 확인할 수도 있습니다.
    
    
    std::vector<double> joint_values = { 0.0, 0.0, 0.0, -2.9, 0.0, 1.4, 0.0 };
    const moveit::core::JointModelGroup* joint_model_group = current_state.getJointModelGroup("panda_arm");
    current_state.setJointGroupPositions(joint_model_group, joint_values);
    RCLCPP_INFO_STREAM(LOGGER, "Test 4: Current state is "
                                   << (current_state.satisfiesBounds(joint_model_group) ? "valid" : "not valid"));
    

이제 팬더 팔의 특정 구성에서 발생할 수 있는 충돌에 대한 연락처 정보를 얻을 수 있습니다. 충돌 요청의 적절한 필드를 채우고 반환할 최대 연락처 수를 큰 숫자로 지정하여 연락처 정보를 요청할 수 있습니다.
    
    
    collision_request.contacts = true;
    collision_request.max_contacts = 1000;
    
    
    
    collision_result.clear();
    planning_scene.checkSelfCollision(collision_request, collision_result);
    RCLCPP_INFO_STREAM(LOGGER, "Test 5: Current state is " << (collision_result.collision ? "in" : "not in")
                                                           << " self collision");
    collision_detection::CollisionResult::ContactMap::const_iterator it;
    for (it = collision_result.contacts.begin(); it != collision_result.contacts.end(); ++it)
    {
      RCLCPP_INFO(LOGGER, "Contact between: %s and %s", it->first.first.c_str(), it->first.second.c_str());
    }
    

#### 허용 충돌 행렬 수정[](<planning_scene_tutorial.md#modifying-the-allowed-collision-matrix> "Link to this heading")

[허용 충돌 행렬](<https://github.com/moveit/moveit2/blob/main/moveit_core/collision_detection/include/moveit/collision_detection/collision_matrix.hpp>)(ACM)은 충돌 세계에 특정 객체 사이의 충돌을 무시하도록 알리는 메커니즘을 제공합니다. 즉, 로봇의 두 부분과 세계의 객체 사이의 충돌을 무시하도록 할 수 있습니다. 위에서 보고된 링크 사이의 모든 충돌을 무시하도록 충돌 검사기에 지시할 수 있습니다. 즉, 링크가 실제로 충돌 상태이더라도 충돌 검사기는 이러한 충돌을 무시하고 해당 로봇 상태에 대해 충돌하지 않음을 반환합니다.

또한 이 예시에서 허용 충돌 행렬과 현재 상태의 복사본을 만들어 충돌 검사 함수에 전달하는 방법에 유의하세요.
    
    
    collision_detection::AllowedCollisionMatrix acm = planning_scene.getAllowedCollisionMatrix();
    moveit::core::RobotState copied_state = planning_scene.getCurrentState();
    
    collision_detection::CollisionResult::ContactMap::const_iterator it2;
    for (it2 = collision_result.contacts.begin(); it2 != collision_result.contacts.end(); ++it2)
    {
      acm.setEntry(it2->first.first, it2->first.second, true);
    }
    collision_result.clear();
    planning_scene.checkSelfCollision(collision_request, collision_result, copied_state, acm);
    RCLCPP_INFO_STREAM(LOGGER, "Test 6: Current state is " << (collision_result.collision ? "in" : "not in")
                                                           << " self collision");
    

#### 전체 충돌 검사[](<planning_scene_tutorial.md#full-collision-checking> "Link to this heading")

지금까지 자체 충돌 검사를 수행해 왔지만, 대신 `checkCollision` 함수를 사용하여 자체 충돌과 환경과의 충돌(현재 환경은 비어 있음)을 모두 확인할 수 있습니다. 이는 플래너에서 가장 자주 사용할 충돌 검사 함수 세트입니다. 환경과의 충돌 검사는 로봇의 _패딩된_ 버전을 사용한다는 점을 유의하세요. 패딩은 로봇이 환경의 장애물로부터 더 멀리 떨어져 있도록 도와줍니다.
    
    
    collision_result.clear();
    planning_scene.checkCollision(collision_request, collision_result, copied_state, acm);
    RCLCPP_INFO_STREAM(LOGGER, "Test 7: Current state is " << (collision_result.collision ? "in" : "not in")
                                                           << " self collision");
    

### 제약 조건 검사[](<planning_scene_tutorial.md#constraint-checking> "Link to this heading")

[PlanningScene](<https://github.com/moveit/moveit2/blob/main/moveit_core/planning_scene/include/moveit/planning_scene/planning_scene.hpp>) 클래스는 제약 조건 검사를 위한 사용하기 쉬운 함수 호출도 포함합니다. 제약 조건은 두 가지 유형일 수 있습니다: (a) [KinematicConstraint](<https://github.com/moveit/moveit2/blob/main/moveit_core/kinematic_constraints/include/moveit/kinematic_constraints/kinematic_constraint.hpp>) 세트에서 선택된 제약 조건: 즉, JointConstraint, PositionConstraint, OrientationConstraint 및 VisibilityConstraint이며, (b) 콜백을 통해 지정된 사용자 정의 제약 조건입니다. 먼저 간단한 KinematicConstraint 예제를 살펴보겠습니다.

#### 운동학 제약 조건 검사[](<planning_scene_tutorial.md#checking-kinematic-constraints> "Link to this heading")

먼저 팬더 로봇의 `panda_arm` 그룹의 엔드 이펙터에 간단한 위치 및 방향 제약 조건을 정의합니다. 여기서 편의 함수들을 사용하여 제약 조건을 채우는 것에 주목하세요(이 함수들은 moveit_core의 kinematic_constraints 디렉터리의 [utils.h](<https://github.com/moveit/moveit2/blob/main/moveit_core/kinematic_constraints/include/moveit/kinematic_constraints/utils.hpp>) 파일에서 찾을 수 있습니다).
    
    
    std::string end_effector_name = joint_model_group->getLinkModelNames().back();
    
    geometry_msgs::msg::PoseStamped desired_pose;
    desired_pose.pose.orientation.w = 1.0;
    desired_pose.pose.position.x = 0.3;
    desired_pose.pose.position.y = -0.185;
    desired_pose.pose.position.z = 0.5;
    desired_pose.header.frame_id = "panda_link0";
    moveit_msgs::msg::Constraints goal_constraint =
        kinematic_constraints::constructGoalConstraints(end_effector_name, desired_pose);
    

이제 PlanningScene 클래스의 `isStateConstrained` 함수를 사용하여 이 제약 조건에 대한 상태를 확인할 수 있습니다.
    
    
    copied_state.setToRandomPositions();
    copied_state.update();
    bool constrained = planning_scene.isStateConstrained(copied_state, goal_constraint);
    RCLCPP_INFO_STREAM(LOGGER, "Test 8: Random state is " << (constrained ? "constrained" : "not constrained"));
    

제약 조건을 반복해서 확인해야 하는 경우(예: 플래너 내부에서), 더 효율적인 방법이 있습니다. 먼저 ROS Constraints 메시지를 전처리하고 빠른 처리를 위해 설정하는 KinematicConstraintSet을 구성합니다.
    
    
    kinematic_constraints::KinematicConstraintSet kinematic_constraint_set(kinematic_model);
    kinematic_constraint_set.add(goal_constraint, planning_scene.getTransforms());
    bool constrained_2 = planning_scene.isStateConstrained(copied_state, kinematic_constraint_set);
    RCLCPP_INFO_STREAM(LOGGER, "Test 9: Random state is " << (constrained_2 ? "constrained" : "not constrained"));
    

KinematicConstraintSet 클래스를 사용하여 직접 수행하는 방법도 있습니다.
    
    
    kinematic_constraints::ConstraintEvaluationResult constraint_eval_result =
        kinematic_constraint_set.decide(copied_state);
    RCLCPP_INFO_STREAM(LOGGER, "Test 10: Random state is "
                                   << (constraint_eval_result.satisfied ? "constrained" : "not constrained"));
    

#### 사용자 정의 제약 조건[](<planning_scene_tutorial.md#user-defined-constraints> "Link to this heading")

사용자 정의 제약 조건도 PlanningScene 클래스에 지정할 수 있습니다. 이는 `setStateFeasibilityPredicate` 함수를 사용하여 콜백을 지정함으로써 수행됩니다. 다음은 팬더 로봇의 "panda_joint1"이 양각인지 음각인지 확인하는 간단한 사용자 정의 콜백 예시입니다.
    
    
    bool stateFeasibilityTestExample(const moveit::core::RobotState& robot_state, bool /*verbose*/)
    {
      const double* joint_values = robot_state.getJointPositions("panda_joint1");
      return (joint_values[0] > 0.0);
    }
    

이제 `isStateFeasible`이 호출될 때마다 이 사용자 정의 콜백이 호출됩니다.
    
    
    planning_scene.setStateFeasibilityPredicate(stateFeasibilityTestExample);
    bool state_feasible = planning_scene.isStateFeasible(copied_state);
    RCLCPP_INFO_STREAM(LOGGER, "Test 11: Random state is " << (state_feasible ? "feasible" : "not feasible"));
    

`isStateValid`이 호출될 때마다 세 가지 검사가 수행됩니다: (a) 충돌 검사, (b) 제약 조건 검사 및 (c) 사용자 정의 콜백을 이용한 feasibility 검사.
    
    
    bool state_valid = planning_scene.isStateValid(copied_state, kinematic_constraint_set, "panda_arm");
    RCLCPP_INFO_STREAM(LOGGER, "Test 12: Random state is " << (state_valid ? "valid" : "not valid"));
    

MoveIt과 OMPL을 통해 이용 가능한 모든 플래너가 현재 충돌 검사, 제약 조건 검사 및 사용자 정의 콜백을 이용한 feasibility 검사를 수행한다는 점에 유의하세요.

## 런치 파일[](<planning_scene_tutorial.md#the-launch-file> "Link to this heading")

전체 런치 파일은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/planning_scene/launch/planning_scene_tutorial.launch.py>)에 있습니다. GitHub에서. 이 튜토리얼의 모든 코드는 moveit_tutorials 패키지에서 컴파일하고 실행할 수 있습니다.

## 코드 실행[](<planning_scene_tutorial.md#running-the-code> "Link to this heading")

moveit_tutorials에서 바로 코드를 실행하려면 런치 파일을 실행하세요:
    
    
    ros2 launch moveit2_tutorials planning_scene_tutorial.launch.py
    

## 예상 출력[](<planning_scene_tutorial.md#expected-output> "Link to this heading")

출력은 다음과 유사해야 하지만, 랜덤 관절 값을 사용하기 때문에 일부 항목이 다를 수 있습니다.
    
    
    moveit2_tutorials: Test 1: Current state is in self collision
    moveit2_tutorials: Test 2: Current state is not in self collision
    moveit2_tutorials: Test 3: Current state is not in self collision
    moveit2_tutorials: Test 4: Current state is valid
    moveit2_tutorials: Test 5: Current state is in self collision
    moveit2_tutorials: Contact between: panda_leftfinger and panda_link1
    moveit2_tutorials: Contact between: panda_link1 and panda_rightfinger
    moveit2_tutorials: Test 6: Current state is not in self collision
    moveit2_tutorials: Test 7: Current state is not in self collision
    moveit2_tutorials: Test 8: Random state is not constrained
    moveit2_tutorials: Test 9: Random state is not constrained
    moveit2_tutorials: Test 10: Random state is not constrained
    moveit2_tutorials: Test 11: Random state is feasible
    moveit2_tutorials: Test 12: Random state is not valid
    

**참고:** ROS 콘솔 형식이 다르게 출력되어도 걱정하지 마세요. [이 튜토리얼](<https://docs.ros.org/en/rolling/Tutorials/Logging-and-logger-configuration.html#console-output-formatting>)을 따라 ROS 콘솔 로거를 사용자 정의할 수 있습니다.
