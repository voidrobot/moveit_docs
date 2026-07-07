---
source: https://moveit.picknik.ai/main/doc/examples/realtime_servo/realtime_servo_tutorial.html
---

# Realtime Servo[](<realtime_servo_tutorial.md#realtime-servo> "이 제목으로 링크")

MoveIt Servo는 로봇 팔의 실시간 제어를 용이하게 합니다.

MoveIt Servo는 다음 유형의 명령 중 하나를 받아들입니다:

>   1. 개별 관절 속도.
> 
>   2. 엔드 이펙터의 원하는 속도.
> 
>   3. 엔드 이펙터의 원하는 포즈.
> 
> 


이를 통해 다양한 입력 방식의 원격 조작이 가능하거나, 시각적 서보 또는 폐쇄 루프 위치 제어와 같이 다른 자율 소프트웨어가 로봇을 제어할 수 있습니다.

## 시작하기[](<realtime_servo_tutorial.md#getting-started> "이 제목으로 링크")

아직 수행하지 않았다면 [Getting Started](../../tutorials/getting_started/getting_started.md)의 단계를 완료했는지 확인하세요.

## 설계 개요[](<realtime_servo_tutorial.md#design-overview> "이 제목으로 링크")

MoveIt Servo는 두 가지 주요 부분으로 구성됩니다. C++ 인터페이스를 제공하는 핵심 구현인 `Servo`와, C++ 인터페이스를 래핑하고 ROS 인터페이스를 제공하는 `ServoNode`입니다. Servo의 구성은 [servo_parameters.yaml](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/config/servo_parameters.yaml>)에 지정된 ROS 매개변수를 통해 이루어집니다.

서보 기능 외에도 MoveIt Servo는 다음과 같은 편리한 기능을 제공합니다:

>   * 특이점 확인
> 
>   * 충돌 확인
> 
>   * 움직임 부드럽게 하기
> 
>   * 관절 위치 및 속도 제한 적용
> 
> 


특이점 확인과 충돌 확인은 특이점이나 충돌(자기 충돌 또는 다른 물체와의 충돌)에 접근할 때 속도를 축소하는 안전 기능입니다. 충돌 확인 및 부드럽게하기는 `check_collisions` 매개변수와 `use_smoothing` 매개변수를 사용하여 각각 비활성화할 수 있는 선택적 기능입니다.

역운동학은 제공된 경우 역 자코비안 또는 로봇의 IK 솔버를 통해 처리됩니다.

### Servo에서의 역운동학[](<realtime_servo_tutorial.md#inverse-kinematics-in-servo> "이 제목으로 링크")

