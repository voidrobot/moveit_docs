---
source: https://moveit.picknik.ai/main/doc/how_to_guides/using_ompl_constrained_planning/ompl_constrained_planning.html
---

# OMPL 제약 계획 사용하기[](<ompl_constrained_planning.md#using-ompl-constrained-planning> "이 제목으로 링크")

[![../../../_images/ompl_constrained_planning_header.png](../../../_images/ompl_constrained_planning_header.png) ](<../../../_images/ompl_constrained_planning_header.png>)

이 튜토리얼은 MoveIt에서 OMPL의 [제약 계획 기능](<http://ompl.kavrakilab.org/constrainedPlanning.html>)을 사용하는 방법을 보여줍니다. 이 계획자의 기능을 보여주기 위해, 다양한 유형의 경로 제약을 사용하여 네 가지 계획 문제를 풉니다. [Move Group 인터페이스 사용 방법](<../../examples/move_group_interface/move_group_interface_tutorial.md>)에 대한 예시를 먼저 읽어두면 따라가기 쉬울 것입니다.

## 언제 이 계획자를 사용할 것인가[](<ompl_constrained_planning.md#when-to-use-this-planner> "이 제목으로 링크")

현재 인터페이스는 로봇의 어떤 링크에든 단일 위치 또는 방향 제약만 지원합니다. 계획 방식은 [enforce_joint_model_state_space](<../../examples/ompl_interface/ompl_interface_tutorial.md#enforce-planning-in-joint-space>) 옵션에 대한 대안을 제공합니다. 이 계획자는 Cartesian 공간에서 작은(또는 0) 부피를 갖는 제약 영역에서 특히 유용할 것으로 예상됩니다. 여기서 거부 샘플링은 항상 작동하지 않을 수 있습니다. 예를 들어, 이 계획자는 로봇 엔드이펙터를 평면 위에 제약하거나 직선 위에 제약하는 데 사용될 수 있습니다.

## OMPL을 제약 계획용으로 구성하는 방법[](<ompl_constrained_planning.md#how-to-configure-ompl-to-use-constrained-planning> "이 제목으로 링크")

OMPL은 `ompl_planning.yaml`이라는 파일에서 구성 매개변수를 읽습니다. 이 가이드에서는 필요한 매개변수를 직접 launch 파일에 추가하지만, yaml 파일에서도 설정할 수 있습니다. 이 가이드는 Panda 로봇을 사용하며, 이 파일은 [여기](<https://github.com/moveit/moveit_resources/tree/ros2/panda_moveit_config/config/ompl_planning.yaml>)에서 찾을 수 있습니다. 정확히 하나의 위치 제약 또는 하나의 방향 제약만 있는 경우, OMPL의 제약 계획이 기본적으로 사용됩니다. 다른 시나리오에서 제약 상태 공간을 사용하려면, 로봇의 `ompl_planning.yaml`에 매개변수를 추가하여 `enforce_constrained_state_space`를 `true`로 설정해 OMPL에게 제약 상태 공간에서 계획하도록 알려야 합니다. 또한, [projection_evaluator](<../../examples/ompl_interface/ompl_interface_tutorial.md#projection-evaluator>) 매개변수가 아직 지정되지 않았다면, 이를 추가해야 합니다. projection evaluator는 고차원 상태 공간을 저차원 유클리드 공간으로의 투영을 사용하여 상태 공간의 이산화를 돕는 데 사용됩니다. 자세한 내용은 [여기](<https://ompl.kavrakilab.org/projections.html>)에서 확인할 수 있습니다. 일반적으로 첫 번째와 두 번째 관절을 사용하는 것이 꽤 잘 작동합니다.
    
    
    panda_arm:
       enforce_constrained_state_space: true
       projection_evaluator: joints(panda_joint1,panda_joint2)
    

이 튜토리얼은 [launch 파일](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/using_ompl_constrained_planning/launch/ompl_constrained_planning.launch.py>)에 매개변수를 추가합니다. launch 파일은 `moveit_configs_utils`를 사용하여 launch 파일을 간소화합니다. `moveit_config`은 moveit_resources Panda MoveIt 구성으로 설정됩니다. 다음 줄을 사용하여 `planning_pipelines`에 OMPL 매개변수를 추가합니다:
    
    
    moveit_config.planning_pipelines["ompl"]["panda_arm"]["enforce_constrained_state_space"] = True
    moveit_config.planning_pipelines["ompl"]["panda_arm"]["projection_evaluator"] = "joints(panda_joint1,panda_joint2)"
    moveit_config.planning_pipelines["ompl"]["panda_arm_hand"]["enforce_constrained_state_space"] = True
    moveit_config.planning_pipelines["ompl"]["panda_arm_hand"]["projection_evaluator"] = "joints(panda_joint1,panda_joint2)"
    

## 예제 실행하기[](<ompl_constrained_planning.md#running-the-example> "이 제목으로 링크")

다음 명령을 실행하여 예제를 실행합니다:
    
    
    ros2 launch moveit2_tutorials ompl_constrained_planning.launch.py
    

Panda 로봇이 나타나야 하며, 왼쪽 하단에 RViz 시각화 도구와 트랙토리 슬라이더 패널이 있어야 합니다. 또한 터미널에 다음 텍스트도 보여야 합니다:
    
    
    Waiting to continue: Press 'Next' in the RvizVisualToolsGui window to start with the box constraint example
    

첫 번째 예제를 시작하려면 다음 버튼을 클릭하세요.

[![../../../_images/RVizVisualTools.png](../../../_images/RVizVisualTools.png) ](<../../../_images/RVizVisualTools.png>)

첫 번째 예제는 상자 제약을 사용한 계획을 보여줍니다. 빨간색과 초록색 구가 RViz에 나타나 시작 상태와 목표 상태를 각각 보여줍니다. 또한 회색 상자가 나타납니다. 이는 링크 `panda_link8`에 대한 위치 제약을 나타냅니다. 계획이 성공하면 계획된 트랙토리의 미리보기를 볼 수 있습니다. 트랙토리 슬라이더 패널을 사용하여 트랙토리를 검사할 수 있습니다.

OMPL 제약 계획 상자 제약 예시 

다음 메시지가 터미널에 나타납니다:
    
    
    Waiting to continue: Press 'Next' in the RvizVisualToolsGui window to continue to the planar constraint example
    

다음 버튼을 누르면 다음 계획 문제가 실행됩니다. 이 예제는 등식 제약을 사용하여 엔드이펙터가 평면에 제약된 트랙토리를 계획합니다.

OMPL 제약 계획 평면 제약 예시 

계획이 성공하면 트랙토리가 RViz에서 애니메이션으로 재생됩니다. 다음 버튼을 다시 눌러 세 번째 계획 문제로 이동합니다. 이 문제도 등식 제약을 사용하여 직선을 따라 계획합니다.

OMPL 제약 계획 직선 제약 예시 

계획이 성공하면 트랙토리가 애니메이션으로 재생되는 것을 볼 수 있습니다. 마지막으로, 다음 버튼을 눌러 방향 제약 예시로 이동합니다.

OMPL 제약 계획 방향 제약 예시 

이 예시는 계획에 더 오래 걸릴 수 있습니다. 계획에 실패하면 해당 섹션의 시작점으로 돌아가서 다시 시도해 볼 수 있습니다. 다음 버튼을 눌러 혼합 제약을 시도해 보세요.

OMPL 제약 계획 방향 제약 예시 

다음 버튼을 눌러 모든 마커를 제거하고 예제를 종료합니다.

## 제약 설정 방법[](<ompl_constrained_planning.md#how-to-set-constraints> "이 제목으로 링크")

이 섹션에서는 Move Group 인터페이스를 사용하여 위치, 등식, 방향 제약을 사용하는 방법을 다룹니다. 이 섹션에서는 [예시 코드](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/using_ompl_constrained_planning/src/ompl_constrained_planning_tutorial.cpp>)를 따라가며 이해를 돕습니다. 간결함을 위해 일부 줄은 생략되었습니다.

`ompl_planning.yaml`에 `enforce_constrained_state_space`와 `projection_evaluator`를 추가했는지 확인하세요!

### 초기 설정[](<ompl_constrained_planning.md#initial-setup> "이 제목으로 링크")

먼저, [Move Group 인터페이스 예시 페이지](<../../examples/move_group_interface/move_group_interface_tutorial.md>)와 마찬가지로 `MoveGroupInterface`를 설정합니다. 이때 노드가 이미 설정되어 있다고 가정합니다.
    
    
    moveit::planning_interface::MoveGroupInterface move_group_interface(node, "panda_arm");
    

다음으로, 현재 자세에서의 상대 위치로부터 자세를 생성하는 데 도움이 되는 람다를 만듭니다.
    
    
    auto current_pose = move_group_interface.getCurrentPose();
    
    // Creates a pose at a given positional offset from the current pose
    auto get_relative_pose = [current_pose, &moveit_visual_tools](double x, double y, double z) {
       auto target_pose = current_pose;
       target_pose.pose.position.x += x;
       target_pose.pose.position.y += y;
       target_pose.pose.position.z += z;
       moveit_visual_tools.publishSphere(current_pose.pose, rviz_visual_tools::RED, 0.05);
       moveit_visual_tools.publishSphere(target_pose.pose, rviz_visual_tools::GREEN, 0.05);
       moveit_visual_tools.trigger();
       return target_pose;
    };
    

이제 상자 제약을 설정할 준비가 되었습니다.

### 상자 제약[](<ompl_constrained_planning.md#box-constraints> "이 제목으로 링크")

현재 자세에서의 상대 오프셋을 사용하여 목표 자세를 람다를 이용해 생성합니다. 이 자세는 우리가 만들 상자 안에 있어야 합니다. 이 예시에서는 크기가 `(0.1, 0.4, 0.4)`인 상자를 만드므로, 목표 자세는 이 제약 영역 내에 있어야 합니다.
    
    
    auto target_pose = get_relative_pose(0.0, 0.3, -0.3);
    

이제 제약을 설정합니다. 상자는 `PositionConstraint`입니다 - 전체 메시지 정의는 [여기](<https://github.com/moveit/moveit_msgs/blob/ros2/msg/PositionConstraint.msg>)에서 확인할 수 있습니다. 헤더의 `frame_id`와 제약할 링크의 `link_name`(이 경우 엔드이펙터)을 설정합니다. 그런 다음 `shape_msgs`을 사용하여 상자를 만들고 그 크기를 설정한 후, 이를 `box_constraint`에 넣습니다.
    
    
    // Let's try the simple box constraints first!
    moveit_msgs::msg::PositionConstraint box_constraint;
    box_constraint.header.frame_id = move_group_interface.getPoseReferenceFrame();
    box_constraint.link_name = move_group_interface.getEndEffectorLink();
    shape_msgs::msg::SolidPrimitive box;
    box.type = shape_msgs::msg::SolidPrimitive::BOX;
    box.dimensions = { 0.1, 0.4, 0.4 };
    box_constraint.constraint_region.primitives.emplace_back(box);
    

다음으로, `geometry_msgs`을 사용하여 상자 제약의 자세를 설정합니다. 상자의 위치와 자세를 설정한 후, 이를 `box_constraint`에 추가합니다.
    
    
    geometry_msgs::msg::Pose box_pose;
    box_pose.position.x = current_pose.pose.position.x;
    box_pose.position.y = 0.15;
    box_pose.position.z = 0.45;
    box_pose.orientation.w = 1.0;
    box_constraint.constraint_region.primitive_poses.emplace_back(box_pose);
    box_constraint.weight = 1.0;
    

마지막으로, 일반 `Constraints` 메시지를 생성하고 `box_constraint`를 `position_constraints`에 추가합니다.
    
    
    moveit_msgs::msg::Constraints box_constraints;
    box_constraints.position_constraints.emplace_back(box_constraint);
    

이제 제약을 생성했으니, Move Group 인터페이스를 통해 경로 제약을 설정하고 계획을 수립합니다. 제약이 있는 계획은 더 느릴 수 있으므로 기본 계획 시간을 늘리는 것이 도움이 됩니다.
    
    
    moveit::planning_interface::MoveGroupInterface::Plan plan;
    move_group_interface.setPathConstraints(box_constraints);
    move_group_interface.setPoseTarget(target_pose);
    move_group_interface.setPlanningTime(10.0);
    move_group_interface.plan(plan);
    

### 등식 제약[](<ompl_constrained_planning.md#equality-constraints> "이 제목으로 링크")

등식 제약을 사용하여 엔드이펙터를 평면이나 직선에 제약하여 계획할 수 있습니다. 먼저 평면의 경우를 다룹니다.

이 평면에 놓이는 목표 자세를 생성해야 합니다. 평면이 45도 기울어져 있으므로, y와 z 방향으로 같은 양만큼 이동하면 평면 위에 있게 됩니다. 계획이 항상 실패하지 않도록 목표 자세와 시작 상태 모두가 경로 제약을 만족해야 함에 유의하세요.
    
    
    target_pose = get_relative_pose(0.0, 0.3, -0.3);
    

y축에 수직인 평면을 만들고 45도로 기울입니다. 평면은 상자를 만들고 한 차원을 `0.0005`로 설정하여 생성합니다. 이 숫자는 중요하며 곧 설명하겠습니다.
    
    
    moveit_msgs::msg::PositionConstraint plane_constraint;
    plane_constraint.header.frame_id = move_group_interface.getPoseReferenceFrame();
    plane_constraint.link_name = move_group_interface.getEndEffectorLink();
    shape_msgs::msg::SolidPrimitive plane;
    plane.type = shape_msgs::msg::SolidPrimitive::BOX;
    plane.dimensions = { 1.0, 0.0005, 1.0 };
    plane_constraint.constraint_region.primitives.emplace_back(plane);
    
    geometry_msgs::msg::Pose plane_pose;
    plane_pose.position.x = current_pose.pose.position.x;
    plane_pose.position.y = current_pose.pose.position.y;
    plane_pose.position.z = current_pose.pose.position.z;
    plane_pose.orientation.x = sin(M_PI_4 / 2);
    plane_pose.orientation.y = 0.0;
    plane_pose.orientation.z = 0.0;
    plane_pose.orientation.w = cos(M_PI_4 / 2);
    plane_constraint.constraint_region.primitive_poses.emplace_back(plane_pose);
    plane_constraint.weight = 1.0;
    

등식 제약을 사용하여 문제를 해결하는 것은 немного 더 복잡합니다. 계획자에게 작은 차원에 대해 등식 제약을 사용하겠다고 명확히 알려야 합니다. 이는 제약의 이름을 `"use_equality_constraints"`로 설정하여 달성합니다. 또한, 상자의 어떤 차원이 `0.001`보다 작으면 등식 제약으로 간주됩니다. 그러나 이를 너무 작게 만들면, 상자가 OMPL에서 제약을 평가하는 데 사용되는 허용 오차(`1e-4` 기본값)보다 얇아질 수 있습니다. MoveIt은 더 엄격한 허용 오차(상자 너비)를 사용하여 제약을 확인하게 되며, 많은 상태가 무효로 보일 수 있습니다. 여기서 등장하는 것이 바로 마법의 숫자 `0.0005`입니다. 이 숫자는 `0.00001`과 `0.001` 사이이기 때문입니다.
    
    
    moveit_msgs::msg::Constraints plane_constraints;
    plane_constraints.position_constraints.emplace_back(plane_constraint);
    plane_constraints.name = "use_equality_constraints";
    move_group_interface.setPathConstraints(plane_constraints);
    

앞서와 마찬가지로, 목표 자세를 설정하고 계획을 수립합니다.
    
    
    move_group_interface.setPoseTarget(target_pose);
    move_group_interface.setPlanningTime(10.0);
    move_group_interface.plan(plan);
    

앞서의 제약을 기반으로, x 방향의 차원도 줄여 직선 제약을 만들 수 있습니다.
    
    
    moveit_msgs::msg::PositionConstraint line_constraint;
    line_constraint.header.frame_id = move_group_interface.getPoseReferenceFrame();
    line_constraint.link_name = move_group_interface.getEndEffectorLink();
    shape_msgs::msg::SolidPrimitive line;
    line.type = shape_msgs::msg::SolidPrimitive::BOX;
    line.dimensions = { 0.0005, 0.0005, 1.0 };
    line_constraint.constraint_region.primitives.emplace_back(line);
    

### 방향 제약[](<ompl_constrained_planning.md#orientation-constraints> "이 제목으로 링크")

방향에도 제약을 줄 수 있습니다. 위치에 더 이상 제약되지 않으므로 보다 극적인 이동을 위해 목표 자세를 로봇의 다른 측으로 설정합니다.
    
    
    target_pose = get_relative_pose(-0.6, 0.1, 0);
    

이제 `Position Constraint` 대신 `OrientationConstraint`를 생성합니다. 하지만 이전과 마찬가지로 `header.frame_id`와 `link_name`을 설정합니다.
    
    
    moveit_msgs::msg::OrientationConstraint orientation_constraint;
    orientation_constraint.header.frame_id = move_group_interface.getPoseReferenceFrame();
    orientation_constraint.link_name = move_group_interface.getEndEffectorLink();
    

그다음, `geometry_msgs::msg::Quaternion`을 사용하여 방향 제약을 설정할 수 있습니다. 여기서는 현재 자세의 방향에서 변화하지 않도록 제약을 설정합니다.
    
    
    orientation_constraint.orientation = current_pose.pose.orientation;
    orientation_constraint.absolute_x_axis_tolerance = 0.4;
    orientation_constraint.absolute_y_axis_tolerance = 0.4;
    orientation_constraint.absolute_z_axis_tolerance = 0.4;
    orientation_constraint.weight = 1.0;
    

위치 제약과 마찬가지로, 일반 `Constraints` 메시지를 사용해야 하지만 이때는 `orientation_constraints`에 추가합니다.
    
    
    moveit_msgs::msg::Constraints orientation_constraints;
    orientation_constraints.orientation_constraints.emplace_back(orientation_constraint);
    

앞서와 같이 계획 문제를 설정하고 계획을 수립합니다.
    
    
    move_group_interface.setPathConstraints(orientation_constraints);
    move_group_interface.setPoseTarget(target_pose);
    move_group_interface.setPlanningTime(10.0);
    move_group_interface.plan(plan);
    

### 혼합 제약[](<ompl_constrained_planning.md#mixed-constraints> "이 제목으로 링크")

마지막으로, 위치 제약과 방향 제약을 모두 설정할 수 있습니다. 방향 제약 예시에서 사용했던 것과 동일한 목표 자세를 사용할 것입니다.
    
    
    target_pose = get_relative_pose(-0.6, 0.1, 0);
    

방향 제약을 다시 사용할 것이지만, 이번엔 목표 자세가 원래 상자 제약 영역 밖에 있기 때문에 원래 상자 제약은 작동하지 않습니다. 목표 자세가 도달 가능하도록 상자의 자세와 크기를 수정해야 합니다. 위치 제약과 방향 제약을 동시에 가지면 도달 가능한 영역이 크게 줄어들 수 있음을 유의하세요. 목표 자세는 상자 제약 내에 있어야 할 뿐만 아니라, 방향 제약을 만족하면서도 도달 가능해야 하는데, 이는 시각화하기 더 어렵습니다.
    
    
    box.dimensions = { 1.0, 0.6, 1.0 };
    box_constraint.constraint_region.primitives[0] = box;
    
    box_pose.position.x = 0;
    box_pose.position.y = -0.1;
    box_pose.position.z = current_pose.pose.position.z;
    box_constraint.constraint_region.primitive_poses[0] = box_pose;
    box_constraint.weight = 1.0;
    

앞서와 같이 일반 제약 메시지를 생성하지만 이번엔 위치 제약과 방향 제약을 모두 추가합니다.
    
    
    moveit_msgs::msg::Constraints mixed_constraints;
    mixed_constraints.position_constraints.emplace_back(box_constraint);
    mixed_constraints.orientation_constraints.emplace_back(orientation_constraint);
    
    move_group_interface.setPathConstraints(mixed_constraints);
    move_group_interface.setPoseTarget(target_pose);
    move_group_interface.setPlanningTime(10.0);
    move_group_interface.plan(plan);
    
