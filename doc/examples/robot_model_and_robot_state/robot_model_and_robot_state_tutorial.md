---
source: https://moveit.picknik.ai/main/doc/examples/robot_model_and_robot_state/robot_model_and_robot_state_tutorial.html
---

# Robot Model과 Robot State[](<robot_model_and_robot_state_tutorial.md#robot-model-and-robot-state> "이 제목으로 링크")

[!"달콤한 로봇이다"라고 말할 수 있습니다.](../../../_images/panda_tf.png) ](<../../../_images/panda_tf.png>)

이 섹션에서는 MoveIt에서 운동학을 사용하는 C++ API를 안내합니다.

## RobotModel과 RobotState 클래스[](<robot_model_and_robot_state_tutorial.md#the-robotmodel-and-robotstate-classes> "이 제목으로 링크")

[RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>) 및 [RobotState](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_state/include/moveit/robot_state/robot_state.hpp>) 클래스는 로봇의 운동학에 접근할 수 있는 핵심 클래스입니다.

[RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>) 클래스는 URDF에서 로드된 관절 한계 속성을 포함하여 모든 링크와 관절 간의 관계를 포함합니다. RobotModel은 SRDF에 정의된 계획 그룹으로 로봇의 링크와 관절을 분리합니다. URDF와 SRDF에 대한 별도의 튜토리얼은 여기에서 확인할 수 있습니다: [URDF 및 SRDF 튜토리얼](<../urdf_srdf/urdf_srdf_tutorial.md>)

[RobotState](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_state/include/moveit/robot_state/robot_state.hpp>) 클래스는 특정 시점의 로봇 정보를 포함하며, 관절 위치 벡터를 저장하고 선택적으로 속도와 가속도도 저장합니다. 이 정보를 사용하여 현재 상태에 따라 달라지는 로봇의 운동학 정보를 얻을 수 있으며, 예를 들어 엔드 이펙터의 자코비안(Jacobian)을 구할 수 있습니다.

RobotState는 엔드 이펙터 위치(카르테시안 포즈)를 기반으로 팔 위치를 설정하는 도우미 함수와 카르테시안 궤적을 계산하는 함수도 포함합니다.

이 예시에서는 판다 로봇과 함께 이러한 클래스를 사용하는 과정을 안내합니다.

## 시작하기[](<robot_model_and_robot_state_tutorial.md#getting-started> "이 제목으로 링크")

이미 수행하지 않았다면, [Getting Started](../../tutorials/getting_started/getting_started.md)의 단계를 완료했는지 확인하세요.

## 코드 실행[](<robot_model_and_robot_state_tutorial.md#running-the-code> "이 제목으로 링크")

이 튜토리얼의 모든 코드는 MoveIt 설정에 포함된 `moveit2_tutorials` 패키지에서 컴파일하고 실행할 수 있습니다.

다음 명령으로 런치 파일을 실행하여 코드를 직접 실행할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials robot_model_and_robot_state_tutorial.launch.py
    

## 예상 출력[](<robot_model_and_robot_state_tutorial.md#expected-output> "이 제목으로 링크")

예상 출력은 다음과 같은 형태입니다. 무작위 관절 값을 사용하므로 숫자는 일치하지 않습니다:
    
    
    ... [robot_model_and_state_tutorial]: Model frame: world
    ... [robot_model_and_state_tutorial]: Joint panda_joint1: 0.000000
    ... [robot_model_and_state_tutorial]: Joint panda_joint2: 0.000000
    ... [robot_model_and_state_tutorial]: Joint panda_joint3: 0.000000
    ... [robot_model_and_state_tutorial]: Joint panda_joint4: 0.000000
    ... [robot_model_and_state_tutorial]: Joint panda_joint5: 0.000000
    ... [robot_model_and_state_tutorial]: Joint panda_joint6: 0.000000
    ... [robot_model_and_state_tutorial]: Joint panda_joint7: 0.000000
    ... [robot_model_and_state_tutorial]: Current state is not valid
    ... [robot_model_and_state_tutorial]: Current state is valid
    ... [robot_model_and_state_tutorial]: Translation:
    -0.368232
    0.645742
    0.752193
    
    ... [robot_model_and_state_tutorial]: Rotation:
     0.362374 -0.925408  -0.11093
     0.911735  0.327259  0.248275
     -0.193453 -0.191108  0.962317
    
    ... [robot_model_and_state_tutorial]: Joint panda_joint1: 2.263889
    ... [robot_model_and_state_tutorial]: Joint panda_joint2: 1.004608
    ... [robot_model_and_state_tutorial]: Joint panda_joint3: -1.125652
    ... [robot_model_and_state_tutorial]: Joint panda_joint4: -0.278822
    ... [robot_model_and_state_tutorial]: Joint panda_joint5: -2.150242
    ... [robot_model_and_state_tutorial]: Joint panda_joint6: 2.274891
    ... [robot_model_and_state_tutorial]: Joint panda_joint7: -0.774846
    ... [robot_model_and_state_tutorial]: Jacobian:
      -0.645742     -0.26783   -0.0742358    -0.315413    0.0224927    -0.031807 -2.77556e-17
      -0.368232     0.322474    0.0285092    -0.364197   0.00993438     0.072356  2.77556e-17
              0    -0.732023    -0.109128     0.218716   2.9777e-05     -0.11378 -1.04083e-17
              0    -0.769274    -0.539217     0.640569     -0.36792     -0.91475     -0.11093
              0    -0.638919      0.64923   -0.0973283     0.831769     -0.40402     0.248275
              1  4.89664e-12     0.536419     0.761708     0.415688  -0.00121099     0.962317
    