역운동학은 MoveIt Servo 내에서 역 자코비안 계산을 통해 내부적으로 처리될 수 있습니다. 그러나 IK 플러그인을 사용할 수도 있습니다. MoveIt Servo에서 IK 플러그인을 사용하도록 구성하려면, 로봇 구성 패키지에서 `kinematics.yaml` 파일에서 하나를 정의해야 합니다. 예를 들어 [Panda 구성 패키지](<https://github.com/moveit/moveit_resources/tree/ros2/panda_moveit_config/config/kinematics.yaml>)에 있는 파일과 같습니다. 여러 IK 플러그인이 [MoveIt 내에서](<https://github.com/moveit/moveit2/blob/main/moveit_kinematics>) 그리고 [외부에서](<https://github.com/PickNikRobotics/bio_ik/tree/ros2>) 제공됩니다. `bio_ik/BioIKKinematicsPlugin`이 가장 일반적인 선택입니다.

`kinematics.yaml` 파일이 채워진 후에는 launch 파일에서 servo 노드에 전달되는 ROS 매개변수와 함께 포함해야 합니다:
    
    
    moveit_config = (
        MoveItConfigsBuilder("moveit_resources_panda")
        .robot_description(file_path="config/panda.urdf.xacro")
        .to_moveit_configs()
    )
    servo_node = Node(
        package="moveit_servo",
        executable="servo_node",
        parameters=[
            servo_params,
            low_pass_filter_coeff,
            moveit_config.robot_description,
            moveit_config.robot_description_semantic,
            moveit_config.robot_description_kinematics, # 여기서 kinematics 플러그인 매개변수가 전달됨
        ],
    )
    

위의 내용은 MoveIt의 [servo_example.launch.py](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/launch/demo_ros_api.launch.py>)에서 발췌한 것입니다. 위의 예시에서 `kinematics.yaml` 파일은 워크스페이스의 [moveit_resources](<https://github.com/moveit/moveit_resources/tree/ros2//>) 리포지토리에서 가져옵니다. 구체적으로 `moveit_resources/panda_moveit_config/config/kinematics.yaml`입니다. YAML 파일을 로드하여 전달되는 실제 ROS 매개변수 이름은 `robot_description_kinematics.<group_name>.<param_name>` 형태이며, 예를 들어 `robot_description_kinematics.panda_arm.kinematics_solver`와 같습니다.

`moveit_servo`는 `kinematics.yaml` 파일에서 선언되지 않은 매개변수를 Servo 노드에서 설정하는 것을 허용하지 않으므로, 사용자 지정 솔버 매개변수는 플러그인 코드 내에서 선언해야 합니다.

예를 들어, `bio_ik`는 [bio_ik/src/kinematics_plugin.cpp](<https://github.com/PickNikRobotics/bio_ik/blob/ros2/src/kinematics_plugin.cpp#L160>)에서 선언되지 않은 매개변수가 Servo 노드에 없는 경우 매개변수를 선언하는 `getROSParam()` 함수를 정의합니다.

## 스레드 우선순위[](<realtime_servo_tutorial.md#thread-priority> "이 제목으로 링크")

하드웨어를 제어할 때 최상의 성능을 위해 메인 서보 루프의 지터를 가능한 최소로 유지해야 합니다. 일반 Linux 커널은 계산 처리량을 최적화하도록 설계되어 하드웨어 제어에 적합하지 않습니다. 가장 쉽게 사용할 수 있는 커널 옵션은 [Real-time Ubuntu 22.04 LTS Beta](<https://ubuntu.com/blog/real-time-ubuntu-released>) 또는 Debian Bullseye의 [linux-image-rt-amd64](<https://packages.debian.org/bullseye/linux-image-rt-amd64>)입니다.

실시간 커널이 설치된 경우, `ServoNode`의 메인 스레드가 자동으로 우선순위 `40`의 `SCHED_FIFO` 구성을 시도합니다. 자세한 내용은 [config/servo_parameters.yaml](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/config/servo_parameters.yaml>)을 참조하세요.

## 새 로봇에서의 설정[](<realtime_servo_tutorial.md#setup-on-a-new-robot> "이 제목으로 링크")

로봇과 함께 MoveIt Servo를 실행하기 위한 최소 요구 사항은 다음과 같습니다:
    

  1. 유효한 URDF 및 SRDF 로봇 모델.

  2. 관절 위치 또는 속도를 받을 수 있는 컨트롤러.

  3. 빠르고 정확한 관절 위치 피드백을 제공하는 관절 엔코더.




MoveIt의 핵심 부분에서 kinematics가 처리되므로, 로봇에 대한 유효한 구성 패키지를 가지고 해당 패키지에 포함된 데모 launch 파일을 실행하는 것이 좋습니다.

## C++ API 사용[](<realtime_servo_tutorial.md#using-the-c-api> "이 제목으로 링크")

ROS 통신 인프라의 오버헤드를 피해야 하는 성능 요구 사항이 있거나, Servo에서 생성된 출력을 ROS 인터페이스가 없는 다른 컨트롤러에 공급해야 할 때 유용할 수 있습니다.

MoveIt Servo를 C++ 인터페이스로 사용할 때 세 가지 입력 명령 유형은 `JointJogCommand`, `TwistCommand`, `PoseCommand`입니다. C++ 인터페이스를 사용할 때 Servo의 출력은 관절 이름, 위치, 속도 및 가속도를 포함하는 `KinematicState` 구조체입니다. 이는 [datatypes](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/include/moveit_servo/utils/datatypes.hpp>) 헤더 파일에서 정의된 바와 같습니다.

첫 번째 단계는 `Servo` 인스턴스를 만드는 것입니다.
    
    
    // Import the Servo headers.
    #include <moveit_servo/servo.hpp>
    #include <moveit_servo/utils/common.hpp>
    
    // Servo에서 사용할 노드.
    rclcpp::Node::SharedPtr node = std::make_shared<rclcpp::Node>("servo_tutorial");
    
    // Servo 매개변수 가져오기.
    const std::string param_namespace = "moveit_servo";
    const std::shared_ptr<const servo::ParamListener> servo_param_listener =
        std::make_shared<const servo::ParamListener>(node, param_namespace);
    const servo::Params servo_params = servo_param_listener->get_params();
    
    // 플래닝씬 모니터 생성.
    const planning_scene_monitor::PlanningSceneMonitorPtr planning_scene_monitor =
        createPlanningSceneMonitor(node, servo_params);
    
    // Servo 인스턴스 생성.
    Servo servo = Servo(node, servo_param_listener, planning_scene_monitor);
    

JointJogCommand 사용
    
    
    using namespace moveit_servo;
    
    // 명령 생성.
    JointJogCommand command;
    command.joint_names = {"panda_link7"};
    command.velocities = {0.1};
    
    // JointJogCommand를 입력 유형으로 설정.
    servo.setCommandType(CommandType::JOINT_JOG);
    
    // 명령을 따르기 위해 필요한 관절 상태 가져오기.
    // 일반적으로 루프에서 실행됨.
    KinematicState next_joint_state = servo.getNextJointState(command);
    

TwistCommand 사용
    
    
    using namespace moveit_servo;
    
    // 명령 생성.
    TwistCommand command{"panda_link0", {0.1, 0.0, 0.0, 0.0, 0.0, 0.0};
    
    // 명령 유형 설정.
    servo.setCommandType(CommandType::TWIST);
    
    // 명령을 따르기 위해 필요한 관절 상태 가져오기.
    // 일반적으로 루프에서 실행됨.
    KinematicState next_joint_state = servo.getNextJointState(command);
    

PoseCommand 사용
    
    
    using namespace moveit_servo;
    
    // 명령 생성.
    Eigen::Isometry3d ee_pose = Eigen::Isometry3d::Identity(); // 이는 더미 포즈입니다.
    PoseCommand command{"panda_link0", ee_pose};
    
    // 명령 유형 설정.
    servo.setCommandType(CommandType::POSE);
    
    // 명령을 따르기 위해 필요한 관절 상태 가져오기.
    // 일반적으로 루프에서 실행됨.
    KinematicState next_joint_state = servo.getNextJointState(command);
    

`next_joint_state` 결과는その後 제어 파이프라인의 추가 단계에 사용될 수 있습니다.

마지막 명령으로 인한 MoveIt Servo의 상태는 다음과 같이 얻을 수 있습니다:
    
    
    StatusCode status = servo.getStatus();
    

사용자는 이 상태를 더 높은 수준의 의사결정에 활용할 수 있습니다.

C++ 인터페이스의 완전한 예시는 [moveit_servo/demos](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/demos/cpp_interface>)를 참조하세요. 데모는 [moveit_servo/launch](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/launch>)에 있는 launch 파일로 실행할 수 있습니다.
    
    
    ros2 launch moveit_servo demo_joint_jog.launch.py
    ros2 launch moveit_servo demo_twist.launch.py
    ros2 launch moveit_servo demo_pose.launch.py
    

## ROS API 사용[](<realtime_servo_tutorial.md#using-the-ros-api> "이 제목으로 링크")

ROS 인터페이스를 통해 MoveIt Servo를 사용하려면 [여기](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/launch/demo_ros_api.launch.py>)에 보이는 것과 같이 필요한 매개변수와 함께 `Node` 또는 `Component`로 실행해야 합니다.

ROS 인터페이스를 사용할 때 MoveIt Servo의 명령은 Servo 매개변수로 지정된 해당 주제로 게시되는 다음과 같은 유형의 ROS 메시지입니다:

>   1. `joint_command_in_topic` 매개변수로 지정된 주제에서의 `control_msgs::msg::JointJog`.
> 
>   2. `cartesian_command_in_topic` 매개변수로 지정된 주제에서의 `geometry_msgs::msg::TwistStamped`. 현재는 로봇의 계획 프레임 내에서 twist 메시지가 있어야 합니다.(곧 업데이트될 예정입니다.)
> 
>   3. `pose_command_in_topic` 매개변수로 지정된 주제에서의 `geometry_msgs::msg::PoseStamped`.
> 
> 


Twist 및 Pose 명령은 항상 `header.frame_id`를 지정해야 합니다. `ServoNode`(ROS 인터페이스)의 출력은 `_command_out_type_` 매개변수를 사용하여 선택한 `trajectory_msgs::msg::JointTrajectory` 또는 `std_msgs::msg::Float64MultiArray`가 될 수 있으며, 이는 `_command_out_topic_` 매개변수로 지정된 주제로 게시됩니다.

명령 유형은 [ServoCommandType](<https://github.com/moveit/moveit_msgs/blob/ros2/srv/ServoCommandType.srv>)의 정의를 참조하는 `ServoCommandType` 서비스를 사용하여 선택할 수 있습니다.

CLI에서:
    
    
    ros2 service call /<node_name>/switch_command_type moveit_msgs/srv/ServoCommandType "{command_type: 1}"
    

프로그래밍 방식으로:
    
    
    switch_input_client = node->create_client<moveit_msgs::srv::ServoCommandType>("/<node_name>/switch_command_type");
    auto request = std::make_shared<moveit_msgs::srv::ServoCommandType::Request>();
    request->command_type = moveit_msgs::srv::ServoCommandType::Request::TWIST;
    if (switch_input_client->wait_for_service(std::chrono::seconds(1)))
    {
      auto result = switch_input_client->async_send_request(request);
      if (result.get()->success)
      {
        RCLCPP_INFO_STREAM(node->get_logger(), "Switched to input type: Twist");
      }
      else
      {
        RCLCPP_WARN_STREAM(node->get_logger(), "Could not switch input to: Twist");
      }
    }
    

비슷하게, `<node_name>/pause_servo` 유형의 `std_msgs::srv::SetBool`인 일시 중지 서비스를 사용하여 서보를 일시 중지할 수도 있습니다.

ROS 인터페이스를 사용할 때 Servo의 상태는 주제 `/<node_name>/status`에서 사용할 수 있으며, 정의는 [ServoStatus](<https://github.com/moveit/moveit_msgs/blob/ros2/msg/ServoStatus.msg>)를 참조하세요.

ROS 인터페이스 데모 실행:
    
    
    ros2 launch moveit_servo demo_ros_api.launch.py
    

데모가 실행되면 키보드를 통해 로봇을 원격 조작할 수 있습니다.

키보드 데모 실행:
    
    
    ros2 run moveit_servo servo_keyboard_input
    

서보를 사용하여 문을 여는 포즈 명령의 사용 예시는 이 [예제](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/realtime_servo/src/pose_tracking_tutorial.cpp>)에서 확인할 수 있습니다.
    
    
    ros2 launch moveit2_tutorials pose_tracking_tutorial.launch.py
    

## 신호 부드럽게 하기[](<realtime_servo_tutorial.md#signal-smoothing> "이 제목으로 링크")

[servo_parameters.yaml](<https://github.com/moveit/moveit2/blob/main/moveit_ros/moveit_servo/config/servo_parameters.yaml>)를 검토하면 `smoothing_filter_plugin_name` 매개변수를 확인할 수 있습니다. 이 매개변수는 로봇에 전달되는 관절 명령의 부정규성을 부드럽게 하는 데 도움이 됩니다. 예를 들어 명령 간 간격이 일정하지 않은 경우에 유용합니다. 이로 인해 로봇 액추에이터의 마모와 손상을 크게 줄일 수 있으며, 실제로 많은 로봇은 들어오는 명령이 충분히 부드럽지 않으면 움직이지 않습니다. 이러한 것은 플러그인이므로 사용자가 직접 작성할 수도 있습니다.

현재 옵션은 다음과 같습니다:

`online_signal_smoothing::ButterworthFilterPlugin`: 이는 간단한 저역통과 필터로, 이동 평균보다 약간 고급입니다.

장점: 계산 효율적이며, 관절 공간에서 명령을 초과하지 않습니다.

단점: 직선 움직임이 카르테시안 공간에서 약간 벗어날 수 있습니다. 액추에이터 저크 또는 가속도를 명시적으로 제한하지 않습니다.

`online_signal_smoothing::AccelerationLimitedPlugin`: 이는 로봇의 가속도 제한을 준수하는 최적화 기반 알고리즘(가능한 경우)입니다. 자세한 내용은 <https://github.com/moveit/moveit2/pull/2651>을 참조하세요.

장점: 운동학적으로 가능한 한 원하는 방향의 움직임을 유지합니다. "sharp corners"에 유용할 수 있습니다. 로봇 관절 가속도 제한이 위반되지 않도록 보장합니다.

단점: 액추에이터 저크를 명시적으로 제한하지 않습니다. 들어오는 명령이 불가능한 경우 의도한 움직임 방향에서 여전히 벗어날 수 있습니다. 초과 shoots할 수 있습니다.

`online_signal_smoothing::RuckigFilterPlugin`: 이는 잘 알려진 [Ruckig 라이브러리](<https://github.com/pantor/ruckig>)를 사용하여 로봇 관절과 가속도 제한을 항상 준수하는 움직임을 보장합니다. 자세한 내용은 <https://github.com/moveit/moveit2/pull/2956>을 참조하세요.

장점: 가장 부드러운 옵션입니다. 특정 산업용 로봇에 필수입니다.

단점: 때때로 의도한 움직임 방향에서 벗어날 수 있습니다. 예를 들어, sharp corner에서 회오리치는 움직임을 만들 경향이 있습니다. 회오리치는 움직임을 방지하려면 MoveIt Servo 외부에서 들어오는 명령에 추가 로직이 필요합니다. 초과 shoots할 수 있습니다.
