---
source: https://moveit.picknik.ai/main/doc/how_to_guides/moveit_configuration/moveit_configuration_tutorial.html
---

# MoveIt 구성[](<moveit_configuration_tutorial.md#moveit-configuration> "이 제목으로 링크")

로봇용 MoveIt을 구성하는 권장 방법은 MoveIt 구성을 포함하는 colcon 패키지를 만드는 것입니다.

`my_robot`라는 로봇의 구성 패키지를 만들고자 한다고 가정해 보겠습니다. 이를 위해 `my_robot_moveit_config`라는 이름의 colcon 패키지를 생성할 수 있으며, 구조는 다음과 같습니다:
    
    
    my_robot_moveit_config
        config/
            kinematics.yaml
            joint_limits.yaml
            *_planning.yaml
            moveit_controllers.yaml
            moveit_cpp.yaml
            sensors_3d.yaml
            ...
        launch/
        .setup_assistant
        CMakeLists.txt
        package.xml
    

수동으로 이러한 패키지를 만들거나, 로봇 설명 파일(URDF 또는 xacro)을 입력으로 받아 [MoveIt Setup Assistant](<../../examples/setup_assistant/setup_assistant_tutorial.md>)를 사용해 자동으로 생성할 수 있습니다.

작동하는 MoveIt 구성 패키지의 예시는 [moveit_resources](<https://github.com/moveit/moveit_resources/tree/ros2>) 저장소를 참조하세요.

## 구성 파일 개요[](<moveit_configuration_tutorial.md#configuration-files-overview> "이 제목으로 링크")

MoveIt 구성 패키지의 `config/` 폴더에는 MoveIt의 다양한 기능에 대한 매개변수를 설명하는 여러 파일이 포함됩니다.

실행 시간에 필요한 기능에 따라 이러한 파일 중 일부는 선택 사항일 수 있다는 점에 유의하세요.

### 로봇 설명[](<moveit_configuration_tutorial.md#robot-description> "이 제목으로 링크")

이것은 MoveIt 구성 패키지에서 가장 중요한 정보입니다. 로봇의 운동학, 계획 그룹, 충돌 규칙 등을 설명하기 위해 이 폴더에 URDF 및 SRDF 파일이 반드시 존재해야 합니다. 이러한 파일에 대해 자세히 알아보려면 [URDF/SRDF 개요](<../../examples/urdf_srdf/urdf_srdf_tutorial.md>)를 참조하세요.

### 관절 제한[](<moveit_configuration_tutorial.md#joint-limits> "이 제목으로 링크")

URDF 파일 사양은 관절 위치 및 속도 제한을 설정할 수 있도록 허용합니다. 그러나 기본 로봇 설명 파일을 수정하지 않고 MoveIt을 사용한 움직임 계획에 대해 다른 관절 제한을 정의하고 싶을 수 있습니다. 또한, MoveIt의 일부 기능은 가속 및 저지 제한과 같은 추가 유형의 관절 제한을 사용하며, 이는 URDF에서 지정할 수 없습니다.

이 파일의 기본 위치는 `config/joint_limits.yaml`입니다.

두 개의 관절을 가진 간단한 로봇에 대한 관절 제한 파일의 예시 조각은 다음과 같습니다:
    
    
    joint_limits:
        joint1:
            has_velocity_limits: true
            max_velocity: 2.0
            has_acceleration_limits: true
            max_acceleration: 4.0
            has_jerk_limits: false
        panda_joint2:
            has_velocity_limits: true
            max_velocity: 1.5
            has_acceleration_limits: true
            max_acceleration: 3.0
            has_jerk_limits: false
    

### 역운동학(IK) 솔버[](<moveit_configuration_tutorial.md#inverse-kinematics-ik-solver> "이 제목으로 링크")

MoveIt의 많은 움직임 계획 애플리케이션은 역운동학을 풀어야 합니다.

IK 솔버 플러그인 자체와 그 매개변수는 기본 위치가 `config/kinematics.yaml`인 파일을 통해 구성됩니다.

자세한 내용은 [Kinematics 구성](<../../examples/kinematics_configuration/kinematics_configuration_tutorial.md>)을 참조하세요.

### 움직임 계획 구성[](<moveit_configuration_tutorial.md#motion-planning-configuration> "이 제목으로 링크")

MoveIt에서 사용 가능한 각 유형의 움직임 계획자 플러그인마다 해당하는 `config/*_planning.yaml` 파일이 있으며, 이 파일에는 그 구성이 설명됩니다. 예를 들어, [OMPL](<../../examples/ompl_interface/ompl_interface_tutorial.md>)와 [Pilz Industrial Motion Planner](<../pilz_industrial_motion_planner/pilz_industrial_motion_planner.md>)를 모두 사용할 수 있는 로봇은 다음과 같은 폴더 구조를 갖게 됩니다:
    
    
    my_robot_moveit_config
        config/
            ompl_planning.yaml
            pilz_industrial_motion_planner_planning.yaml
            ...
        ...
    

기본적으로 이 `config/*_planning.yaml` 패턴과 일치하는 모든 매개변수 파일이 로드됩니다. OMPL이 계획 파이프라인으로 구성되어 있다면それが 기본값이 되며, 그렇지 않다면 목록에서 첫 번째 파이프라인이 기본값이 됩니다.

개별 계획 구성 파일의 내용에 대해 자세히 알아보려면 해당 계획자에 대한 구성 문서를 참조하세요.

### 경로 실행 구성[](<moveit_configuration_tutorial.md#trajectory-execution-configuration> "이 제목으로 링크")

MoveIt은 일반적으로 [JointTrajectoryController](<https://github.com/ros-controls/ros2_controllers/tree/master/joint_trajectory_controller>)로 manipulator 움직임 명령을 게시합니다. 자세한 내용은 [Low Level 컨트롤러](<../../examples/controller_configuration/controller_configuration_tutorial.md>) 섹션을 참조하세요.

경로 실행 정보의 기본 위치는 `config/moveit_controllers.yaml`입니다.

### MoveItCpp 구성[](<moveit_configuration_tutorial.md#moveitcpp-configuration> "이 제목으로 링크")

[MoveItCpp](<../../examples/moveit_cpp/moveitcpp_tutorial.md>)를 사용하는 경우, 필요한 모든 매개변수를 정의하는 파일을 만들 수 있습니다.

이 파일의 기본 위치는 `config/moveit_cpp.yaml`입니다.

### 3D 인식 구성[](<moveit_configuration_tutorial.md#d-perception-configuration> "이 제목으로 링크")

3D 포인트 클라우드를 생성하여 움직임 계획에 사용할 수 있는 인식 센서를 사용하는 경우, MoveIt에 대한 해당 설정을 구성할 수 있습니다. 자세한 내용은 [인식 파이프라인 튜토리얼](<../../examples/perception_pipeline/perception_pipeline_tutorial.md>)를 참조하세요.

이 파일의 기본 위치는 `config/sensors_3d.yaml`입니다.

### 구성 매개변수를 런치 파일에 로드하기[](<moveit_configuration_tutorial.md#loading-configuration-parameters-into-launch-files> "이 제목으로 링크")

MoveIt 구성 패키지에서 매개변수를 쉽게 로드하여 ROS 2 런치 파일에서 사용하기 위해, MoveIt은 `MoveItConfigsBuilder` 유틸리티를 제공합니다. `my_robot_moveit_config` 패키지에서 구성 매개변수를 로드하려면:
    
    
    from moveit_configs_utils import MoveItConfigsBuilder
    
    moveit_config = (
        MoveItConfigsBuilder("my_robot")
        .to_moveit_configs()
    )
    

그 후, 노드를 실행할 때 완전한 구성 매개변수 세트를 사용할 수 있습니다:
    
    
    from launch_ros.actions import Node
    
    my_node = Node(
        package="my_package",
        executable="my_executable",
        parameters=[moveit_config.to_dict()],
    )
    

또는 다음과 같이 선택한 하위 구성 요소만 포함할 수 있습니다:
    
    
    from launch_ros.actions import Node
    
    my_node = Node(
        package="my_package",
        executable="my_executable",
        parameters=[
            moveit_config.robot_description,
            moveit_config.robot_description_semantic,
            moveit_config.robot_description_kinematics,
        ],
    )
    

위 구문은 이 문서에서 설명한 기본 파일 이름 지정 패턴과 일치하는 구성 파일을 자동으로 찾습니다. 다른 이름 지정 규칙을 사용하는 경우, `MoveItConfigsBuilder`에서 제공하는 함수를 사용하여 파일 이름을 직접 설정할 수 있습니다. 예를 들어, 비기본 로봇 설명 및 IK 솔버 파일 경로를 사용하고 계획 파이프라인을 구성하려면:
    
    
    from moveit_configs_utils import MoveItConfigsBuilder
    
    moveit_config = (
        MoveItConfigsBuilder("my_robot")
        .robot_description(file_path="config/my_robot.urdf.xacro")
        .robot_description_kinematics(file_path="config/my_kinematics_solver.yaml")
        .planning_pipelines(
            pipelines=["ompl", "pilz_industrial_motion_planner"],
            default_planning_pipeline="pilz_industrial_motion_planner",
        )
        .to_moveit_configs()
    )
    

이 페이지를 읽었다면, 이제 MoveIt 2 튜토리얼 전반에서 제공되는 런치 파일을 더 잘 이해하고, 외부에서 만나는 다른 MoveIt 구성 패키지도 보다 쉽게 다룰 수 있을 것입니다.
