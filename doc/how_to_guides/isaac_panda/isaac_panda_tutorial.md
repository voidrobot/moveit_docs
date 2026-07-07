---
source: https://moveit.picknik.ai/main/doc/how_to_guides/isaac_panda/isaac_panda_tutorial.html
---

# 시뮬레이티드 Isaac 로봇 명령하기[](<isaac_panda_tutorial.md#how-to-command-simulated-isaac-robot> "링크로 이동")

이 튜토리얼은 `Isaac Sim 4.5` (권장) 또는 `Isaac Sim 4.2`가 설치된 머신이 필요합니다. Isaac Sim의 요구 사항 및 설치 방법은 [Omniverse 문서](<https://docs.isaacsim.omniverse.nvidia.com/latest/index.html>)를 참조하세요. ROS 2와 함께 Isaac Sim을 구성하는 방법에 대해서는 [이 가이드](<https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_ros.html#running-native-ros>)를 확인하세요.

이 튜토리얼은 다음과 같은 시스템 구성을 가정합니다:

  1. NVIDIA Isaac Sim이 기본 위치에 설치되어 있습니다. 도커 기반의 Isaac Sim 설치도 지원되지만, 시스템 구성은 사용자의 책임입니다.

  2. Docker가 설치되어 있습니다. GPU를 사용하여 MoveIt을 사용할 계획이라면 [nvidia-docker](<https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#installing-on-ubuntu-and-debian>)를 설치해야 합니다.

  3. 이 레포지토리를 클론하여 Ubuntu 22.04 Humble 기반 도커 이미지를 빌드하고 Isaac와 통신하며 이 튜토리얼을 실행할 수 있습니다.




## ros2_control 소개[](<isaac_panda_tutorial.md#introduction-to-ros2-control> "링크로 이동")

MoveIt이 계산한 궤적을 실행하는 권장 방법 중 하나는 [ros2_control](<https://control.ros.org/master/index.html>) 프레임워크를 사용하여 실제 또는 시뮬레이션된 로봇을 관리하고 통신하는 것입니다. 이는 개발자에게 다양한 로봇 유형과 그 로봇에 내장된 센서 간 전환을 가능하게 하는 공통 API를 제공하기 때문에 매우 권장됩니다. 간단히 몇 가지 런치 인수를 변경함으로써 소프트웨어를 다양한 로봇으로 전환할 수 있습니다. 예를 들어, Panda 로봇의 `ros2_control.xacro`를 검사하면 `use_fake_hardware` 플래그를 사용하여 시뮬레이션과 실제 로봇 간 전환을 확인할 수 있습니다.
    
    
    <hardware>
      <xacro:if value="${use_fake_hardware}">
        <plugin>mock_components/GenericSystem</plugin>
      </xacro:if>
      <xacro:unless value="${use_fake_hardware}">
        <plugin>franka_hardware/FrankaHardwareInterface</plugin>
        <param name="robot_ip">${robot_ip}</param>
      </xacro:unless>
    </hardware>
    

[하드웨어 컴포넌트](<https://control.ros.org/master/doc/getting_started/getting_started.html#hardware-components>)는 다양한 유형이 될 수 있지만, 플러그인 `<plugin>mock_components/GenericSystem</plugin>`은 들어오는 `command_interface` 값을 추적된 joints의 `state_interface`로 그대로 전달하는 매우 간단한 `System`입니다(즉, 시뮬레이션된 관절의 완벽한 제어).

Isaac Sim에서 Panda 로봇을 확장하기 위해 먼저 [topic_based_ros2_control](<https://github.com/PickNikRobotics/topic_based_ros2_control>)을 소개해야 합니다. 이 하드웨어 인터페이스는 구성된 토픽을 구독하고 게시하는 `System`입니다. 이 튜토리얼에서는 토픽 `/isaac_joint_states`에 로봇의 현재 상태가 포함되고, `/isaac_joint_commands` 토픽을 통해 로봇을 구동합니다. 이 튜토리얼에서 사용 중인 [moveit_resources_panda_moveit_config](<https://github.com/moveit/moveit_resources/blob/humble/panda_moveit_config/config/panda.ros2_control.xacro#L7>)는 하드웨어 연결을 지원하지 않으므로, `ros2_control_hardware_type` 플래그가 `isaac`로 설정될 때 `TopicBasedSystem` 플러그인을 로드하도록 `ros2_control.xacro`를 업데이트했습니다.
    
    
    <xacro:if value="${ros2_control_hardware_type == 'mock_components'}">
        <plugin>mock_components/GenericSystem</plugin>
    </xacro:if>
    <xacro:if value="${ros2_control_hardware_type == 'isaac'}">
        <plugin>topic_based_ros2_control/TopicBasedSystem</plugin>
        <param name="joint_commands_topic">/isaac_joint_commands</param>
        <param name="joint_states_topic">/isaac_joint_states</param>
    </xacro:if>
    

이 튜토리얼에서는 Panda 로봇을 로드하고 로봇 제어에 사용되는 ROS 토픽을 게시하고 구독하는 [OmniGraph](<https://docs.omniverse.nvidia.com/extensions/latest/ext_omnigraph/tutorials/gentle_intro.html>)를 구축하는 Python 스크립트를 포함했습니다. OmniGraph에는 Panda 손목에 장착된 카메라에서 RGB 및 깊이 이미지를 게시하는 노드도 포함됩니다. RGB 이미지는 토픽 `/rgb`에, 카메라 정보는 `/camera_info`에, 깊이 이미지는 `/depth`에 게시됩니다. 카메라 프레임의 프레임 ID는 `/sim_camera`입니다. Isaac Sim 로봇을 ROS 2와 통신하도록 구성하는 방법에 대해서는 Omniverse의 [Joint Control 튜토리얼](<https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_manipulation.html>)을 참조하세요.

## 컴퓨터 설정[](<isaac_panda_tutorial.md#computer-setup> "링크로 이동")

  1. [Isaac Sim](<https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_workstation.html>)을 설치합니다.

  2. MoveIt 2 튜토리얼 레포지토리의 셰이프 클론을 수행합니다.



    
    
    git clone https://github.com/moveit/moveit2_tutorials.git -b main
    

  3. 튜토리얼을 클론한 폴더로 이동한 후 다음 디렉터리로 전환합니다.



    
    
    cd moveit2_tutorials/doc/how_to_guides/isaac_panda
    

  4. 도커 이미지를 빌드합니다. 이 도커 이미지는 `pytorch`도 포함합니다.



    
    
    docker compose build base
    

## 모킹 컴포넌트와 함께 MoveIt 인터랙티브 마커 데모 실행하기[](<isaac_panda_tutorial.md#running-the-moveit-interactive-marker-demo-with-mock-components> "링크로 이동")

이 섹션에서는 Isaac Sim 대신 `mock_components/GenericSystem` 하드웨어 인터페이스를 테스트합니다.

  1. `mock_components/GenericSystem` 하드웨어 인터페이스를 테스트하려면 다음을 실행합니다:



    
    
    docker compose up demo_mock_components
    

이 명령은 `mock_components`를 사용하여 로봇을 시뮬레이션하고 궤적을 실행하는 Panda 로봇과 함께 RViz를 엽니다.

RViz와 함께 MoveIt을 처음 사용하는 경우 [RViz에서의 빠른 시작](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>) 튜토리얼을 참조하세요.

테스트를 마친 후에는 터미널에서 `Ctrl+C`를 눌러 컨테이너를 중지하세요.

## Isaac Sim과 함께 MoveIt 인터랙티브 마커 데모 실행하기[](<isaac_panda_tutorial.md#running-the-moveit-interactive-marker-demo-with-isaac-sim> "링크로 이동")

  1. 호스트 컴퓨터에서 튜토리얼 런치 디렉터리로 이동합니다.



    
    
    cd moveit2_tutorials/doc/how_to_guides/isaac_panda/launch
    

  2. 다음 명령을 실행하여 이 튜토리얼과 함께 작동하도록 사전 구성된 Panda 로봇을 로드합니다.




참고

이 단계는 Isaac Sim 4.5의 경우 `$HOME/isaacsim` 디렉터리에, Isaac Sim 4.2 이전 버전의 경우 `$HOME/.local/share/ov/pkg/` 디렉터리에 호환 가능한 버전의 Isaac Sim이 호스트에 설치되어 있다고 가정합니다. 이 단계는 에셋 다운로드 및 Isaac Sim 설정에 몇 분 정도 소요되므로 인내심을 갖고 시뮬레이터 시작 중 나타나는 `Force Quit` dialog를 클릭하지 마세요.
    
    
    ./python.sh isaac_moveit.py
    

  3. `moveit2_tutorials/doc/how_to_guides/isaac_panda` 디렉터리에서 `topic_based_ros2_control/TopicBasedSystem` 하드웨어 인터페이스를 사용하여 Isaac Sim과 연결되는 컨테이너를 시작합니다.



    
    
    docker compose up demo_isaac
    

이 명령은 `TopicBasedSystem` 인터페이스를 사용하여 시뮬레이션된 로봇과 통신하고 궤적을 실행하는 Panda 로봇과 함께 RViz를 엽니다.
