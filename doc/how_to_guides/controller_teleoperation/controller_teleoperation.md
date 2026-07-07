---
source: https://moveit.picknik.ai/main/doc/how_to_guides/controller_teleoperation/controller_teleoperation.html
---

# 게임패드를 사용한 로봇 팔 텔레퍼레이션 방법[](<controller_teleoperation.md#how-to-teleoperate-a-robotic-arm-with-a-gamepad> "이 제목으로 링크")

이 가이드에서는 게임패드를 사용하여 팬더 아치를 움직이는 방법을 소개합니다.

## 사전 요구 사항[](<controller_teleoperation.md#prerequisites> "이 제목으로 링크")

작업 공간에 필요한 패키지가 설치되어 있고, ROS2 joy에서 지원하는 게임패드가 있는지 확인하세요. `joy` 노드를 실행하고 `ros2 topic echo /joy`를 실행하여 게임패드가 `joy`에 의해 감지되는지 테스트할 수 있습니다.

## 요구 사항[](<controller_teleoperation.md#requirements> "이 제목으로 링크")

  * Ubuntu 22.04

  * ROS 2 Humble

  * MoveIt 2

  * MoveIt 2 Tutorials

  * [ROS2 joy](<https://index.ros.org/p/joy/>)




## 단계[](<controller_teleoperation.md#steps> "이 제목으로 링크")

  1. MoveIt 2 워크스페이스 빌드하기




> 먼저, moveit2 워크스페이스의 루트 디렉터리로 이동합니다. ([Getting Started](<../../tutorials/getting_started/getting_started.md>) 튜토리얼을 따랐다면, 이는 `~/ws_moveit/`일 것입니다).
> 
> 그런 다음, `colcon build`를 실행합니다.

  2. 게임패드를 연결합니다.

  3. 설치 스크립트를 소싱하고 `moveit_servo` 예제 파일을 실행합니다.




> `source install/setup.bash`를 실행한 다음, `ros2 launch moveit_servo servo_example.launch.py`를 실행합니다.

  4. 아래 이미지를 참고로 하여 팔을 움직입니다.




> [![../../../_images/xboxcontroller.png](../../../_images/xboxcontroller.png) ](<../../../_images/xboxcontroller.png>)

drawio 문서는 [여기](<https://drive.google.com/file/d/1Hr3ZLvkYo0y0fA3Qb1Nk_y7wag4UO8Al/view?usp=sharing>)에서 확인할 수 있습니다.

## 설명[](<controller_teleoperation.md#explanation> "이 제목으로 링크")

이 섹션에서는 게임패드 입력을 동작 명령으로 변환하는 런치 파일과 노드를 설명합니다.

### 런치 파일[](<controller_teleoperation.md#launch-file> "이 제목으로 링크")

이 예제를 실행하는 파일은 `ws_moveit2/src/moveit2/moveit_ros/moveit_servo/launch/servo_example.launch.py`입니다.

이 런치 파일은 팬더 아치 플래닝에 필요한 모든 요소를 실행하고, 또한 `joy` 노드와 `JoyToServoPub` 노드(아래에서 설명됨)를 실행합니다.

주요 관심사는 joy와 `JoyToServoPub` 노드를 실행하는 코드 섹션입니다. 두 노드 모두 `ComposableNode`로 생성됩니다. `ComposableNode`에 대한 자세한 내용은 [여기](<https://roscon.ros.org/2019/talks/roscon2019_composablenodes.pdf>)와 [여기](<https://medium.com/@waleedmansoor/understanding-ros-nodelets-c43a11c8169e>)에서 확인할 수 있습니다.
    
    
    ComposableNode(
        package="moveit_servo",
        plugin="moveit_servo::JoyToServoPub",
        name="controller_to_servo_node",
    ),
    ComposableNode(
        package="joy",
        plugin="joy::Joy",
        name="joy_node",
    )
    

### JoyToServoPub[](<controller_teleoperation.md#joytoservopub> "이 제목으로 링크")

게임패드 입력을 동작 명령으로 변환하는 노드는 `ws_moveit2/src/moveit2/moveit_ros/moveit_servo/src/teleop_demo/joystick_servo_example.cpp`입니다.

이 노드는 게임패드의 상태를 나타내는 메시지를 발행하는 joy 노드를 구독합니다. 이 노드는 `TwistStamped` 메시지, `JointJog` 메시지, 그리고 `PlanningScene` 메시지를 발행합니다.

`PlanningScene` 메시지는 JoyToServoPub이 처음 생성될 때만 한 번 발행됩니다. 이 메시지는 계획 씬에 몇 개의 장애물을 추가하기만 합니다.

`JointJog` 메시지와 `TwistStamped` 메시지의 차이점은, `TwistStamped` 메시지로 정의된 엔드 이펙터 동작을 달성하기 위해 관절을 움직이는 역운동학 솔버가 사용되는 반면, `JointJog` 메시지는 개별 관절을 직접 움직인다는 점입니다.

`joyCB` 함수는 `joy` 토픽에 메시지가 발행될 때 호출되며, 게임패드의 버튼 입력을 팔의 명령으로 변환합니다. 입력으로 인해 sowohl `JointJog` 메시지와 `TwistStamped` 메시지가 발행되어야 하는 경우, 오직 `JointJog` 메시지만 발행됩니다.