**참고:** ROS 콘솔 형식이 다르게 출력되어도 걱정하지 마세요.

## 전체 코드[](<robot_model_and_robot_state_tutorial.md#the-entire-code> "이 제목으로 링크")

전체 코드는 [MoveIt GitHub 프로젝트에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/robot_model_and_robot_state/src/robot_model_and_robot_state_tutorial.cpp>)에서 확인할 수 있습니다.

### 시작[](<robot_model_and_robot_state_tutorial.md#start> "이 제목으로 링크")

RobotModel 클래스 사용을 시작하는 설정은 매우 간단합니다. 일반적으로 대부분의 상위 수준 구성 요소는 RobotModel에 대한 공유 포인터를 반환하며, 가능한 경우 항상 이를 사용해야 합니다. 이 예시에서는 그러한 공유 포인터로 시작하여 기본 API만 다룹니다. 이러한 클래스의 실제 코드 API를 살펴보면 더 많은 기능을 사용하는 방법을 알 수 있습니다.

[RobotModelLoader](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/robot_model_loader/include/moveit/robot_model_loader/robot_model_loader.hpp>) 객체를 인스턴스화하여 시작하겠습니다. 이 객체는 ROS 파라미터 서버에서 로봇 설명을 찾아서 사용하기 위한 [RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>)을 구성합니다.
    
    
    robot_model_loader::RobotModelLoader robot_model_loader(node);
    const moveit::core::RobotModelPtr& kinematic_model = robot_model_loader.getModel();
    RCLCPP_INFO(LOGGER, "Model frame: %s", kinematic_model->getModelFrame().c_str());
    

[RobotModel](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/robot_model.hpp>)를 사용하여 로봇의 구성을 유지하는 [RobotState](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_state/include/moveit/robot_state/robot_state.hpp>)를 구성할 수 있습니다. 상태의 모든 관절을 기본값으로 설정할 수 있습니다. 그런 다음 특정 그룹(예: 판다 로봇의 "panda_arm")에 대한 로봇 모델을 나타내는 [JointModelGroup](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/include/moveit/robot_model/joint_model_group.hpp>)을 가져올 수 있습니다.
    
    
    moveit::core::RobotStatePtr robot_state(new moveit::core::RobotState(kinematic_model));
    robot_state->setToDefaultValues();
    const moveit::core::JointModelGroup* joint_model_group = kinematic_model->getJointModelGroup("panda_arm");
    
    const std::vector<std::string>& joint_names = joint_model_group->getVariableNames();
    

### 관절 값 가져오기[](<robot_model_and_robot_state_tutorial.md#get-joint-values> "이 제목으로 링크")

상태에 저장된 현재 관절 값 집합을 판다 팔에 대해 검색할 수 있습니다.
    
    
    std::vector<double> joint_values;
    robot_state->copyJointGroupPositions(joint_model_group, joint_values);
    for (std::size_t i = 0; i < joint_names.size(); ++i)
    {
      RCLCPP_INFO(LOGGER, "Joint %s: %f", joint_names[i].c_str(), joint_values[i]);
    }
    

### 관절 한계[](<robot_model_and_robot_state_tutorial.md#joint-limits> "이 제목으로 링크")

