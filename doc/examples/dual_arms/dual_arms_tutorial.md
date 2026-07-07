---
source: https://moveit.picknik.ai/main/doc/examples/dual_arms/dual_arms_tutorial.html
---

# Dual Arms with MoveIt[](<dual_arms_tutorial.md#dual-arms-with-moveit> "Link to this heading")

MoveIt을 사용하여 두 개 이상의 조작기를 제어하는 데는 꽤 많은 구성 단계가 필요합니다. 다행히도 시간이 지남에 따라 과정이 쉬워졌습니다. 여기서는 예시를 제공하고 1개의 로봇에서 X개의 로봇으로 전환하기 위해 필요한 모든 변경 사항을 나열합니다.

이 예제의 실행 및 구성 파일은 [여기](<https://github.com/moveit/moveit_resources/tree/ros2/dual_arm_panda_moveit_config>)에서 확인할 수 있습니다.

## 데모 실행하기[](<dual_arms_tutorial.md#running-the-demo> "Link to this heading")

바로 시작해 보겠습니다. 다음 명령을 실행하세요:
    
    
    ros2 launch dual_arm_panda_moveit_config demo.launch.py
    

RViz가 실행되어 이중 팔 시스템을 볼 수 있어야 합니다. 드롭다운 메뉴에서 `left_panda_arm` 또는 `right_panda_arm`을 선택할 수 있으며, 어느 쪽이든 계획을 세우고 동작을 실행할 수 있습니다.

[![../../../_images/rviz_dual_arms.png](../../../_images/rviz_dual_arms.png) ](<../../../_images/rviz_dual_arms.png>)

## 이중 팔 시스템에 필요한 변경 사항은 무엇인가요?[](<dual_arms_tutorial.md#what-changes-were-required-for-the-dual-arm-system> "Link to this heading")

  * Panda arm xacro 파일인 `panda_arm_macro.urdf.xacro`에 `prefix` 인수가 추가되었습니다. 이제 모든 링크와 조인트가 `left_` 또는 `right_`로 접두사가 붙습니다.

  * `left_initial_positions.yaml` 및 `right_initial_positions.yaml` 파일을 추가합니다. (이것은 시뮬레이션 시에만 필요하며, 실제 하드웨어 로봇을 사용할 때는 적용되지 않습니다.) `panda.ros2_control.xacro`에 `left_` 또는 `right_` 접두사를 전달하여 이 파일을 선택합니다.

  * `panda.ros2_control.xacro`의 모든 조인트가 `prefix` 인수로 접두사가 붙어 왼쪽 및 오른쪽 팔에 대해 고유하도록 해야 합니다.

  * ros2_control 매크로의 이름도 `prefix`로 접두사가 붙어 고유해야 합니다:
        
        <ros2_control name="${prefix}${name}" type="system">
        

  * `ros2_controllers.yaml`라는 ros2_control 구성 파일에서 두 팔에 필요한 컨트롤러를 열거해야 합니다. 이러한 컨트롤러가 `demo.launch.py`에서 실행되도록 해야 합니다.

  * `panda.srdf`에서 각 팔에 대한 joint 그룹을 정의해야 합니다. 이렇게 하면 MoveIt이 각 팔을 구성하는 조인트를 알 수 있습니다. joint 그룹은 `left_panda_arm` 및 `right_panda_arm`이라는 이름을 가집니다. 또한 각 팔에 대한 엔드 이펙터도 정의해야 합니다.

  * `kinematics.yaml`에서 각 팔에 대한 운동학 솔버를 정의해야 합니다.

  * `moveit_controllers.yaml`에서 MoveIt이 경로를 실행할 수 있는 컨트롤러를 정의해야 합니다. 여기서는 각 팔에 대한 경로 컨트롤러가 있습니다.

  * 또한 `moveit_controllers.yaml`에서 MoveIt이 사용할 컨트롤러 관리 전략을 정의해야 합니다. 구성 측면에서 가장 간단한 옵션은 `moveit_ros_control_interface/Ros2ControlManager`입니다. 또한 `moveit_simple_controller_manager/MoveItSimpleControllerManager`를 사용할 수 있지만, 이는 추가적인 네임스페이싱과 조인트의 추가 열거가 필요합니다.



