---
source: https://moveit.picknik.ai/main/doc/examples/planning_with_approximated_constraint_manifolds/planning_with_approximated_constraint_manifolds_tutorial.html
---

# 근사 제약 매니폴드 기반 계획[](<planning_with_approximated_constraint_manifolds_tutorial.md#planning-with-approximated-constraint-manifolds> "이 heading 링크")

OMPL은 원하는 동작을 따르는 경로 계획이 가능하도록 사용자 정의 제약을 지원합니다. 제약은 관절 공간과 데카르트 공간에서 정의할 수 있으며, 후자는 방향 또는 위치 기반입니다. 경로 계획을 수행할 때 각 관절 상태는 설정된 모든 제약을 따라야 하며, 기본적으로는 거부를 통한 샘플링으로 수행됩니다. 이는 특히 제약이 매우 제한적일 경우 거부율이 높아서 계획 시간이 매우 오래 걸릴 수 있습니다.

[Sucan et al](<http://ioan.sucan.ro/files/pubs/constraints_iros2012.pdf>)는 제약 매니폴드의 근사치를 사전에 계산하고, 그 위에서 경로 계획을 수행하는 접근법을 제시합니다. OMPL 플러그인은 주어진 제약 집합에 대해 이를 수행하고 데이터베이스에 저장하는 기능을 포함합니다. 이후에 데이터베이스를 로드하여 OMPL 플래너를 이용해 제약이 적용된 경로 계획을 수행할 수 있으며, 이로 인해 계획 시간이 크게 단축됩니다.

이 튜토리얼에서는 제약 근사 데이터베이스를 구성하는 방법과 이를 사용해 제약이 적용된 경로 계획을 수행하는 단계를 다룹니다. 경로 제약을 이용한 일반적인 계획 방법에 대한 자세한 내용은 [Path Constraints Tutorial](<../move_group_interface/move_group_interface_tutorial.md#planning-with-path-constraints>)을 참조하십시오.

## 제약 데이터베이스 생성[](<planning_with_approximated_constraint_manifolds_tutorial.md#creating-the-constraint-database> "이 heading 링크")

제약 데이터베이스는 `generate_state_database` 실행 파일을 이용해 구성됩니다. 이 실행 파일은 ROS 파라미터 서버에서 제약 정의(아래에서 설명하는 형식)를 읽어 들이고, 지정된 디렉터리에 상태 데이터베이스를 출력합니다.

### 제약 정의[](<planning_with_approximated_constraint_manifolds_tutorial.md#defining-constraints> "이 heading 링크")

`generate_state_database` 실행 파일은 ROS 파라미터(`/constraints`)에서 더 컴팩트한 형식으로 제약을 읽습니다. 이 제약은 `rosparam`에 정의하여 파일로 함께 로드할 수 있습니다. 예를 들어 `X_moveit_config/config/constraints.yaml`과 같은 파일에 정의할 수 있습니다:
    
    
    path_constraint:
      name: some_constraints
      constraints:
      - type: orientation
        frame_id: world
        # etc, as described below
    

#### JointConstraint[](<planning_with_approximated_constraint_manifolds_tutorial.md#jointconstraint> "이 heading 링크")

`JointConstraint`는 관절이 취할 수 있는 위치를 제한합니다. 이를 컴팩트하게 지정하는 방법은 세 가지가 있습니다.

  1. 위치 + 단일 허용오차

  2. 위치 + 하한 및 상한 허용오차

  3. 상한 및 하한 경계


예를 들어:
    
    
    - type: joint
      joint_name: first_joint
      position: 0.1
      tolerance: 0.2
      weight: 1.0
    - type: joint
      joint_name: second_joint
      position: 0.1
      tolerances: [0.1, 0.2]
      weight: 1.0
    - type: joint
      joint_name: third_joint
      bounds: [-0.5, 1.0]
      weight: 1.0
    

#### PositionConstraint[](<planning_with_approximated_constraint_manifolds_tutorial.md#positionconstraint> "이 heading 링크")

`PositionConstraint`는 (연관된) 링크에 대한 상대 위치로 허용되는 데카르트 위치를 제한합니다. `target_offset`은 링크 기준 상대 위치이며, 예를 들어 엔드 이펙터의 끝점 relative to its mounting point 또는 다른 원점 정의입니다. 이 영역(이 컴팩트한 정의에서는 상자만 가능)은 각 축에 대한 상한 및 하한 bounds를 지정하여 컴팩트하게 정의됩니다.

예를 들어:
    
    
    - type: position
      frame_id: base_link
      link_name: gripper_link
      target_offset: [0.01, 0.01, 0.01]
      region:
        x: [0, 1.0] # [start, end]
        y: [0, 1.0] # [start, end]
        z: [0, 1.0] # [start, end]
      weight: 1.0
    

#### OrientationConstraint[](<planning_with_approximated_constraint_manifolds_tutorial.md#orientationconstraint> "이 heading 링크")

`OrientationConstraint`는 예를 들어 물체를 수직으로 유지하거나 특정 허용오차 내에서 거의 수직 상태로 유지하는 데 사용될 수 있습니다.

이는 롤, 피치, 요의 목록과 각 축에 대한 허용오차 목록으로 컴팩트하게 표현됩니다. 예를 들어:
    
    
    - type: orientation
      frame_id: base_link
      link_name: gripper_link
      orientation: [-3.1415269, -1.57079632, 0] #RPY
      tolerances: [6.28318531, 0.2, 6.28318531]
      weight: 1.0
    

#### VisibilityConstraint[](<planning_with_approximated_constraint_manifolds_tutorial.md#visibilityconstraint> "이 heading 링크")

`VisibilityConstraint`는 예를 들어 카메라가 항상 그리퍼를 볼 수 있도록 지정할 수 있습니다.

이러한 제약이 어떻게 이루어지는지는 [VisibilityConstraint](<../../../api/html/classkinematic__constraints_1_1VisibilityConstraint.html>) 클래스 문서를 참조하는 것이 가장 좋습니다.

이러한 제약은 다음과 같이 컴팩트하게 정의됩니다:
    
    
    - type: visibility
      target_radius: 0.5
      target_pose:
        frame_id: 'base_link'
        position: [1.2, 3.4, 5.6]
        orientation: [-3.1415269, -1.57079632, 0] #RPY
      cone_sides: 4
      sensor_pose:
        frame_id: 'gripper_cam_link'
        position: [1.2, 3.4, 5.6]
        orientation: [-3.1415269, -1.57079632, 0] #RPY
      max_view_angle: 1.1
      max_range_angle: 0.55
      weight: 1.0
    

### 데이터베이스 생성기 실행[](<planning_with_approximated_constraint_manifolds_tutorial.md#running-the-database-generator> "이 heading 링크")

MoveIt 자체가 이미 실행 중이라고 가정합니다(예: `roslaunch X_moveit_config demo.launch`를 통해). 그런 다음 [generate_state_database.launch](<https://github.com/moveit/moveit2/blob/main/moveit_planners/ompl/ompl_interface/launch/generate_state_database.launch>)와 유사한 런치 파일을 사용할 수 있습니다.

제약 정의를 포함한 파일을 런치 파일에 전달할 수 있습니다:
    
    
    roslaunch ompl_interface generate_state_database.launch constraints_file:=$(rospack find X_moveit_config)/config/constraints.yaml planning_group:=arm
    

### 내부 구조[](<planning_with_approximated_constraint_manifolds_tutorial.md#internals> "이 heading 링크")

주요 기능은 [ConstraintsLibrary](<../../../api/html/classompl__interface_1_1ConstraintsLibrary.html>) 클래스에 구현되어 있습니다.

제약은 `addConstraintApproximation()`을 호출하여 추가되며, 이 함수를 여러 번 호출하여 근사에 여러 제약을 포함할 수 있습니다. 이 함수는 네 가지 매개변수가 필요합니다:

  * 제약 메시지 (moveit_msgs::Constraints)

  * 로봇 설명 (std::string)

  * 계획 장면 (planning_scene::PlanningScenePtr)

  * 구성 옵션 (ompl_interface::ConstraintApproximationConstructionOptions)




로봇 설명은 이동 그룹의 이름이며, 계획 장면은 해당 로봇 모델로 일반적인 방식으로 초기화되어야 합니다.

제약 메시지와 옵션의 초기화 방법은 아래에서 설명합니다.

### 제약 메시지[](<planning_with_approximated_constraint_manifolds_tutorial.md#constraints-message> "이 heading 링크")

제약 메시지 객체는 일반적인 방식으로 어떤 유형과 필요한 허용오차로 초기화할 수 있습니다. 중요한 점은 메시지의 `name`이 설명적이며 해당 제약에 대해 고유해야 한다는 것입니다. 이 `name`은 근사 데이터베이스를 사용한 계획時に 올바른 제약을 참조하는 데 사용됩니다.

### 구성 옵션[](<planning_with_approximated_constraint_manifolds_tutorial.md#construction-options> "이 heading 링크")

`ompl_interface::ConstraintApproximationConstructionOptions` 객체는 근사 매니폴드의 다양한 특징을 지정합니다. 예를 들어 크기, 밀도, 공간 매개변수화 유형 등이 있습니다. 아래는 각 옵션에 대한 개요입니다:

  * **unsigned int** samples - 근사 그래프의 크기

  * **unsigned int** edges_per_sample - 근사 그래프의 차수

  * **double** max_edge_length - 가장자리 삽입을 위한 거리 임계값

  * **bool** explicit_motions - 가장자리가 제약을 따라야 하는지 여부를 정의

  * **double** explicit_points_resolution - 제약 검사를 위한 가장자리 보간 해상도

  * **unsigned int** max_explicit_points - 가장자리 검사를 위한 최대 점 개수


#### 그래프 크기[](<planning_with_approximated_constraint_manifolds_tutorial.md#graph-size> "이 heading 링크")

명백히 안정적인 계획 결과를 위해서는詳細한 근사가 필요하므로, **samples** 값이 높을수록 성능이 더 신뢰할 수 있습니다. 그러나 값이 높을수록 데이터베이스 구축 시간이 선형적으로 증가합니다. 적절한 매니폴드 크기를 찾는 문제는 제약이 얼마나 제한적인지에 크게 의존합니다. 대부분의 제약에 대해서는 논문에서 제안한 대로 1000에서 10000 사이의 값을 사용하면 충분하며, 더 높은 값에서는 눈에 띄는 개선이 없습니다.

#### 가장자리[](<planning_with_approximated_constraint_manifolds_tutorial.md#edges> "이 heading 링크")

매니폴드에 가장자리를 추가하는 것은 **선택 사항**이며, **edges_per_sample**을 0으로 설정하여 비활성화할 수 있습니다. 대부분의 경우 가장자리가 없어도 궤적 계획이 잘 작동합니다. 이는 샘플링 프로세스가 상태만 필요로 하기 때문입니다. **max_edge_length**는 두 상태 사이의 최대 거리를 정의하며, 이 거리 내에서 가장자리를 추가할 수 있습니다. **explicit_motions**을 _true_로 설정하면 가장자리도 제약을 따라야 하므로, 인접한 상태 사이의 유효한 경로를 나타냅니다. 이는 근사가 매우 희소하고 많은 영역이 접근하기 어려운 경우에 특히 유리합니다. 이때 절대 거리가 도달 가능성의 정확한 Maß가 아닐 수 있기 때문입니다. 가장자리가 제약을 따르는지 확인하는 것은 상태 쌍 사이의 보간된 점들을 선형적으로 검사하여 수행됩니다. 이 보간 점의 개수는 **explicit_points_resolution**에 가장자리 길이를 곱한 값으로 설정되며, **max_explicit_points**로 제한됩니다.

가장자리를 추가하면 데이터베이스 구축 시간이 크게 증가하며, 명시적 움직임 검사를 추가하면 이에 추가적인 영향이 있습니다. 가장자리에 대해 실험할 때는 **edges_per_sample**과 **max_edge_length** 값을 조정하여 충분히 가까운 상태들이 항상 연결될 수 있도록 해야 합니다. 이는 근사 공간의 크기와 밀도를 분석하고, 상태 간의 실제 거리에 적응시켜 수행해야 합니다.

### 데이터베이스 구축[](<planning_with_approximated_constraint_manifolds_tutorial.md#database-construction> "이 heading 링크")

ConstraintsLibrary 객체에 제약을 추가한 후에는 `saveApproximationConstraints()`를 호출하여 데이터베이스를 구축할 수 있습니다. 이 함수는 데이터베이스를 저장할 상대 디렉터리만 인자로 받습니다.

### 데이터베이스 로드 및 사용[](<planning_with_approximated_constraint_manifolds_tutorial.md#database-loading-and-usage> "이 heading 링크")

제약 데이터베이스는 move group 노드가 시작될 때 ROS 파라미터를 설정하여 로드해야 합니다:
    
    
    <param name="move_group/constraint_approximations_path" value="<path_to_database>"/>
    

데이터베이스가 찾 успешно적으로 로드되었는지 확인하려면 로그에서 해당 이름의 제약이 표시되는지 확인하십시오.

계획을 수행하려면 일반적인 방식으로 제약 메시지를 초기화하고, 데이터베이스를 구성할 때 사용했던 정확한 이름을 메시지의 이름으로 설정해야 합니다. 또한 planners가 기본적으로 상태만 샘플링하고 경로 보간 중에는 반드시 제약을 따르지 않기 때문에, 동일한 값과 허용오차를 다시 지정해야 합니다. 올바르게 이름이 지정된 제약 메시지만 초기화하고 제약 자체는 초기화하지 않으면 데이터베이스를 사용하겠지만, 이로 인해 잘못된 경로가 생성될 수 있습니다.
