---
source: https://moveit.picknik.ai/main/doc/examples/setup_assistant/setup_assistant_tutorial.html
---

# MoveIt Setup Assistant[](<setup_assistant_tutorial.md#moveit-setup-assistant> "Link to this heading")

[![../../../_images/setup_assistant_launch.png](../../../_images/setup_assistant_launch.png) ](<../../../_images/setup_assistant_launch.png>)

## 개요[](<setup_assistant_tutorial.md#overview> "Link to this heading")

MoveIt 설정 어시스턴트는 MoveIt와 함께 사용할 로봇을 구성하기 위한 그래픽 사용자 인터페이스입니다. 주요 기능은 로봇의 추가 정보를 지정하는 시맨틱 로봇 설명 형식(SRDF) 파일을 생성하는 것입니다. 예를 들어, 계획 그룹, 끝 에펙터, 다양한 운동학적 파라미터가 필요합니다. 또한, MoveIt 파이프라인에서 사용하기 위한 기타 필요한 구성 파일도 생성합니다. MoveIt 설정 어시스턴트를 사용하려면 로봇의 URDF 파일이 필요합니다.

URDF 파일이 있으면 MoveIt 설정 어시스턴트를 열고 URDF를 가져올 수 있습니다. 이 튜토리얼에서는 로봇의 운동학적 구조 정의, 계획 그룹 및 끝 에펙터 지정, 충돌 검사와 관련된 설정 등 다양한 측면을 구성하는 일련의 단계를 안내합니다. URDF와 SRDF에 대해 자세히 알아보려면 [URDF 및 SRDF 개요](<../urdf_srdf/urdf_srdf_tutorial.md>) 페이지를 참조하십시오.

## 시작하기[](<setup_assistant_tutorial.md#getting-started> "Link to this heading")

