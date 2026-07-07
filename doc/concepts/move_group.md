---
source: https://moveit.picknik.ai/main/doc/concepts/move_group.html
---

# `move_group` 노드[](<move_group.md#the-move-group-node> "이 제목으로 링크")

아래 그림은 MoveIt에서 제공하는 핵심 노드인 [move_group](<../../api/html/classmove__group_1_1MoveGroupExe.html>)의 고급 시스템 아키텍처를 보여줍니다. 이 노드는 통합자 역할을 수행하여 개별 구성 요소를 모두 결합하여 사용자가 사용할 수 있는 ROS 액션과 서비스를 제공합니다.

![../../_images/move_group.png](../../_images/move_group.png)

## 사용자 인터페이스[](<move_group.md#user-interface> "이 제목으로 링크")

사용자는 다음 두 가지 방식으로 `move_group`에서 제공하는 액션과 서비스에 접근할 수 있습니다:

  * **C++에서** \- [move_group_interface](<../../api/html/classmoveit_1_1planning__interface_1_1MoveGroupInterface.html>) 패키지를 사용하여 move_group에 대한 쉽게 설정할 수 있는 C++ 인터페이스 제공

  * **GUI를 통해** \- [Rviz용 Motion Planning 플러그인](<../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>) 사용 (ROS 시각화 도구)




## 구성[](<move_group.md#configuration> "이 제목으로 링크")

`move_group`는 ROS 노드입니다. ROS 파라미터 서버를 사용하여 세 가지 유형의 정보를 가져옵니다:

  1. URDF

     * `move_group`은 `robot_description` 매개변수를 찾아 로봇의 URDF를 얻습니다.

  2. SRDF

     * `move_group`은 `robot_description_semantic` 매개변수를 찾아 로봇의 SRDF를 얻습니다. SRDF는 일반적으로 사용자가 MoveIt Setup Assistant를 사용하여 한 번 생성합니다.

  3. MoveIt 구성

     * `move_group`은 관성 한계, kinematics, motion planning, 인식 및 기타 정보와 관련된 MoveIt 전용 구성을 찾습니다. 이러한 구성 요소의 구성 파일은 해당 로봇의 MoveIt 구성 패키지의 `config` 디렉터리에 저장되며, MoveIt Setup Assistant에 의해 자동으로 생성됩니다.




## 로봇 인터페이스[](<move_group.md#robot-interface> "이 제목으로 링크")

`move_group`는 ROS 토픽과 액션을 통해 로봇과 통신합니다. 현재 상태 정보(관절 위치 등)를 얻고, 로봇 센서에서 포인트 클라우드 및 기타 센서 데이터를 받아오며, 로봇의 컨트롤러와 통신하기 위해 사용됩니다.

## 관절 상태 정보[](<move_group.md#joint-state-information> "이 제목으로 링크")

`move_group`은 `/joint_states` 토픽을 수신하여 현재 상태 정보 - 즉, 로봇의 각 관절 위치를 결정합니다. `move_group`은 이 토픽의 여러 퍼블리셔를 수신할 수 있으며, 심지어 로봇 상태에 대한 부분 정보만 게시하는 경우(예: 로봇의 팔과 이동 기반을 위한 별도 퍼블리셔 사용)에도 가능합니다. `move_group`은 자체 관절 상태 퍼블리셔를 설정하지 않음을 참고하세요 - 이것은 각 로봇에서 구현되어야 합니다.

## 변환 정보[](<move_group.md#transform-information> "이 제목으로 링크")

`move_group`은 ROS TF 라이브러리를 사용하여 변환 정보를 모니터링합니다. 이를 통해 노드는 로봇의 포즈에 대한 전역 정보를 얻을 수 있습니다(그 외 다른 것들도 포함). 예를 들어, ROS 내비게이션 스택은 로봇의 맵 프레임과 베이스 프레임 사이의 변환을 TF에 게시합니다. `move_group`은 TF를 사용하여 이 변환을 내부 용도로 계산할 수 있습니다. `move_group`은 TF만 수신함을 참고하세요 - 로봇에서 TF 정보를 게시하려면 로봇에서 `robot_state_publisher` 노드를 실행해야 합니다.

## 컨트롤러 인터페이스[](<move_group.md#controller-interface> "이 제목으로 링크")

`move_group`은 FollowJointTrajectoryAction 인터페이스를 통해 로봇의 컨트롤러와 통신합니다. 이는 ROS 액션 인터페이스입니다. 로봇의 서버가 이 액션을 처리해야 하며 - 이 서버는 `move_group` 자체에서 제공되지 않습니다. `move_group`은 로봇의 컨트롤러 액션 서버와 통신하기 위해 클라이언트만 인스턴스화합니다.

## 계획 장면[](<move_group.md#planning-scene> "이 제목으로 링크")

`move_group`은 Planning Scene Monitor를 사용하여 **계획 장면**을 유지합니다. 계획 장면은 세계와 로봇의 현재 상태를 표현하며, 로봇에 부착되어(들고 있는) 객체 중 로봇에 강성으로 부착된 것으로 간주되는 객체를 포함할 수 있습니다. **계획 장면** 유지 및 업데이트 아키텍처에 대한 자세한 내용은 아래 Planning Scene 섹션에 설명되어 있습니다.

## 확장 가능한 기능[](<move_group.md#extensible-capabilities> "이 제목으로 링크")

`move_group`은 쉽게 확장할 수 있도록 구성되어 있습니다. 개별 기능인 pick and place, kinematics, motion planning은 실제로 공통 기본 클래스를 가진 별도의 플러그인으로 구현됩니다. 이러한 플러그인은 ROS yaml 파라미터 세트와 ROS pluginlib 라이브러리 사용을 통해 ROS를 통해 구성할 수 있습니다. 대부분의 사용자는 move_group 플러그인을 구성할 필요가 없으며, 이는 MoveIt Setup Assistant가 생성한 런치 파일에서 자동으로 구성되어 제공되기 때문입니다.
