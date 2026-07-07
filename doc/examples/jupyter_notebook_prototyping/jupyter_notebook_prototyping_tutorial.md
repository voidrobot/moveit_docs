---
source: https://moveit.picknik.ai/main/doc/examples/jupyter_notebook_prototyping/jupyter_notebook_prototyping_tutorial.html
---

# Jupyter 노트북 프로토타이핑[](<jupyter_notebook_prototyping_tutorial.md#jupyter-notebook-prototyping> "Link to this heading")

이 튜토리얼에서는 Jupyter 노트북과 함께 MoveIt 2 Python API를 사용하는 방법을 배우게 됩니다. 이 튜토리얼은 다음과 같은 섹션으로 나뉩니다:

  * **시작하기:** 튜토리얼 설정 요구사항 개요.

  * **launch 파일 이해:** launch 파일 사양 개요.

  * **노트북 설정:** 노트북 임포트 및 구성.

  * **motion planning 예제:** `moveit_py` API를 사용하여 움직임을 계획하는 예제.

  * **teleoperation 예제:** `moveit_py` API를 사용하여 조이스틱으로 로봇을 원격 조작하는 예제.




이 튜토리얼의 코드는 [여기](<https://github.com/peterdavidfagan/moveit2_tutorials/tree/moveit_py_notebook_tutorial/doc/examples/jupyter_notebook_prototyping>)에서 찾을 수 있습니다.

## 시작하기[](<jupyter_notebook_prototyping_tutorial.md#getting-started> "Link to this heading")

이 튜토리얼을 완료하려면 MoveIt 2와 해당 튜토리얼을 포함하는 colcon 워크스페이스를 설정해야 합니다. 이런 워크스페이스를 설정하는 훌륭한 개요는 [시작하기 가이드](<../../tutorials/getting_started/getting_started.md>)에서 제공됩니다.

워크스페이스를 설정한 후 다음 명령어를 실행하여 이 튜토리얼의 코드를 실행할 수 있습니다(이 튜토리얼의 서보 섹션은 PS4 듀얼쇼크가 필요하며, 가지고 있지 않다면 이 매개변수를 false로 설정하는 것을 고려하세요):
    
    
    ros2 launch moveit2_tutorials jupyter_notebook_prototyping.launch.py start_servo:=true
    

  * 이 명령어는 튜토리얼을 완료하는 데 필요한 노드들을 실행합니다.

  * 중요하게도, 이 명령어는 튜토리얼의 코드를 실행하기 위해 연결할 수 있는 jupyter 노트북 서버도 실행합니다.

  * 브라우저에서 자동으로 jupyter 노트북 인터페이스가 열리지 않는다면, 브라우저에서 <http://localhost:8888>로 이동하여 노트북 서버에 연결할 수 있습니다.

  * 터미널에서 launch 파일을 실행할 때 출력된 토큰을 입력해야 하며, 이 토큰을 입력하여 노트북 서버에 연결할 수 있습니다.

  * 터미널 출력에 토큰이 포함된 URL도 출력되므로, 이를 직접 사용하여 토큰을 수동으로 입력하지 않고도 노트북 서버에 연결할 수 있습니다.




이러한 단계를 완료하면 튜토리얼을 진행할 준비가 됩니다. 노트북 코드를 실행하기 전에 launch 파일 사양에 대한 간단한 개요를 제공하여 노트북 인스턴스를 실행하는 방법을 이해하도록 하겠습니다.

## launch 파일 이해[](<jupyter_notebook_prototyping_tutorial.md#understanding-the-launch-file> "Link to this heading")

이 튜토리얼에서 사용되는 [launch 파일](<https://github.com/peterdavidfagan/moveit2_tutorials/blob/moveit_py_notebook_tutorial/doc/examples/jupyter_notebook_prototyping/launch/jupyter_notebook_prototyping.launch.py>)과 다른 튜토리얼에서 사용되는 launch 파일 간의 차이점은 jupyter 노트북 서버를 시작한다는 것입니다. 일반적인 launch 파일 코드를 간단히 검토하고 주로 노트북 서버를 시작하는 부분에 집중하겠습니다.

필요한 패키지 가져오기:
    
    
    import os
    import yaml
    from launch import LaunchDescription
    from launch.actions import ExecuteProcess, DeclareLaunchArgument
    from launch.substitutions import LaunchConfiguration
    from launch_ros.actions import Node, SetParameter
    from ament_index_python.packages import get_package_share_directory
    from moveit_configs_utils import MoveItConfigsBuilder
    

YAML 파일을 로드하는 유틸리티 정의:
    
    
    def load_yaml(package_name, file_path):
            package_path = get_package_share_directory(package_name)
            absolute_file_path = os.path.join(package_path, file_path)
    
            try:
                    with open(absolute_file_path, 'r') as file:
                    return yaml.safe_load(file)
            except EnvironmentError:  # parent of IOError, OSError *and* WindowsError where available
                    return None
    

서보 노드를 시작하는 launch 인수 정의:
    
    
    start_servo = LaunchConfiguration('start_servo')
    
    start_servo_arg = DeclareLaunchArgument(
            'start_servo',
            default_value='false',
            description='Start the servo node.')
    

MoveIt 구성 정의. 이 단계는 이후 노트북 구성 시에도 중요합니다.
    
    
    moveit_config = (
            MoveItConfigsBuilder(
                    robot_name="panda", package_name="moveit_resources_panda_moveit_config"
            )
            .robot_description(file_path="config/panda.urdf.xacro")
            .trajectory_execution(file_path="config/gripper_moveit_controllers.yaml")
            .moveit_cpp(
                    file_path=os.path.join(
                            get_package_share_directory("moveit2_tutorials"),
                            "config",
                            "jupyter_notebook_prototyping.yaml"
                    )
            )
            .to_moveit_configs()
    )
    

MoveIt 구성을 정의한 후 다음과 같은 노드들을 시작합니다:

  * **rviz_node:** 시각화 목적으로 rviz2를 시작합니다.

  * **static_tf:** 세계 프레임과 판다 베이스 프레임 사이의 정적 변환을 게시합니다.

  * **robot_state_publisher:** 업데이트된 로봇 상태 정보(변환)를 게시합니다.

  * **ros2_control_node:** 조인트 그룹을 제어하는 데 사용됩니다.



    
    
    rviz_config_file = os.path.join(
            get_package_share_directory("moveit2_tutorials"),
            "config", "jupyter_notebook_prototyping.rviz",
    )
    rviz_node = Node(
            package="rviz2",
            executable="rviz2",
            output="log",
            arguments=["-d", rviz_config_file],
            parameters=[
                    moveit_config.robot_description,
                    moveit_config.robot_description_semantic,
            ],
    )
    
    static_tf = Node(
            package="tf2_ros",
            executable="static_transform_publisher",
            name="static_transform_publisher",
            output="log",
            arguments=["--frame-id", "world", "--child-frame-id", "panda_link0"],
    )
    
    robot_state_publisher = Node(
            package="robot_state_publisher",
            executable="robot_state_publisher",
            name="robot_state_publisher",
            output="both",
            parameters=[moveit_config.robot_description],
    )
    
    ros2_controllers_path = os.path.join(
            get_package_share_directory("moveit_resources_panda_moveit_config"),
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
    
    load_controllers = []
    for controller in [
            "panda_arm_controller",
            "panda_hand_controller",
            "joint_state_broadcaster",
    ]:
            load_controllers += [
                    ExecuteProcess(
                    cmd=["ros2 run controller_manager spawner {}".format(controller)],
                    shell=True,
                    output="screen",)
                    ]
    

이러한 노드들의 설정을 정의한 후, jupyter 노트북 서버를 시작하는 프로세스도 정의합니다:
    
    
    notebook_dir = os.path.join(get_package_share_directory("moveit2_tutorials"), "src")
    start_notebook = ExecuteProcess(
            cmd=["cd {} && python3 -m notebook".format(notebook_dir)],
            shell=True,
            output="screen",
    )
    

서보를 시작하고 싶다면 조이 및 서보 노드도 정의합니다. 마지막으로 `LaunchDescription`을 반환합니다:
    
    
    if start_servo:
            servo_yaml = load_yaml("moveit_servo", "config/panda_simulated_config.yaml")
            servo_params = {"moveit_servo": servo_yaml}
    
            joy_node = Node(
                    package="joy",
                    executable="joy_node",
                    name="joy_node",
                    output="screen",
            )
    
            servo_node = Node(
                    package="moveit_servo",
                    executable="servo_node_main",
                    parameters=[
                            servo_params,
                            moveit_config.robot_description,
                            moveit_config.robot_description_semantic,
                            moveit_config.robot_description_kinematics,
                    ],
                    output="screen",
            )
    
            return LaunchDescription(
                    [
                    start_servo_arg,
                    start_notebook,
                    static_tf,
                    robot_state_publisher,
                    rviz_node,
                    ros2_control_node,
                    joy_node,
                    servo_node,
            ]
            + load_controllers
            )
    

서보를 시작하지 않는다면, 정의한 다른 모든 노드와 프로세스를 포함하는 launch 설명을 반환합니다:
    
    
    return LaunchDescription(
            [
            start_servo_arg,
            static_tf,
            robot_state_publisher,
            rviz_node,
            ros2_control_node,
            start_notebook,
            ]
            + load_controllers
            )
    

## 노트북 설정[](<jupyter_notebook_prototyping_tutorial.md#notebook-setup> "Link to this heading")

이제 jupyter 노트북 서버를 실행했으므로 노트북에서 코드를 실행할 수 있습니다. 첫 번째 단계는 필요한 패키지를 가져오는 것입니다:
    
    
    import os
    import sys
    import yaml
    import rclpy
    import numpy as np
    
    # message libraries
    from geometry_msgs.msg import PoseStamped, Pose
    
    # moveit_py
    from moveit.planning import MoveItPy
    from moveit.core.robot_state import RobotState
    
    # config file libraries
    from moveit_configs_utils import MoveItConfigsBuilder
    from ament_index_python.packages import get_package_share_directory
    

필요한 패키지를 가져온 후 `moveit_py` 노드 구성을 정의해야 합니다. 이를 위해 `MoveItConfigsBuilder`를 다음과 같이 사용합니다:
    
    
    moveit_config = (
            MoveItConfigsBuilder(robot_name="panda", package_name="moveit_resources_panda_moveit_config")
            .robot_description(file_path="config/panda.urdf.xacro")
            .trajectory_execution(file_path="config/gripper_moveit_controllers.yaml")
            .moveit_cpp(
                    file_path=os.path.join(
                            get_package_share_directory("moveit2_tutorials"),
                            "config",
                            "jupyter_notebook_prototyping.yaml",
                    )
            )
            .to_moveit_configs()
    ).to_dict()
    

여기서 생성된 구성 인스턴스를 딕셔너리로 변환하여 `moveit_py` 노드를 초기화하는 데 사용합니다.最後に `moveit_py` 노드를 초기화합니다:
    
    
    # initialise rclpy (only for logging purposes)
    rclpy.init()
    
    # instantiate moveit_py instance and a planning component for the panda_arm
    panda = MoveItPy(node_name="moveit_py", config_dict=moveit_config)
    panda_arm = panda.get_planning_component("panda_arm")
    

## motion planning 예제[](<jupyter_notebook_prototyping_tutorial.md#motion-planning-example> "Link to this heading")

먼저 나중에 계획 및 실행된 궤적을 계획하고 실행할 때 사용할 헬퍼 함수를 생성합니다:
    
    
    def plan_and_execute(
            robot,
            planning_component,
            single_plan_parameters=None,
            multi_plan_parameters=None,
    ):
            """A helper function to plan and execute a motion."""
            # plan to goal
            if multi_plan_parameters is not None:
                    plan_result = planning_component.plan(
                            multi_plan_parameters=multi_plan_parameters
                    )
            elif single_plan_parameters is not None:
                    plan_result = planning_component.plan(
                    single_plan_parameters=single_plan_parameters
            )
            else:
                    plan_result = planning_component.plan()
    
            # execute the plan
            if plan_result:
                    robot_trajectory = plan_result.trajectory
                    robot.execute(robot_trajectory, controllers=[])
            else:
                    print("Planning failed")
    

노트북 내에서 간단한 움직임의 계획 및 실행을 보여주기 시작할 수 있습니다:
    
    
    # set plan start state using predefined state
    panda_arm.set_start_state("ready")
    
    # set pose goal using predefined state
    panda_arm.set_goal_state(configuration_name = "extended")
    
    # plan to goal
    plan_and_execute(panda, panda_arm)
    

노트북을 사용하여 계획 및 실행 과정을 상호작용적으로 수행할 수 있습니다(모션 계획 API의 추가 세부 정보는 motion planning 튜토리얼 참조). 코드를 개발하는 중에 다음과 같이 실수를 할 수 있다고 가정해 보겠습니다:
    
    
    # set plan start state using predefined state
    panda_arm.set_start_state("ready") # This conflicts with the current robot configuration and will cause an error
    
    # set goal using a pose message this time
    pose_goal = PoseStamped()
    pose_goal.header.frame_id = "panda_link0"
    pose_goal.pose.orientation.w = 1.0
    pose_goal.pose.position.x = 0.28
    pose_goal.pose.position.y = -0.2
    pose_goal.pose.position.z = 0.5
    panda_arm.set_goal_state(pose_stamped_msg = pose_goal, pose_link = "panda_link8")
    
    # plan to goal
    plan_and_execute(panda, panda_arm)
    

노트북을 사용하고 있으므로 어떤 파일도 다시 컴파일하지 않고도 이 실수를 쉽게 수정할 수 있습니다. 위의 노트북을 아래와 같이 편집하고 셀을 다시 실행하기만 하면 됩니다:
    
    
    # set plan start state using predefined state
    panda_arm.set_start_state_to_current_state()
    
    # set goal using a pose message this time
    pose_goal = PoseStamped()
    pose_goal.header.frame_id = "panda_link0"
    pose_goal.pose.orientation.w = 1.0
    pose_goal.pose.position.x = 0.28
    pose_goal.pose.position.y = -0.2
    pose_goal.pose.position.z = 0.5
    panda_arm.set_goal_state(pose_stamped_msg = pose_goal, pose_link = "panda_link8")
    
    # plan to goal
    plan_and_execute(panda, panda_arm)
    

## teleoperation 예제[](<jupyter_notebook_prototyping_tutorial.md#teleoperation-example> "Link to this heading")

로봇의 실시간 원격 조작을 수행하고 싶을 수도 있습니다. Python API를 사용하면 모든 프로세스를 종료하고 다시 시작하지 않고도 대화형으로 텔레오퍼레이션을 시작/중지할 수 있습니다. 이 예제에서는 노트북을 통해 로봇을 텔레오퍼레이션하고, 모션 플래닝을 수행한 후 다시 텔레오퍼레이션하는 동기를 부여하는 예시를 보여줍니다.

이 섹션에서는 `moveit_py`로 텔레오퍼레이션을 지원하는 장치가 필요하며, 여기서는 PS4 듀얼쇼크 컨트롤러를 사용합니다.

로봇의 텔레오퍼레이션을 시작하려면 PS4 듀얼쇼크 컨트롤러를 텔레오퍼레이션 장치로 인스턴스화합니다:
    
    
    from moveit.servo_client.devices.ps4_dualshock import PS4DualShockTeleop
    
    # instantiate the teleoperating device
    ps4 = PS4DualShockTeleop(ee_frame_name="panda_link8")
    
    # start teleloperating the robot
    ps4.start_teleop()
    

로봇을 기본 구성으로 되돌리기 위해 모션 플래닝을 수행하고 싶다면, 단순히 로봇의 텔레오퍼레이션을 중지하고 아래와 같이 기존 모션 플래닝 API를 활용할 수 있습니다:
    
    
    # stop teleoperating the robot
    ps4.stop_teleop()
    
    # plan and execute
    # set plan start state using predefined state
    panda_arm.set_start_state_to_current_state()
    
    # set pose goal using predefined state
    panda_arm.set_goal_state(configuration_name = "ready")
    
    # plan to goal
    plan_and_execute(panda, panda_arm)
    

이렇게 하면 로봇이 기본 구성으로 돌아옵니다. 이 구성에서 다시 로봇의 텔레오퍼레이션을 시작할 수 있습니다:
    
    
    ps4.start_teleop()
    