MoveIt 및 ROS 2

  * 아직 하지 않았다면 먼저 [MoveIt 설치 지침](<../../tutorials/getting_started/getting_started.md>)을 따라 주세요.

  * [moveit_resources_panda_description](<https://github.com/moveit/moveit_resources/tree/humble/panda_description>) 패키지를 사용합니다. MoveIt 설치 지침을 완료했다면 이 패키지가 이미 작업 공간에 포함되어 있을 것입니다.




## 1단계: 시작[](<setup_assistant_tutorial.md#step-1-start> "Link to this heading")

  * MoveIt 설정 어시스턴트를 시작하려면:
        
        ros2 launch moveit_setup_assistant setup_assistant.launch.py
        

  * 그러면 **새 MoveIt 구성 패키지 생성** 또는 **기존 MoveIt 구성 패키지 편집** 중 선택할 수 있는 시작 화면이 표시됩니다.

  * **새 MoveIt 구성 패키지 생성** 버튼을 클릭하여 다음 화면을 표시합니다.


[![../../../_images/setup_assistant_create_package.png](../../../_images/setup_assistant_create_package.png) ](<../../../_images/setup_assistant_create_package.png>)

  * **찾아보기** 버튼을 클릭하여 다음 경로에서 `moveit_resources_panda_description` 패키지의 `panda.urdf` 파일로 이동합니다:
        
        ~/ws_moveit2/src/moveit_resources/panda_description/urdf/panda.urdf
        

파일을 선택하고 **파일 로드**를 클릭합니다. 설정 어시스턴트가 파일을 로드합니다(몇 초가 걸릴 수 있음)하고 다음 화면을 표시합니다.


[![../../../_images/setup_assistant_load_panda_urdf.png](../../../_images/setup_assistant_load_panda_urdf.png) ](<../../../_images/setup_assistant_load_panda_urdf.png>)

## 2단계: 자체 충돌 매트릭스 생성[](<setup_assistant_tutorial.md#step-2-generate-self-collision-matrix> "Link to this heading")

기본 자체 충돌 매트릭스 생성기는 로봇의 링크 쌍 중에서 충돌 검사를 안전하게 비활성화할 수 있는 쌍을 식별하여 동작 계획 시간을 줄이는 데 도움이 됩니다. 이를 통해 항상 충돌하는 링크 쌍, 절대 충돌하지 않는 링크 쌍, 로봇의 기본 자세에서 충돌하는 링크 쌍, 또는 운동학 체인에서 인접한 링크 쌍을 결정할 수 있습니다.

샘플링 밀도를 설정할 수 있으며, 이는 자체 충돌을 위해 확인되는 무작위 로봇 위치의 수를 결정합니다. 생성기는 기본적으로 10,000개의 무작위 위치를 확인하지만, 더 정확한 결과를 얻기 위해 샘플링 밀도의 최대값을 사용하는 것이 권장됩니다. 충돌 매트릭스 생성을 위해 충돌 검사가 병렬로 수행되어 전체 처리 시간이 단축됩니다.

충돌 매트릭스를 생성하려면 MoveIt 설정 어시스턴트의 왼쪽 패널에서 **자기 충돌** 창을 선택하고 자기 충돌 샘플링 밀도를 조정한 다음, **충돌 매트릭스 생성** 버튼을 클릭하여 계산을 시작합니다. 설정 어시스턴트는 몇 초 동안 충돌 매트릭스를 계산하며, 이 과정에서는 충돌 검사에서 안전하게 비활성화할 수 있는 링크 쌍을 확인합니다.

[![../../../_images/setup_assistant_panda_collision_matrix.png](../../../_images/setup_assistant_panda_collision_matrix.png) ](<../../../_images/setup_assistant_panda_collision_matrix.png>)

계산이 완료되면 결과가 메인 테이블에 표시됩니다. 테이블은 충돌 검사에서 안전하게 비활성화하거나 비활성화해서는 안 되는 링크 쌍을 보여줍니다. 충돌 검사에서 안전하게 비활성화할 수 있는 링크는 체크표시로 표시됩니다. 필요에 따라 체크표시를 수동으로 조정하여 특정 링크 쌍의 자체 충돌 검사를 활성화하거나 비활성화할 수 있습니다.

[![../../../_images/setup_assistant_panda_collision_matrix_done.png](../../../_images/setup_assistant_panda_collision_matrix_done.png) ](<../../../_images/setup_assistant_panda_collision_matrix_done.png>)

## 3단계: 가상 조인트 추가[](<setup_assistant_tutorial.md#step-3-add-virtual-joints> "Link to this heading")

가상 조인트는 주로 로봇을 세계에 연결하는 데 사용됩니다. 고정 베이스 매니퓰레이터인 팬더 암의 경우, 고정 가상 조인트를 정의하는 것은 선택 사항이지만, 여기서는 `world` 프레임에 `panda_link0`을 연결하는 `fixed` 가상 조인트를 정의할 것입니다. 이 가상 조인트는 암의 베이스가 세계 프레임에서 정지 상태를 유지함을 나타냅니다.

  * **가상 조인트** 패널 선택기를 클릭합니다. **가상 조인트 추가**를 클릭합니다.

  * 조인트 이름을 `virtual_joint`로 설정합니다.

  * 자식 링크를 `panda_link0`로, 부모 프레임 이름을 `world`로 설정합니다.

  * 조인트 유형을 `fixed`로 설정합니다.

  * **저장**을 클릭하면 다음 화면이 표시됩니다.


[![../../../_images/setup_assistant_panda_virtual_joints.png](../../../_images/setup_assistant_panda_virtual_joints.png) ](<../../../_images/setup_assistant_panda_virtual_joints.png>)

참고

가상 조인트는 이동 가능한 베이스를 가진 로봇, 예를 들어 이동형 매니퓰레이터에 특히 유용합니다. 로봇 베이스의 움직임을 모델링할 수 있게 해주며, 이는 움직임 계획과 제어에 필수적입니다. 예를 들어, 가상 평면 조인트를 사용하여 로봇 베이스 프레임을 오도메트리 프레임에 연결할 수 있으며, 이를 통해 환경에서의 로봇 움직임을 효과적으로 표현할 수 있습니다.

## 4단계: 계획 그룹 추가[](<setup_assistant_tutorial.md#step-4-add-planning-groups> "Link to this heading")

MoveIt의 계획 그룹은 팔이나 끝 에펙터와 같은 로봇의 다양한 부분을 의미적으로 설명하여 움직임 계획을 용이하게 합니다.

무브 그룹은 로봇의 특정 운동학 체인에 대응하도록 구성할 수 있으며, 이는 로봇의 기초에서 끝 에펙터까지의 변환 시퀀스를 정의하는 링크와 조인트의 집합입니다. 예를 들어, 무브 그룹은 로봇의 팔을 나타내도록 정의할 수 있으며, 이는 팔을 움직이기 위해 필요한 모든 링크와 조인트로 구성됩니다.

무브 그룹은 로봇상의 링크 또는 조인트 집합으로도 표현될 수 있습니다. 예를 들어, 무브 그룹은 로봇의 그리퍼를 나타내도록 정의할 수 있으며, 이는 그리퍼를 열거나 닫는 움직임을 실현하기 위해 함께 움직여야 하는 모든 링크 또는 조인트로 구성됩니다.

  * **계획 그룹** 패널 선택기를 클릭합니다.

  * **그룹 추가**를 클릭하면 다음 화면이 표시됩니다.


[![../../../_images/setup_assistant_panda_planning_groups.png](../../../_images/setup_assistant_panda_planning_groups.png) ](<../../../_images/setup_assistant_panda_planning_groups.png>)

팔 그룹 추가

  * 먼저 팬더 팔을 계획 그룹으로 추가합니다.

    * **그룹 이름**을 `panda_arm`으로 입력합니다.

    * 기본 운동학 솔버로 **kdl_kinematics_plugin/KDLKinematicsPlugin**을 선택합니다. 이는 MoveIt의 기본값입니다. 또는 [IKFast](<../ikfast/ikfast_tutorial.md>) 또는 [pick_ik](<https://github.com/PickNikRobotics/pick_ik>)과 같은 다른 플러그인을 사용할 수 있습니다.

    * **킨. 서치 리졸루션**과 **킨. 서치 타임아웃**은 기본값으로 그대로 두십시오.


[![../../../_images/setup_assistant_panda_arm_group.png](../../../_images/setup_assistant_panda_arm_group.png) ](<../../../_images/setup_assistant_panda_arm_group.png>)

  * 이제 **조인트 추가** 버튼을 클릭합니다. 왼쪽에 조인트 목록이 표시됩니다. 팔에 속한 모든 조인트를 선택하여 오른쪽으로 추가해야 합니다. 조인트는 내부 트리 구조에 저장된 순서대로 배열되어 있어 시리얼 체인의 조인트를 쉽게 선택할 수 있습니다.

    * `virtual_joint`를 클릭하고 키보드의 **Shift** 키를 누른 상태에서 `panda_joint8`을 클릭합니다. 그런 다음 **>** 버튼을 클릭하여 이러한 조인트를 오른쪽의 **선택된 조인트** 목록에 추가합니다.


[![../../../_images/setup_assistant_panda_arm_group_joints.png](../../../_images/setup_assistant_panda_arm_group_joints.png) ](<../../../_images/setup_assistant_panda_arm_group_joints.png>)

  * **저장**을 클릭하여 선택한 그룹을 저장합니다.


[![../../../_images/setup_assistant_panda_arm_group_saved.png](../../../_images/setup_assistant_panda_arm_group_saved.png) ](<../../../_images/setup_assistant_panda_arm_group_saved.png>)

끝 에펙터 그룹 추가

[![../../../_images/setup_assistant_panda_hand_group.png](../../../_images/setup_assistant_panda_hand_group.png) ](<../../../_images/setup_assistant_panda_hand_group.png>)

참고

끝 에펙터는 직렬 체인으로 연결된 링크로 구성되지 않으므로, 그룹의 **운동학 솔버**를 **None**으로 설정해야 합니다.

  * 다음 단계를 진행합니다.

    * **그룹 추가** 버튼을 클릭합니다.

    * **그룹 이름**을 `hand`로 입력합니다.

    * **운동학 솔버**를 기본값인 **None**으로 그대로 두십시오.

    * **킨. 서치 리졸루션**과 **킨. 서치 타임아웃**은 기본값으로 그대로 두십시오.

    * **링크 추가** 버튼을 클릭합니다.

    * `panda_hand`, `panda_leftfinger`, `panda_rightfinger`을 선택하고 오른쪽의 **선택된 링크** 목록에 추가합니다.

    * **저장**을 클릭합니다.


[![../../../_images/setup_assistant_panda_hand_group_links.png](../../../_images/setup_assistant_panda_hand_group_links.png) ](<../../../_images/setup_assistant_panda_hand_group_links.png>)

팔 그룹과 손 그룹을 모두 추가한 후, 사용자 지정 그룹 목록은 다음과 같이 보여야 합니다.

[![../../../_images/setup_assistant_panda_planning_groups_done.png](../../../_images/setup_assistant_panda_planning_groups_done.png) ](<../../../_images/setup_assistant_panda_planning_groups_done.png>)

참고

**서브그룹 추가** 옵션을 사용하여 다른 move 그룹으로 구성된 move 그룹을 만들 수 있습니다. 이는 여러 move 그룹을 함께 제어해야 하는 경우, 예를 들어 다중 암 시스템의 동시 움직임 계획 시에 유용할 수 있습니다.

## 5단계: 로봇 자세 추가[](<setup_assistant_tutorial.md#step-5-add-robot-poses> "Link to this heading")

설정 어시스턴트를 사용하면 로봇 구성에 사전 정의된 자세를 추가할 수 있으며, 이는 특정 초기 또는 준비 자세를 정의하는 데 유용할 수 있습니다. 나중에 MoveIt API를 사용하여 로봇을 이러한 자세로 이동하도록 명령할 수 있습니다.

팔을 위한 준비 자세 추가

  * **로봇 자세** 패널로 이동합니다.

  * **자세 추가**를 클릭합니다. 로봇은 기본 자세에 있으며, 모든 조인트가 0 값으로 설정되어 있습니다. 개별 조인트를 이동하여 만족할 때까지 조정한 다음 **저장**하여 자세를 저장합니다. 자세가 특정 그룹과 연결되어 있음을 참고하세요. 각 그룹에 대해 개별 자세를 저장할 수 있습니다.

  * `panda_arm`을 선택하고 다음 조인트 값으로 `ready` 자세를 정의합니다: `{0.0, -0.785, 0.0, -2.356, 0.0, 1.571, 0.785}`.

  * **중요 팁** : 모든 조인트를 움직여 보세요. URDF의 조인트 한도에 문제가 있다면 여기서 바로 확인할 수 있습니다.


[![../../../_images/setup_assistant_panda_predefined_arm_pose.png](../../../_images/setup_assistant_panda_predefined_arm_pose.png) ](<../../../_images/setup_assistant_panda_predefined_arm_pose.png>)

그리퍼를 위한 열림 및 닫힘 자세 추가

  * 팔의 자세를 정의하는 것과 동일한 단계를 따르지만, `hand` 그룹을 선택합니다.

  * `hand` 그룹에 대해 `open` 자세를 추가하고 조인트 값 `0.035`를 설정합니다.


[![../../../_images/setup_assistant_panda_predefined_hand_open_pose.png](../../../_images/setup_assistant_panda_predefined_hand_open_pose.png) ](<../../../_images/setup_assistant_panda_predefined_hand_open_pose.png>)

  * `hand` 그룹에 대해 `close` 자세를 추가하고 조인트 값 `0.0`을 설정합니다.


[![../../../_images/setup_assistant_panda_predefined_hand_close_pose.png](../../../_images/setup_assistant_panda_predefined_hand_close_pose.png) ](<../../../_images/setup_assistant_panda_predefined_hand_close_pose.png>)

참고

목록에 `panda_finger_joint1`만 표시되는 이유는 `panda_finger_joint2`가 그 값을 모방하기 때문입니다.

이전 단계를 완료한 후, `panda_arm` 및 `hand` 그룹에 대해 다음 세트의 로봇 자세가 정의되어야 합니다.

[![../../../_images/setup_assistant_panda_predefined_poses_done.png](../../../_images/setup_assistant_panda_predefined_poses_done.png) ](<../../../_images/setup_assistant_panda_predefined_poses_done.png>)

## 6단계: 끝 에펙터 레이블 지정[](<setup_assistant_tutorial.md#step-6-label-end-effectors> "Link to this heading")

이제 팬더의 손을 무브 그룹으로 추가했으므로, 이를 끝 에펙터로 지정할 수 있습니다. 그룹을 끝 에펙터로 지정하면 MoveIt이 이를 대상으로 특수 작업을 수행할 수 있습니다. 예를 들어, 끝 에펙터는 픽 앤드 플레이스 작업 중에 물체를 팔에 부착하는 데 사용될 수 있습니다.

  * **끝 에펙터** 패널로 이동합니다.

  * **끝 에펙터 추가**를 클릭합니다.

  * 그립퍼에 대한 **끝 에펙터 이름**으로 `hand`를 선택합니다.

  * **끝 에펙터 그룹**으로 `hand`를 선택합니다.

  * 이 끝 에펙터의 **부모 링크**로 `panda_link8`을 선택합니다.

  * **부모 그룹**은 비워 두십시오.


[![../../../_images/setup_assistant_panda_add_end_effector.png](../../../_images/setup_assistant_panda_add_end_effector.png) ](<../../../_images/setup_assistant_panda_add_end_effector.png>)

## 7단패시브 조인트 추가[](<setup_assistant_tutorial.md#step-7-add-passive-joints> "Link to this heading")

**패시브 조인트** 패널은 로봇에 존재하는 모든 패시브 조인트를 지정하는 데 사용됩니다. 이들은 구동되지 않는 조인트로, 즉 직접 제어할 수 없습니다. 플래너가 이들의 존재를 인식하고 이를 피해서 계획을 세울 수 있도록 패시브 조인트를 지정하는 것이 중요합니다. 플래너가 패시브 조인트에 대해 알지 못하면, 이들 조인트를 움직이도록 경로를 계획하려고 시도할 수 있으며, 이는 유효하지 않은 계획을 초래할 수 있습니다. 팬더 로봇 팔에는 패시브 조인트가 없으므로 이 단계는 건너뛸 수 있습니다.

## 8단계: ros2_control URDF 수정[](<setup_assistant_tutorial.md#step-8-ros2-control-urdf-modification> "Link to this heading")

**ros2_control URDF 수정** 패널은 로봇 URDF를 [ros2_control](<https://control.ros.org/master/index.html>)과 함께 작동하도록 수정하는 데 도움이 됩니다.

참고

로봇의 URDF/xacro에 이미 `ros2_control.xacro`가 포함되어 있다면 이 단계를 건너뛸 수 있습니다.

이 수정은 정의된 무브 그룹의 각 조인트에 대한 명령 및 상태 인터페이스 태그를 추가합니다. `command_interface` 태그는 조인트에 보낼 수 있는 명령 유형을 정의합니다. `state_interface` 태그는 조인트에서 읽을 수 있는 상태 정보 유형을 정의합니다.

기본적으로 MoveIt 설정 어시스턴트는 **위치** 명령 인터페이스와 **위치 및 속도** 상태 인터페이스를 가정하며, 이 설정을 그대로 진행할 것입니다.

[![../../../_images/setup_assistant_ros2_control_tags.png](../../../_images/setup_assistant_ros2_control_tags.png) ](<../../../_images/setup_assistant_ros2_control_tags.png>)

필요한 경우, 로봇 조인트에 대한 원하는 명령 또는 상태 인터페이스를 선택한 다음 **인터페이스 추가** 버튼을 클릭합니다.

## 9단계: ROS 2 컨트롤러[](<setup_assistant_tutorial.md#step-9-ros-2-controllers> "Link to this heading")

ROS 2 제어는 로봇의 실시간 제어를 위한 프레임워크로, 새로운 로봇 하드웨어의 통합을 관리하고 단순화하도록 설계되었습니다. 자세한 내용은 [ros2_control](<https://control.ros.org/master/index.html>) 문서를 참조하십시오.

**ROS 2 컨트롤러** 패널은 로봇 조인트를 구동하기 위한 시뮬레이션 컨트롤러를 자동 생성하는 데 사용할 수 있습니다.

[![../../../_images/setup_assistant_ros2_controllers.png](../../../_images/setup_assistant_ros2_controllers.png) ](<../../../_images/setup_assistant_ros2_controllers.png>)

팔 컨트롤러 추가

  * **ROS 2 컨트롤러** 패널 선택기를 클릭합니다.

  * **컨트롤러 추가**를 클릭하면 다음 화면이 표시됩니다.

  * 먼저 팬더 팔 조인트 궤적 컨트롤러를 추가합니다.

    * **컨트롤러 이름**을 `panda_arm_controller`로 입력합니다.

    * 컨트롤러 유형으로 **joint_trajectory_controller/JointTrajectoryController**를 선택합니다.


[![../../../_images/setup_assistant_panda_arm_ros2_controller_type.png](../../../_images/setup_assistant_panda_arm_ros2_controller_type.png) ](<../../../_images/setup_assistant_panda_arm_ros2_controller_type.png>)

  * 다음으로, 컨트롤러 조인트를 선택해야 합니다. 조인트는 개별적으로 추가하거나 무브 그룹을 통해 추가할 수 있습니다.

    * **플래닝 그룹 조인트 추가**를 클릭합니다.

    * **사용 가능한 그룹** 탭에서 `panda_arm` 그룹을 선택하고 **선택된 그룹**에 추가합니다.

    * **저장**을 클릭하여 선택한 컨트롤러를 저장합니다.


[![../../../_images/setup_assistant_panda_arm_ros2_controller_group.png](../../../_images/setup_assistant_panda_arm_ros2_controller_group.png) ](<../../../_images/setup_assistant_panda_arm_ros2_controller_group.png>)

손 컨트롤러 추가

  * 팔에 대한 단계와 동일하게 진행하지만, 컨트롤러 유형으로 **position_controllers/GripperActionController**를 선택합니다.


[![../../../_images/setup_assistant_hand_ros2_controller_type.png](../../../_images/setup_assistant_hand_ros2_controller_type.png) ](<../../../_images/setup_assistant_hand_ros2_controller_type.png>)

  * **사용 가능한 그룹** 탭에서 `hand` 그룹을 선택하고 **선택된 그룹**에 추가합니다.

    * **저장**을 클릭하여 선택한 컨트롤러를 저장합니다.


[![../../../_images/setup_assistant_hand_ros2_controller_group.png](../../../_images/setup_assistant_hand_ros2_controller_group.png) ](<../../../_images/setup_assistant_hand_ros2_controller_group.png>)

팔과 손 컨트롤러를 모두 선택한 후, 컨트롤러 목록은 다음과 같아야 합니다.

[![../../../_images/setup_assistant_ros2_controllers_done.png](../../../_images/setup_assistant_ros2_controllers_done.png) ](<../../../_images/setup_assistant_ros2_controllers_done.png>)

## 10단계: MoveIt 컨트롤러[](<setup_assistant_tutorial.md#step-10-moveit-controllers> "Link to this heading")

MoveIt은 계획된 경로를 실행하기 위해 `FollowJointTrajectoryAction` 인터페이스를 갖는 경로 컨트롤러가 필요합니다. 이 인터페이스는 생성된 경로를 로봇 ROS 2 컨트롤러로 전송합니다.

**MoveIt 컨트롤러** 패널은 MoveIt 컨트롤러 관리자가 사용할 컨트롤러를 자동 생성하는 데 사용될 수 있습니다. 컨트롤러 이름이 이전 ROS 2 컨트롤러 단계에서 구성한 이름과 일치하는지 확인하십시오. 이 단계의 사용자 인터페이스는 이전 단계와 유사합니다.

[![../../../_images/setup_assistant_moveit_controllers.png](../../../_images/setup_assistant_moveit_controllers.png) ](<../../../_images/setup_assistant_moveit_controllers.png>)

팔의 MoveIt 컨트롤러 추가

  * **MoveIt 컨트롤러** 패널 선택기를 클릭합니다.

  * **컨트롤러 추가**를 클릭하여 새로운 팔 컨트롤러를 생성합니다.

    * **컨트롤러 이름**을 `panda_arm_controller`로 입력합니다.

    * 컨트롤러 유형으로 **FollowJointTrajectory**를 선택합니다.

    * `panda_arm` 플래닝 그룹의 컨트롤러 조인트를 선택합니다.

    * 컨트롤러를 저장합니다.


[![../../../_images/setup_assistant_panda_arm_moveit_controller_type.png](../../../_images/setup_assistant_panda_arm_moveit_controller_type.png) ](<../../../_images/setup_assistant_panda_arm_moveit_controller_type.png>)

손의 MoveIt 컨트롤러 추가

  * **컨트롤러 추가**를 클릭하여 새로운 컨트롤러를 생성합니다.

    * **컨트롤러 이름**을 `hand_controller`로 입력합니다.

    * 컨트롤러 유형으로 **Gripper Command**를 선택합니다.

    * `hand` 플래닝 그룹의 컨트롤러 조인트를 선택합니다.

    * 컨트롤러를 저장합니다.


[![../../../_images/setup_assistant_hand_moveit_controller_type_gripper.png](../../../_images/setup_assistant_hand_moveit_controller_type_gripper.png) ](<../../../_images/setup_assistant_hand_moveit_controller_type_gripper.png>)

이전 단계를 완료한 후, 팔과 손에 대한 MoveIt 컨트롤러 목록은 다음과 같이 표시되어야 합니다.

[![../../../_images/setup_assistant_moveit_controllers_done_gripper.png](../../../_images/setup_assistant_moveit_controllers_done_gripper.png) ](<../../../_images/setup_assistant_moveit_controllers_done_gripper.png>)

## 11단계: 인식[](<setup_assistant_tutorial.md#step-11-perception> "Link to this heading")

설정 어시스턴트의 인식 탭은 로봇에서 사용되는 3D 센서의 설정을 구성하는 데 사용됩니다. 이러한 설정은 **sensors_3d.yaml**이라는 이름의 YAML 구성 파일에 저장됩니다.

**sensors_3d.yaml** 파일이 필요하지 않은 경우, **None**을 선택하고 다음 단계로 진행하십시오.

[![../../../_images/setup_assistant_panda_3d_perception.png](../../../_images/setup_assistant_panda_3d_perception.png) ](<../../../_images/setup_assistant_panda_3d_perception.png>)

**point_cloud** 구성 매개변수를 생성하려면 다음 예시를 참조하십시오:

참고

이 구성은 팬더 로봇 팔에 유효하지 않습니다. 왜냐하면 `head_mounted_kinect` 카메라가 없기 때문입니다.

[![../../../_images/setup_assistant_panda_3d_perception_point_cloud.png](../../../_images/setup_assistant_panda_3d_perception_point_cloud.png) ](<../../../_images/setup_assistant_panda_3d_perception_point_cloud.png>)

이러한 매개변수에 대한 자세한 내용은 [인식 파이프라인 튜토리얼](<../perception_pipeline/perception_pipeline_tutorial.md>)을 참조하십시오.

## 12단계: 런치 파일[](<setup_assistant_tutorial.md#step-12-launch-files> "Link to this heading")

**런치 파일** 패널에서 생성될 런치 파일 목록을 볼 수 있습니다. 기본 옵션은 일반적으로 충분하지만, 애플리케이션에 특정 요구 사항이 있는 경우 필요에 따라 변경할 수 있습니다. 각 파일을 클릭하여 기능 요약을 볼 수 있습니다.

[![../../../_images/setup_assistant_launch_files.png](../../../_images/setup_assistant_launch_files.png) ](<../../../_images/setup_assistant_launch_files.png>)

## 13단계: 작성자 정보 추가[](<setup_assistant_tutorial.md#step-13-add-author-information> "Link to this heading")

Colcon은 출판 목적으로 작성자 정보가 필요합니다.

  * **작성자 정보** 패널로 이동합니다.

  * 이름과 이메일 주소를 입력합니다.




## 14단계: 구성 파일 생성[](<setup_assistant_tutorial.md#step-14-generate-configuration-files> "Link to this heading")

거의 다 왔습니다. 마지막 단계 - MoveIt을 사용하기 위해 필요한 모든 구성 파일을 생성하는 것입니다.

  * **구성 파일** 패널로 이동합니다. 생성될 ROS 2 패키지의 위치와 이름을 선택한 새로운 구성 파일 세트를 포함할 것입니다. **찾아보기**를 클릭하고 좋은 위치(예를 들어, ROS 2 작업 공간의 src 디렉토리)를 선택한 다음 **폴더 생성**을 클릭하여 `panda_moveit_config`라고 이름을 지정한 후 **열기**를 클릭합니다. 생성된 모든 파일은 선택한 디렉터리에 바로 들어갑니다.

  * **패키지 생성** 버튼을 클릭합니다. 설정 어시스턴트는 이제 선택한 디렉터리에 런치 및 구성 파일 세트를 생성합니다. 생성된 모든 파일은 생성될 파일 탭에 표시되며, 각 파일을 클릭하여 그 기능에 대한 설명을 볼 수 있습니다. 생성된 파일에 대한 자세한 내용은 [문서의 구성 섹션](<../examples.md>)을 참조하십시오.


[![../../../_images/setup_assistant_done.png](../../../_images/setup_assistant_done.png) ](<../../../_images/setup_assistant_done.png>)

축하합니다! 이제 MoveIt에 필요한 구성 파일 생성을 모두 마쳤습니다.

## panda_moveit_config 패키지 빌드 및 데모 실행[](<setup_assistant_tutorial.md#build-the-panda-moveit-config-package-and-run-the-demo> "Link to this heading")

생성된 `panda_moveit_config` 패키지만 빌드하고 데모를 실행하려면 다음 단계를 따르세요.
    
    
    cd ~/ws_moveit2
    colcon build --packages-select panda_moveit_config
    source install/setup.bash
    

MoveIt 데모를 시작하여 RViz에서 로봇과의 상호작용을 통한 움직임 계획 및 실행을 수행합니다.
    
    
    ros2 launch panda_moveit_config demo.launch.py
    

로봇을 사전 정의된 `ready` 자세로 이동시키고 손의 `open` 및 `close` 움직임을 실행하는 예시는 [이 짧은 YouTube 동영상](<https://youtu.be/f__udZlnTdM>)을 참조하세요.

## 다음 단계[](<setup_assistant_tutorial.md#what-s-next> "Link to this heading")

RViz를 사용한 MoveIt 움직임 계획 시작하기

  * 생성된 구성 파일을 사용하여 RViz에서 MoveIt으로 움직임 계획을 계획하고 시각화하는 방법을 알아보세요. 단계별 가이드는 [RViz에서의 MoveIt 빠른 시작 튜토리얼](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)을 참조하세요.




첫 번째 C++ MoveIt 애플리케이션 작성하기

  * [이 튜토리얼](<../../tutorials/your_first_project/your_first_project.md>)을 따라 MoveIt을 사용하는 첫 번째 C++ 애플리케이션을 작성하고, [이 예시](<../move_group_interface/move_group_interface_tutorial.md>)에서 `MoveGroupInterface`를 익혀 로봇에 대한 움직임 계획을 계획, 실행, 시각화하는 데 사용하세요.




URDF vs SRDF: 차이점 이해하기

  * 이 튜토리얼에서 언급된 URDF 및 SRDF 구성 요소에 대한 자세한 내용은 [URDF 및 SRDF](<../urdf_srdf/urdf_srdf_tutorial.md>) 페이지를 참조하세요.




사용 가능한 역운동학 솔버 탐색하기

  * 기본 KDL 솔버 대신 사용할 수 있는 대체 IK 솔버에 대해 알아보려면 [IKFast](<../ikfast/ikfast_tutorial.md>) 및 [pick_ik](<https://github.com/PickNikRobotics/pick_ik>)를 참조하세요.



