---
source: https://moveit.picknik.ai/main/doc/how_to_guides/moveit_launch_files/moveit_launch_files_tutorial.html
---

# MoveIt에서의 Launch Files[](<moveit_launch_files_tutorial.md#launch-files-in-moveit> "이 제목으로 링크")

MoveIt 튜토리얼의 많은 부분과 야생에서 마주치는 MoveIt 패키지들은 ROS 2 launch 파일을 사용합니다.

이 튜토리얼은 작동하는 MoveIt 예제를 설정하는 일반적인 Python launch 파일을 안내합니다. 우리는 [시작하기 튜토리얼 launch 파일](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/quickstart_in_rviz/launch/demo.launch.py>)을 상세히 살펴봄으로써これを 수행합니다.

일반적인 launch 파일에 익숙하지 않다면, 먼저 [ROS 2 문서](<https://docs.ros.org/en/rolling/Tutorials/Intermediate/Launch/Creating-Launch-Files.html>)를 참조하세요.

## MoveIt 구성 로드하기[](<moveit_launch_files_tutorial.md#loading-the-moveit-configuration> "이 제목으로 링크")

MoveIt은 로봇 설명 및 시맨틱 설명 파일([URDF 및 SRDF](<../../examples/urdf_srdf/urdf_srdf_tutorial.md#urdf-and-srdf>)), 모션 계획 및 키네마틱스 플러그인, trajectory 실행 등을 포함하기 위해 여러 구성 매개변수가 필요합니다. 이러한 매개변수는 보통 [MoveIt 구성](<../moveit_configuration/moveit_configuration_tutorial.md#moveit-configuration>) 패키지에 포함됩니다.

MoveIt 구성 패키지를 가리키는 편리한 방법은 Python launch 파일에서 `MoveItConfigsBuilder` 유틸리티를 사용하는 것입니다.
    
    
    from moveit_configs_utils import MoveItConfigsBuilder
    
    # Define xacro mappings for the robot description file
    launch_arguments = {
        "robot_ip": "xxx.yyy.zzz.www",
        "use_fake_hardware": "true",
        "gripper": "robotiq_2f_85",
        "dof": "7",
    }
    
    # Load the robot configuration
    moveit_config = (
        MoveItConfigsBuilder(
            "gen3", package_name="kinova_gen3_7dof_robotiq_2f_85_moveit_config"
        )
        .robot_description(mappings=launch_arguments)
        .trajectory_execution(file_path="config/moveit_controllers.yaml")
        .planning_scene_monitor(
            publish_robot_description=True, publish_robot_description_semantic=True
        )
        .planning_pipelines(
            pipelines=["ompl", "stomp", "pilz_industrial_motion_planner"]
        )
        .to_moveit_configs()
    )
    

## Move Group 시작하기[](<moveit_launch_files_tutorial.md#launching-move-group> "이 제목으로 링크")

모든 MoveIt 구성 매개변수가 로드된 후, 로드된 전체 MoveIt 매개변수 세트를 사용하여 [Move Group C++ 인터페이스](<../../examples/move_group_interface/move_group_interface_tutorial.md#move-group-interface>)를 시작할 수 있습니다.
    
    
    from launch_ros.actions import Node
    
    run_move_group_node = Node(
        package="moveit_ros_move_group",
        executable="move_group",
        output="screen",
        parameters=[moveit_config.to_dict()],
    )
    

## RViz를 사용한 시각화[](<moveit_launch_files_tutorial.md#visualizing-with-rviz> "이 제목으로 링크")

[MoveIt RViz 빠른 시작](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md#quickstart-in-rviz>) 튜토리얼에서 논의한 바와 같이, RViz를 사용하여 로봇 모델을 시각화하고 모션 계획 작업을 수행할 수 있습니다.

다음 코드는 launch 인수를 사용하여 RViz 구성 파일 이름을 받고, 이를 알려진 패키지 디렉터리의 상대 경로로 묶은 후, RViz 실행 파일을 실행할 때 인수로 지정합니다.
    
    
    from launch.actions import DeclareLaunchArgument
    from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
    from launch_ros.substitutions import FindPackageShare
    
    # Get the path to the RViz configuration file
    rviz_config_arg = DeclareLaunchArgument(
        "rviz_config",
        default_value="kinova_moveit_config_demo.rviz",
        description="RViz 구성 파일",
    )
    rviz_base = LaunchConfiguration("rviz_config")
    rviz_config = PathJoinSubstitution(
        [FindPackageShare("moveit2_tutorials"), "launch", rviz_base]
    )
    
    # Launch RViz
    rviz_node = Node(
        package="rviz2",
        executable="rviz2",
        output="log",
        arguments=["-d", rviz_config],
        parameters=[
            moveit_config.robot_description,
            moveit_config.robot_description_semantic,
            moveit_config.robot_description_kinematics,
            moveit_config.planning_pipelines,
            moveit_config.joint_limits,
        ],
    )
    

## `tf2`로 트랜스폼 퍼블리시하기[](<moveit_launch_files_tutorial.md#publishing-transforms-to-tf2> "이 제목으로 링크")

ROS 생태계의 많은 도구는 모션 계획에서 MoveIt의 중요한 부분인 좌표 변환을 나타내기 위해 [tf2](<https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Tf2.html>) 라이브러리를 사용합니다.

따라서, 우리의 launch 파일은 `tf2`에 고정(정적) 및 동적 이름을 모두 퍼블리시하는 노드를 포함합니다. 우리 경우, 다음이 필요합니다:

  * `world` 프레임과 로봇 설명의 기본 프레임인 `base_link` 사이의 정적 트랜스폼.

  * 로봇의 조인트 상태를 듣고, 로봇의 URDF 모델을 사용하여 프레임 변환을 계산하여 `tf2`로 퍼블리시하는 [로봇 상태 퍼블리셔](<https://github.com/ros/robot_state_publisher>) 노드.



    
    
    # Static TF
    static_tf = Node(
        package="tf2_ros",
        executable="static_transform_publisher",
        name="static_transform_publisher",
        output="log",
        arguments=["--frame-id", "world", "--child-frame-id", "base_link"],
    )
    
    # Publish TF
    robot_state_publisher = Node(
        package="robot_state_publisher",
        executable="robot_state_publisher",
        name="robot_state_publisher",
        output="both",
        parameters=[moveit_config.robot_description],
    )
    

## trajectory 실행을 위한 `ros2_control` 설정하기[](<moveit_launch_files_tutorial.md#setting-up-ros2-control-for-trajectory-execution> "이 제목으로 링크")

MoveIt은 일반적으로 컨트롤러가 이러한 트랙젝트를 실행할 수 있는 로봇에 전송하여 실행할 수 있는 조인트 트랙젝트를 생성합니다. 가장 일반적으로, 이를 달성하기 위해 [ros2_control](<https://control.ros.org/master/index.html>) 라이브러리에 연결합니다.

`ros2_control`은 실제 로봇 하드웨어 또는 Gazebo나 NVIDIA Isaac Sim과 같은 물리 기반 시뮬레이터의 로봇에 연결할 수 있도록 허용하지만, 또한 간단하고 이상화된 시뮬레이션을 위한 [모크 컴포넌트](<https://control.ros.org/master/doc/ros2_control/hardware_interface/doc/mock_components_userdoc.html>) 기능을 노출합니다. 우리의 예시에서, 이는 앞서 정의한 `use_fake_hardware` xacro 매개변수를 URDF 수준에서 구성합니다. 핵심 아이디어는 어떤 하드웨어(시뮬레이션 또는 실제)가 실행되든 관계없이, `ros2_control` 런치는 동일하게 유지된다는 것입니다.

`ros2_control` 시작은 트랙젝트 실행에 필요한 컨트롤러 목록을 스폰하는 컨트롤러 매니저 노드를 시작하는 것을 포함합니다. 우리의 예시에서, 우리는 다음과 같은 것을 가지고 있습니다:

  * 로봇 상태 퍼블리셔가 `tf2`로 프레임을 전송하는 데 필요한 조인트 상태를 퍼블리시하는 조인트 상태 브로드캐스터.

  * arm 액추에이터를 위한 조인트 트랙젝트 컨트롤러.

  * 평행 Jaw 그리퍼를 위한 그리퍼 액션 컨트롤러.



    
    
    ros2_controllers_path = os.path.join(
        get_package_share_directory("kinova_gen3_7dof_robotiq_2f_85_moveit_config"),
        "config",
        "ros2_controllers.yaml",
    )
    ros2_control_node = Node(
        package="controller_manager",
        executable="ros2_control_node",
        parameters=[ros2_controllers_path],
        remappings=[
            ("/controller_manager/robot_description", "/robot_description"),
        ],
        output="both",
    )
    
    joint_state_broadcaster_spawner = Node(
        package="controller_manager",
        executable="spawner",
        arguments=[
            "joint_state_broadcaster",
            "--controller-manager",
            "/controller_manager",
        ],
    )
    
    arm_controller_spawner = Node(
        package="controller_manager",
        executable="spawner",
        arguments=["joint_trajectory_controller", "-c", "/controller_manager"],
    )
    
    hand_controller_spawner = Node(
        package="controller_manager",
        executable="spawner",
        arguments=["robotiq_gripper_controller", "-c", "/controller_manager"],
    )
    

## 모든 노드 실행하기[](<moveit_launch_files_tutorial.md#launching-all-the-nodes> "이 제목으로 링크")

마지막으로, 이전 섹션에서 설명한 모든 것을 실제로 실행하도록 launch 파일에 지시할 수 있습니다.
    
    
    # ... all our imports go here
    
    def generate_launch_description():
    
        # ... all our other code goes here
    
        return LaunchDescription(
            [
                rviz_config_arg,
                rviz_node,
                static_tf,
                robot_state_publisher,
                run_move_group_node,
                ros2_control_node,
                joint_state_broadcaster_spawner,
                arm_controller_spawner,
                hand_controller_spawner,
            ]
        )
    