setJointGroupPositions()은 자체적으로 관절 한계를 적용하지 않지만, enforceBounds()를 호출하면 적용됩니다.
    
    
    /* Set one joint in the Panda arm outside its joint limit */
    joint_values[0] = 5.57;
    robot_state->setJointGroupPositions(joint_model_group, joint_values);
    
    /* Check whether any joint is outside its joint limits */
    RCLCPP_INFO_STREAM(LOGGER, "Current state is " << (robot_state->satisfiesBounds() ? "valid" : "not valid"));
    
    /* Enforce the joint limits for this state and check again*/
    robot_state->enforceBounds();
    RCLCPP_INFO_STREAM(LOGGER, "Current state is " << (robot_state->satisfiesBounds() ? "valid" : "not valid"));
    

### 순방향 운동학[](<robot_model_and_robot_state_tutorial.md#forward-kinematics> "이 제목으로 링크")

이제 임의의 관절 값 집합에 대해 순방향 운동학을 계산할 수 있습니다. "panda_arm" 그룹에서 가장 distal 링크인 "panda_link8"의 포즈를 찾고자 한다는 점에 유의하세요.
    
    
    robot_state->setToRandomPositions(joint_model_group);
    const Eigen::Isometry3d& end_effector_state = robot_state->getGlobalLinkTransform("panda_link8");
    
    /* Print end-effector pose. Remember that this is in the model frame */
    RCLCPP_INFO_STREAM(LOGGER, "Translation: \n" << end_effector_state.translation() << "\n");
    RCLCPP_INFO_STREAM(LOGGER, "Rotation: \n" << end_effector_state.rotation() << "\n");
    

### 역방향 운동학[](<robot_model_and_robot_state_tutorial.md#inverse-kinematics> "이 제목으로 링크")

이제 판다 로봇에 대한 역방향 운동학(IK)을 풀이할 수 있습니다. IK를 풀기 위해서는 다음이 필요합니다:

>   * 엔드 이펙터의 원하는 자세(기본적으로는 "panda_arm" 체인의 마지막 링크): 위에서 계산한 end_effector_state.
> 
>   * 타임아웃: 0.1초
> 
> 

    
    
    double timeout = 0.1;
    bool found_ik = robot_state->setFromIK(joint_model_group, end_effector_state, timeout);
    

이제 IK 해(있는 경우)를 출력할 수 있습니다:
    
    
    if (found_ik)
    {
      robot_state->copyJointGroupPositions(joint_model_group, joint_values);
      for (std::size_t i = 0; i < joint_names.size(); ++i)
      {
        RCLCPP_INFO(LOGGER, "Joint %s: %f", joint_names[i].c_str(), joint_values[i]);
      }
    }
    else
    {
      RCLCPP_INFO(LOGGER, "Did not find IK solution");
    }
    

### 자코비안 구하기[](<robot_model_and_robot_state_tutorial.md#get-the-jacobian> "이 제목으로 링크")

[RobotState](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_state/include/moveit/robot_state/robot_state.hpp>)에서 자코비안도 구할 수 있습니다.
    
    
    Eigen::Vector3d reference_point_position(0.0, 0.0, 0.0);
    Eigen::MatrixXd jacobian;
    robot_state->getJacobian(joint_model_group, robot_state->getLinkModel(joint_model_group->getLinkModelNames().back()),
                             reference_point_position, jacobian);
    RCLCPP_INFO_STREAM(LOGGER, "Jacobian: \n" << jacobian << "\n");
    

### 런치 파일[](<robot_model_and_robot_state_tutorial.md#the-launch-file> "이 제목으로 링크")

코드를 실행하려면 두 가지 작업을 수행하는 런치 파일이 필요합니다:
    

  * Panda URDF와 SRDF를 파라미터 서버에 로드하고,

  * MoveIt Setup Assistant가 생성한 kinematics_solver 구성을 이 튜토리얼의 클래스를 인스턴스화하는 노드의 네임스페이스에서 ROS 파라미터 서버에 배치합니다.



    
    
    from launch import LaunchDescription
    from launch_ros.actions import Node
    from moveit_configs_utils import MoveItConfigsBuilder
    
    
    def generate_launch_description():
        moveit_config = MoveItConfigsBuilder("moveit_resources_panda").to_moveit_configs()
    
        tutorial_node = Node(
            package="moveit2_tutorials",
            executable="robot_model_and_robot_state_tutorial",
            output="screen",
            parameters=[
                moveit_config.robot_description,
                moveit_config.robot_description_semantic,
                moveit_config.robot_description_kinematics,
            ],
        )
    
        return LaunchDescription([tutorial_node])
    
