---
source: https://moveit.picknik.ai/main/doc/examples/controller_configuration/controller_configuration_tutorial.html
---

# 저수준 컨트롤러[](<controller_configuration_tutorial.md#low-level-controllers> "이 heading에 링크")

MoveIt은 일반적으로 [JointTrajectoryController](<https://github.com/ros-controls/ros2_controllers/tree/master/joint_trajectory_controller>)에 조작기 동작 명령을 게시합니다. 이 튜토리얼은 MoveGroup이 MoveItCpp 또는 MoveIt Servo 대신 로봇을 제어하는 데 사용된다고 가정합니다. 최소 설정은 다음과 같습니다:

  1. YAML 구성 파일. 베스트 프랙티스로, 이를 `moveit_controllers.yaml`로 명명하는 것을 권장합니다. 이 파일은 MoveIt에 사용 가능한 컨트롤러, 각 컨트롤러와 관련된 관절, 그리고 MoveIt 컨트롤러 인터페이스 유형(`FollowJointTrajectory` 또는 `GripperCommand`)을 알려줍니다. [컨트롤러 구성 파일 예시](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/config/moveit_controllers.yaml>).

  2. 런치 파일. 이 런치 파일은 `moveit_controllers` YAML 파일을 로드하고 `moveit_simple_controller_manager/MoveItSimpleControllerManager`를 지정해야 합니다. 이 YAML 파일들이 로드된 후, 이들은 Move Group 노드의 매개변수로 전달됩니다. [Move Group 런치 파일 예시](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/launch/demo.launch.py>).

  3. 해당하는 `ros2_control` JointTrajectoryControllers를 실행합니다. 이는 MoveIt 2 생태계와 별개입니다. [ros2_control 실행 예시](<https://github.com/ros-controls/ros2_control_demos>). 각 JointTrajectoryController는 액션 인터페이스를 제공합니다. 위에 제시된 YAML 파일을 기준으로 MoveIt은 이 액션 인터페이스에 자동으로 연결됩니다.

  4. 참고: 로봇에 `ros2_control`을 사용할 필요는 없습니다. 독점 액션 인터페이스를 작성할 수도 있습니다. 실제로는 사용자의 99%가 `ros2_control`을 선택합니다.




## MoveIt 컨트롤러 관리자[](<controller_configuration_tutorial.md#moveit-controller-managers> "이 heading에 링크")

컨트롤러 관리자의 기본 클래스는 MoveItControllerManager(MICM)라고 불립니다. MICM의 자식 클래스 중 하나인 Ros2ControlManager(R2CM)는 ros2_control과 인터페이스하는 가장 좋은 방법입니다. R2CM은 MoveIt에서 오는 궤적 명령의 관절 이름을 파싱하고 적절한 컨트롤러를 활성화할 수 있습니다. 예를 들어, 단일 관절 그룹에서 두 개의 조작기를 동시에 제어하는 것에서 단일 조작기만 제어하는 것으로 자동으로 전환할 수 있습니다. R2CM을 사용하려면 런치 파일에서 `moveit_manage_controllers = true`를 설정하기만 하면 됩니다. [R2CM 런치 파일 예시](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/launch/demo.launch.py>).

## MoveIt 컨트롤러 인터페이스[](<controller_configuration_tutorial.md#moveit-controller-interfaces> "이 heading에 링크")

위에서 설명한 내용은 조작 궤적 컨트롤러 액션 인터페이스의 실행에 관한 것입니다. 또한, MoveIt은 액션 인터페이스를 통한 평행 턱 그리퍼 제어도 지원합니다. 이 섹션에서는 이 두 옵션의 매개변수를 설명합니다.

  1. FollowJointTrajectory 컨트롤러 인터페이스




매개변수는 다음과 같습니다:
    

  * _name_ : 컨트롤러의 이름입니다. (중요한 참고 사항은 아래 디버깅 정보를 참조하십시오).

  * _action_ns_ : 컨트롤러의 액션 네임스페이스입니다. (중요한 참고 사항은 아래 디버깅 정보를 참조하십시오).

  * _type_ : 사용되는 액션의 유형입니다(여기서는 FollowJointTrajectory).

  * _default_ : 기본 컨트롤러는 MoveIt이 특정 관절 세트와 통신하기 위해 선택하는 주 컨트롤러입니다.

  * _joints_ : 이 인터페이스가 주소 지정하는 모든 관절의 이름입니다.




  1. GripperCommand 컨트롤러 인터페이스




매개변수는 다음과 같습니다:
    

  * _name_ : 컨트롤러의 이름입니다. (중요한 참고 사항은 아래 디버깅 정보를 참조하십시오).

  * _action_ns_ : 컨트롤러의 액션 네임스페이스입니다. (중요한 참고 사항은 아래 디버깅 정보를 참조하십시오).

  * _type_ : 사용되는 액션의 유형입니다(여기서는 GripperCommand).

  * _default_ : 기본 컨트롤러는 MoveIt이 특정 관절 세트와 통신하기 위해 선택하는 주 컨트롤러입니다.

  * _joints_ : 이 인터페이스가 주소 지정하는 모든 관절의 이름입니다.

  * _command_joint_ : 그리퍼의 실제 상태를 제어하는 단일 관절입니다. 이는 컨트롤러에 전송되는 유일한 값입니다. 위의 관절 중 하나여야 합니다. 지정하지 않은 경우, _joints_의 첫 번째 항목이 대신 사용됩니다.

  * _parallel_ : 이 값이 설정되면, _joints_의 크기는 2여야 하며, 명령은 두 관절의 합이 됩니다.




## 선택적 허용 궤적 실행 지속 시간 매개변수[](<controller_configuration_tutorial.md#optional-allowed-trajectory-execution-duration-parameters> "이 heading에 링크")

(ROS2용으로 업데이트 예정)

각 컨트롤러에 대해 `_allowed_execution_duration_scaling_` 및 `_allowed_goal_duration_margin_` 매개변수를 선택적으로 설정할 수 있습니다. 이들은 글로벌 값인 `_trajectory_execution/allowed_execution_duration_scaling_` 및 `_trajectory_execution/allowed_goal_duration_margin_`에 대한 컨트롤러별 오버라이드입니다. 글로벌 값과 달리, 컨트롤러별 값은 런타임 중에 동적으로 재구성할 수 없습니다. 이들 매개변수는 예상 실행 지속 시간에 스케일을 적용하고 마진을 더해서 허용되는 궤적 실행 지속 시간을 계산하는 데 사용됩니다. 이 지속 시간이 초과되면 궤적이 취소됩니다. 컨트롤러별 매개변수는 다음과 같이 설정할 수 있습니다:
    
    
    controller_list:
     - name: arm_controller
       action_ns: follow_joint_trajectory
       type: FollowJointTrajectory
       allowed_execution_duration_scaling: 1.2
       allowed_goal_duration_margin: 0.5
    

## ros_control 인터페이스를 위한 선택적 매개변수[](<controller_configuration_tutorial.md#optional-parameters-for-ros-control-interface> "이 heading에 링크")

MoveIt ROS Control 인터페이스를 사용할 때, 동작을 최적화하기 위해 여러 매개변수를 구성할 수 있습니다:

**controller_service_call_timeout** (double, 기본값: 3.0초)
    

이 매개변수는 MoveIt이 list_controllers 및 switch_controller와 같은 컨트롤러 관리자 서비스의 응답을 기다리는 시간을 제어합니다. 리소스가 제한된 시스템이나 혼잡한 네트워크에서는 컨트롤러 탐색 및 전환 작업이 기본 타임아웃보다 오래 걸릴 수 있습니다. 구성에서 이 매개변수를 늘리면 이러한 타임아웃 문제를 방지할 수 있습니다.

**ros_control_namespace** (string, 기본값: “/”)
    

ros_control 노드의 네임스페이스입니다.
    
    
    # moveit_controllers.yaml 구성에서
    ros_control_namespace: /my_robot
    controller_service_call_timeout: 5.0  # 타임아웃을 5초로 증가
    

## 디버깅 정보[](<controller_configuration_tutorial.md#debugging-information> "이 heading에 링크")

(ROS2용으로 업데이트 예정)

로봇의 `FollowJointTrajectory` 또는 `GripperCommand` 인터페이스는 `/name/action_ns` 네임스페이스에서 통신해야 합니다. 위의 예시에서는 로봇에서 다음 토픽들을 볼 수 있어야 합니다 (_ros2 topic list_ 사용):

>   * /panda_arm_controller/follow_joint_trajectory/goal
> 
>   * /panda_arm_controller/follow_joint_trajectory/feedback
> 
>   * /panda_arm_controller/follow_joint_trajectory/result
> 
>   * /hand_controller/gripper_action/goal
> 
>   * /hand_controller/gripper_action/feedback
> 
>   * /hand_controller/gripper_action/result
> 
> 


또한, `ros2 topic info topic_name`을 사용하면 이 토픽들이 로봇의 컨트롤러와 또한 **move_group** 노드에 의해 게시/구독되는 것을 확인할 수 있습니다.

## /joint_states 토픽 리매핑[](<controller_configuration_tutorial.md#remapping-joint-states-topic> "이 heading에 링크")

(ROS2용으로 업데이트 예정)

[move group 노드](<../move_group_interface/move_group_interface_tutorial.md>)를 실행할 때, 그렇지 않으면 MoveIt이 관절 피드백을 받지 못하기 때문에 `/joint_states` 토픽을 `/robot/joint_states`로 리매핑해야 할 수 있습니다. 이 리매핑을 수행하려면 노드용 간단한 런치 파일을 다음과 같이 만들 수 있습니다:
    
    
    <node pkg="moveit_ros_move_group" type="move_group" name="any_name" output="screen">
      <remap from="joint_states" to="robot/joint_states"/>
    </node>
    

또는 올바른 토픽 이름을 가진 구독자를 만들고, 이 구독자의 콜백을 사용하여 move group 노드의 시작 로봇 상태가 올바른 관절 각도에 해당하도록 보장할 수 있습니다.

## 궤적 실행 관리자 옵션[](<controller_configuration_tutorial.md#trajectory-execution-manager-options> "이 heading에 링크")

MoveIt에서 실행 파이프라인의 동작과 안전 검사를 조정할 수 있는 여러 옵션이 있습니다. `moveit_config` 패키지에서 `trajectory_execution.launch.xml` 파일을 편집하여 다음 매개변수를 변경할 수 있습니다:

>   * `execution_duration_monitoring`: false일 경우, 저레벨 컨트롤러 측에서 궤적이 예상보다 오래 걸려도 오류를 발생시키지 않습니다.
> 
>   * `allowed_goal_duration_margin`: 스케일링 적용 후 예상 실행 시간보다 더 오래 걸릴 수 있도록 허용하여 궤적 취소를 트리거하기 전에 시간을 더 줍니다.
> 
>   * `allowed_start_tolerance`: 궤적의 첫 번째 점이 현재 로봇 상태와 일치하는지 검증하기 위한 허용 관절값 오차입니다. 0으로 설정하면 실행 후 로봇이 정지할 때까지 기다리는 단계를 건너뜁니다.
> 
> 


## 예시 컨트롤러 관리자[](<controller_configuration_tutorial.md#example-controller-manager> "이 heading에 링크")

MoveIt 컨트롤러 관리자는 다소 오해를 일으킬 수 있는 이름으로, 맞춤형 저수준 컨트롤러에 대한 인터페이스 역할을 합니다. 더 나은 표현으로는 _컨트롤러 인터페이스_라고 생각할 수 있습니다. 대부분의 사용 사례에서는 로봇 컨트롤러가 이미 FollowJointTrajectory에 대한 ROS 액션을 제공하는 경우, 포함된 [MoveItSimpleControllerManager](<https://github.com/moveit/moveit2/blob/main/moveit_plugins/moveit_simple_controller_manager>)로 충분합니다. _ros_control_ 을 사용하는 경우, 포함된 [MoveItRosControlInterface](<https://github.com/moveit/moveit2/blob/main/moveit_plugins/moveit_ros_control_interface>)도 이상적입니다.

ただし、 일부 애플리케이션에서는 더 맞춤형 컨트롤러 관리자가 필요할 수 있습니다. 사용자 정의 컨트롤러 관리자를 시작하기 위한 예시 템플릿은 다음에서 제공됩니다 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/controller_configuration/src/moveit_controller_manager_example.cpp>).

## 시뮬레이션[](<controller_configuration_tutorial.md#simulation> "이 heading에 링크")

물리적 로봇이 없는 경우, `ros2_control`은 로봇 시뮬레이션을 매우 쉽게 만듭니다. Ignition 또는 Gazebo가 필요하지 않으며, RViz만으로도 충분합니다. [ros2_control_demos 레포지토리](<https://github.com/ros-controls/ros2_control_demos>)의 모든 예시는 시뮬레이션 환경에서 실행됩니다.

## 컨트롤러 전환 및 네임스페이스[](<controller_configuration_tutorial.md#controller-switching-and-namespaces> "이 heading에 링크")

모든 컨트롤러 이름은 그들의 ros_control 노드의 네임스페이스를 접두사로 갖습니다.このため、컨트롤러 이름에는 슬래시를 포함시킬 수 없으며, `/`로 이름을 지을 수도 없습니다. 특정 노드에 대해 MoveIt은 어떤 컨트롤러를 시작하거나 중지할지 결정할 수 있습니다. 등록된 할당자 플러그인을 가진 컨트롤러 이름만 MoveIt에서 처리되므로, 시작하려는 컨트롤러가 어떤 자원이 필요하면 MoveIt은 해당 자원을 점유하고 있는 컨트롤러를 중지시키는 작업을 담당합니다.

ROS Control 인터페이스 관리자를 통해 컨트롤러 전환을 작업할 때, `controller_service_call_timeout` 매개변수(기본값: 3.0초)를 사용하여 컨트롤러 관리자 서비스 콜의 타임아웃을 구성할 수 있습니다. 컨트롤러 전환이 기본 타임아웃보다 오래 걸릴 수 있는 복잡한 설정에서 특히 유용합니다.

## 여러 노드를 위한 컨트롤러[](<controller_configuration_tutorial.md#controllers-for-multiple-nodes> "이 heading에 링크")

Ros2ControlManager의 변형인 Ros2ControlMultiManager가 있습니다. Ros2ControlMultiManager는 하나 이상의 ros_control 노드에서 사용할 수 있습니다. 각 노드에 대해 하나의 Ros2ControlManager를 생성하고, 이들의 네임스페이스로 instantiation한 후 적절한 위임을 처리합니다. 사용하려면 런치 파일에 다음을 추가해야 합니다.
    
    
    <param name="moveit_controller_manager" value="moveit_ros_control_interface::Ros2ControlMultiManager" />
    

Ros2ControlMultiManager에서도 `controller_service_call_timeout` 매개변수를 설정할 수 있으며, 이는 모든 발견된 컨트롤러 관리자에 의해 사용됩니다.
