---
source: https://moveit.picknik.ai/main/doc/tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.html
---

# MoveIt Quickstart in RViz[](<quickstart_in_rviz_tutorial.md#moveit-quickstart-in-rviz> "Link to this heading")

[![../../../_images/rviz_plugin_head.png](../../../_images/rviz_plugin_head.png) ](<../../../_images/rviz_plugin_head.png>)

이 튜토리얼에서는 RViz와 MoveIt Display 플러그인을 사용하여 MoveIt에서 모션 플랜을 만드는 방법을 배웁니다. Rviz는 ROS의 주요 시각화 도구이며 로봇 공학 디버깅에 매우 유용합니다. MoveIt Display 플러그인을 사용하면 가상 환경(플래닝 씬)을 설정하고, 로봇의 시작 및 목표 상태를 대화형으로 생성하고, 다양한 모션 플래너를 테스트하며, 출력을 시각화할 수 있습니다. 이제 시작해 봅시다!

## 시작하기[](<quickstart_in_rviz_tutorial.md#getting-started> "Link to this heading")

아직 수행하지 않았다면 [Getting Started](<../getting_started/getting_started.md>)의 단계를 완료했는지 확인하거나 [Docker Guide](<../../how_to_guides/how_to_setup_docker_containers_in_ubuntu.md>)를 따르세요. Docker 가이드를 따랐다면 튜토리얼을 설정하기 위해 [Create A Colcon Workspace and Download Tutorials](<../getting_started/getting_started.md#create-colcon-workspace>) 가이드부터 계속 진행하세요.

## 단계 1: 데모 실행 및 플러그인 구성[](<quickstart_in_rviz_tutorial.md#step-1-launch-the-demo-and-configure-the-plugin> "Link to this heading")

  * 데모 실행:
        
        ros2 launch moveit2_tutorials demo.launch.py
        

  * 처음 수행하는 경우 RViz에 빈 세계가 표시되고 Motion Planning 플러그인을 추가해야 합니다.

    * RViz에 빈 세계가 표시되어야 합니다:

[![A](../../../_images/rviz_empty.png)](<../../../_images/rviz_empty.png>)

    * RViz의 Displays 탭에서 _Add_ 버튼을 누릅니다:

[![B](../../../_images/rviz_click_add.png)](<../../../_images/rviz_click_add.png>)

    * moveit_ros_visualization 폴더에서 DisplayType으로 “MotionPlanning”을 선택하고 “Ok”를 누릅니다.

[![C](../../../_images/rviz_plugin_motion_planning_add.png)](<../../../_images/rviz_plugin_motion_planning_add.png>)

    * 이제 RViz에서 Kinova 로봇을 볼 수 있어야 합니다:

[![D](../../../_images/rviz_start.png)](<../../../_images/rviz_start.png>)



  * Motion Planning 플러그인이 로드된 후 이를 구성할 수 있습니다. “Displays” 하위 창의 “Global Options” 탭에서 **Fixed Frame** 필드를 `/base_link` 로 설정합니다

  * 이제 로봇(Kinova Gen 3)에 맞게 플러그인을 구성할 수 있습니다. “Displays” 내에서 “MotionPlanning”을 클릭합니다.

    * **Robot Description** 필드가 `robot_description` 로 설정되어 있는지 확인합니다.

    * **Planning Scene Topic** 필드가 `/monitored_planning_scene` 로 설정되어 있는지 확인합니다. topic 이름을 클릭하여 topic-name 드롭다운을 표시합니다.

    * **Planned Path** 아래의 **Trajectory Topic** 필드가 `/display_planned_path` 로 설정되어 있는지 확인합니다.

    * **Planning Request** 에서 **Planning Group** 을 `manipulator` 로 변경합니다. MotionPlanning 패널의 왼쪽 하단에서도これを 확인할 수 있습니다.


[![../../../_images/rviz_plugin_start.png](../../../_images/rviz_plugin_start.png) ](<../../../_images/rviz_plugin_start.png>)

## 단계 2: 시각화된 로봇과 상호작용하기[](<quickstart_in_rviz_tutorial.md#step-2-play-with-the-visualized-robots> "Link to this heading")

네 가지 서로 겹쳐진 시각화가 있습니다:

  1. `/monitored_planning_scene` 계획 환경에서의 로봇 구성 (기본적으로 활성화됨).

  2. 로봇의 계획된 경로 (기본적으로 활성화됨).

  3. 초록색: 모션 계획의 시작 상태 (기본적으로 비활성화됨).

  4. 주황색: 모션 계획의 목표 상태 (기본적으로 활성화됨).




이러한 시각화의 표시 상태는 체크박스를 사용하여 켜고 끌 수 있습니다:

  1. **Scene Robot** 트리 메뉴의 **Show Robot Visual** 체크박스로 계획 씬 로봇을 표시/숨김.

  2. **Planned Path** 트리 메뉴의 **Show Robot Visual** 체크박스로 계획된 경로를 표시/숨김.

  3. **Planning Request** 트리 메뉴의 **Query Start State** 체크박스로 시작 상태를 표시/숨김.

  4. **Planning Request** 트리 메뉴의 **Query Goal State** 체크박스로 목표 상태를 표시/숨김.



  * 이러한 모든 체크박스를 조작하여 다양한 시각화를 켜고 꺼 보세요.


[![../../../_images/rviz_plugin_visualize_robots.png](../../../_images/rviz_plugin_visualize_robots.png) ](<../../../_images/rviz_plugin_visualize_robots.png>)

## 단계 3: Kinova Gen 3과 상호작용하기[](<quickstart_in_rviz_tutorial.md#step-3-interact-with-the-kinova-gen-3> "Link to this heading")

다음 단계에서는 씬 로봇, 시작 상태 및 목표 상태만 표시하려면 다음과 같이 설정합니다:

  1. **Planned Path** 트리 메뉴에서 **Show Robot Visual** 체크박스를 체크합니다

  2. **Scene Robot** 트리 메뉴에서 **Show Robot Visual** 체크박스를 해제합니다

  3. **Planning Request** 트리 메뉴에서 **Query Goal State** 체크박스를 체크합니다

  4. **Planning Request** 트리 메뉴에서 **Query Start State** 체크박스를 체크합니다




이제 두 개의 인터랙티브 마커가 표시되어야 합니다. 주황색 팔에 해당하는 마커는 모션 계획의 “목표 상태”를 설정하는 데 사용되며, 녹색 팔에 해당하는 마커는 “시작 상태”를 설정하는 데 사용됩니다. 인터랙티브 마커가 보이지 않으면 RViz 상단 메뉴에서 **Interact** 를 누르세요(일부 도구가 숨겨져 있을 수 있으므로 상단 메뉴의 **“+”** 를 눌러 **Interact** 도구를 추가하도록 표시된 예시를 따르세요).

[![../../../_images/rviz_plugin_interact.png](../../../_images/rviz_plugin_interact.png) ](<../../../_images/rviz_plugin_interact.png>)

이제 이러한 마커를 사용하여 팔을 끌어 déplacer하고 방향을 변경할 수 있습니다. 시도해 보세요!

### 충돌로 이동하기[](<quickstart_in_rviz_tutorial.md#moving-into-collision> "Link to this heading")

이 섹션에서는 계획된 경로와 목표 상태를 숨깁니다:

  1. **Planned Path** 트리 메뉴에서 **Show Robot Visual** 체크박스를 해제합니다

  2. **Planning Request** 트리 메뉴에서 **Query Goal State** 체크박스를 해제합니다

이제 초록색 팔(시작 상태)만 보여야 합니다. 팔을 움직여 두 개의 링이 서로 충돌하는 구성으로 만들어 보세요.(어려운 경우 MotionPlanning 플러그인의 Planning 탭 아래에 있는 “Use Collision-Aware IK” 체크박스가 선택 해제되어 있는지 확인하세요.) 충돌이 발생하면 충돌에 관련된 링이 빨간색으로 변합니다.

[![../../../_images/rviz_plugin_collision.png](../../../_images/rviz_plugin_collision.png) ](<../../../_images/rviz_plugin_collision.png>)

이제 “Use Collision-Aware IK” 체크박스를 선택하고 다시 두 개의 링이 충돌하도록 움직여 보세요. 체크박스가 선택되면 IK 솔버가 원하는 엔드 이펙터 자세에 대해 충돌 없는 해를 찾으려고 시도합니다. 선택되지 않으면 솔버가 해에 충돌을 허용합니다. 충돌에 관련된 링은 체크박스의 상태와 관계없이 항상 빨간색으로 시각화됩니다.

[![../../../_images/rviz_plugin_collision_aware_ik_checkbox.png](../../../_images/rviz_plugin_collision_aware_ik_checkbox.png) ](<../../../_images/rviz_plugin_collision_aware_ik_checkbox.png>)

### 도달 가능한 작업 공간 외부로 이동하기[](<quickstart_in_rviz_tutorial.md#moving-out-of-reachable-workspace> "Link to this heading")

엔드 이펙터가 도달 가능한 작업 공간 밖으로 이동하려고 할 때何が起こるか을 관찰해 보세요.

[![../../../_images/rviz_plugin_invalid.png](../../../_images/rviz_plugin_invalid.png) ](<../../../_images/rviz_plugin_invalid.png>)

다음 섹션으로 이동하기 전에 계획된 경로와 목표 상태를 다시 활성화합니다:

  1. **Planned Path** 트리 메뉴에서 **Show Robot Visual** 체크박스를 체크합니다

  2. **Planning Request** 트리 메뉴에서 **Query Goal State** 체크박스를 체크합니다

### 관절 이동 또는 널 스페이스에서의 이동[](<quickstart_in_rviz_tutorial.md#moving-joints-or-in-null-space> "Link to this heading")

**Joints** 탭을 사용하여 단일 관절과 7-DOF 로봇의 redundant(중복) 관절을 움직일 수 있습니다. 아래 애니메이션에 표시된 것처럼 “null space exploration” 슬라이더를 움직여 보세요.

엔드 이펙터가 고정된 상태에서 관절이 움직이는 모습 

## 단계 4: Kinova Gen 3과 함께 모션 플래닝 사용하기[](<quickstart_in_rviz_tutorial.md#step-4-use-motion-planning-with-the-kinova-gen-3> "Link to this heading")

  * 이제 MoveIt RViz 플러그인을 사용하여 Kinova Gen 3으로 모션 플래닝을 시작할 수 있습니다.

    * 시작 상태를 원하는 위치로 이동합니다.

    * 목표 상태를 다른 원하는 위치로 이동합니다.

    * 두 상태가 로봇 자체와 충돌하지 않는지 확인합니다.

    * **Planned Path** 트리 메뉴에서 **Show Trail** 체크박스를 해제합니다.

  * **MotionPlanning** 창의 **Planning** 탭에서 **Plan** 버튼을 누릅니다.

  * **Planned Path** 트리 메뉴에서 **Show Trail** 체크박스를 체크합니다. 이제 일련의 마니툴레이터 포즈로 구성된 팔의 경로가 표시되어야 합니다.


[![../../../_images/rviz_plugin_planned_path.png](../../../_images/rviz_plugin_planned_path.png) ](<../../../_images/rviz_plugin_planned_path.png>)

### 궤적 웨이포인트 검사하기[](<quickstart_in_rviz_tutorial.md#introspecting-trajectory-waypoints> "Link to this heading")

RViz에서 궤적의 웨이포인트를 점별로 시각적으로 검사할 수 있습니다.

  * “ _Panels_ ” 메뉴에서 “ _Trajectory - Trajectory Slider_ ”를 선택합니다. RViz에 새로운 슬라이더 패널이 표시됩니다.

  * 목표 자세를 설정한 다음 _Plan_ 을 실행합니다.

  * “ _Slider_ ” 패널을 가지고 놀아 보세요(예: 슬라이더를 움직이고 _Play_ 버튼을 누릅니다).




참고: 엔드 이펙터를 새로운 목표 위치로 배치한 후 _Play_ 를 실행하기 전에 반드시 _Plan_ 을 실행해야 합니다. 그렇지 않으면 이전에 사용 가능한 목표의 웨이포인트가 표시될 수 있습니다.

[![../../../_images/rviz_plugin_plan_slider.png](../../../_images/rviz_plugin_plan_slider.png) ](<../../../_images/rviz_plugin_plan_slider.png>)

### 데카르트 모션 플래닝하기[](<quickstart_in_rviz_tutorial.md#plan-cartesian-motions> "Link to this heading")

“Use Cartesian Path” 체크박스가 활성화되면 로봇이 데카르트 공간에서 엔드 이펙터를 선형으로 이동하려고 시도합니다.

[![../../../_images/rviz_plugin_plan_free.png](../../../_images/rviz_plugin_plan_free.png) ](<../../../_images/rviz_plugin_plan_free.png>) [![../../../_images/rviz_plugin_plan_cartesian.png](../../../_images/rviz_plugin_plan_cartesian.png) ](<../../../_images/rviz_plugin_plan_cartesian.png>)

### 궤적 실행 및 속도 조정[](<quickstart_in_rviz_tutorial.md#executing-trajectories-adjusting-speed> "Link to this heading")

성공적인 플래닝 후에 “Plan & Execute” 또는 “Execute”를 클릭하면 경로가 로봇으로 전송됩니다 - 이 튜토리얼에서는 `kinova_demo.launch` 를 사용했으므로 로봇은 시뮬레이션만 수행됩니다.

처음에는 기본 속도 및 가속도가 로봇의 최대값의 10%(`0.1`)로 스케일링됩니다. 아래에 표시된 Planning 탭에서 이러한 스케일링 요인을 변경하거나, 로봇의 `moveit_config` 에 있는 `joint_limits.yaml` 파일을 수정하여 기본값을 변경할 수 있습니다.

[![../../../_images/rviz_plugin_collision_aware_ik_checkbox.png](../../../_images/rviz_plugin_collision_aware_ik_checkbox.png) ](<../../../_images/rviz_plugin_collision_aware_ik_checkbox.png>)

## 다음 단계[](<quickstart_in_rviz_tutorial.md#next-steps> "Link to this heading")

### RViz 시각화 도구[](<quickstart_in_rviz_tutorial.md#rviz-visual-tools> "Link to this heading")

많은 튜토리얼에서는 데모를 단계별로 안내하기 위해 `moveit_visual_tools` 를 사용합니다. 다음 튜토리얼로 넘어가기 전에 **RvizVisualToolsGui** 를 활성화하는 것이 좋습니다.

“ _Panels_ ” 메뉴에서 “ _Add New Panels_ ”를 선택합니다. 메뉴에서 “ _RvizVisualToolsGui_ ”를 선택하고 OK를 클릭합니다. RViz에 새로운 패널이 추가되어 표시됩니다.

[![../../../_images/rviz_add_rviz_visual_tools.png](../../../_images/rviz_add_rviz_visual_tools.png) ](<../../../_images/rviz_add_rviz_visual_tools.png>) [![../../../_images/rviz_panels.png](../../../_images/rviz_panels.png) ](<../../../_images/rviz_panels.png>)

### 구성 저장하기[](<quickstart_in_rviz_tutorial.md#saving-your-configuration> "Link to this heading")

RViz에서는 `File->Save Config` 를 사용하여 구성을 저장할 수 있습니다. 다음 튜토리얼로 넘어가기 전에これを 수행해야 합니다. 새 이름으로 구성을 저장하려면 `File->Save Config As` 를 사용하고 다음과 같이 구성 파일을 참조할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials demo.launch.py rviz_config:=your_rviz_config.rviz
    

`your_rviz_config.rviz` 를 `moveit2_tutorials/doc/tutorials/quickstart_in_rviz/launch/` 디렉터리에 저장한 파일 이름으로 바꾸고 워크스페이스를 빌드하여 파일을 찾을 수 있도록 하세요.

### 다음 튜토리얼[](<quickstart_in_rviz_tutorial.md#next-tutorial> "Link to this heading")

[Your First MoveIt Project](<../your_first_project/your_first_project.md>) 에서는 MoveIt을 사용하여 모션을 계획하고 실행하는 C++ 프로그램을 만듭니다.
