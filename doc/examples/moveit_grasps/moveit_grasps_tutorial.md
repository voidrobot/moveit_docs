---
source: https://moveit.picknik.ai/main/doc/examples/moveit_grasps/moveit_grasps_tutorial.html
---

# MoveIt Grasps[](<moveit_grasps_tutorial.md#moveit-grasps> "Link to this heading")

[![../../../_images/moveit_grasps.png](../../../_images/moveit_grasps.png) ](<../../../_images/moveit_grasps.png>)

MoveIt Grasps은 블록이나 원통 같은 물체용 그립 생성기이며, MoveIt 피크 앤 플레이스 파이프라인의 대체로 사용할 수 있습니다. MoveIt Grasps는 접근, 리프트 및 후퇴 모션의 접근 가능성과 카르테시안 계획에 기반한 그립 필터링 기능을 제공합니다.

그립 생성 알고리즘은 단순한 사다리꼴 형태를 기반으로 하며, 마찰 콘 또는 기타 그립 역학은 고려하지 않습니다.

MoveIt Grasps는 평행 핑거 그립퍼와 흡착 그립퍼 모두에서 사용할 수 있습니다.

## 시작하기[](<moveit_grasps_tutorial.md#getting-started> "Link to this heading")

아직 하지 않았다면, [시작하기](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## MoveIt Grasps 설치[](<moveit_grasps_tutorial.md#installing-moveit-grasps> "Link to this heading")

### 소스에서 설치[](<moveit_grasps_tutorial.md#install-from-source> "Link to this heading")

[moveit_grasps](<https://github.com/moveit/moveit_grasps>) 저장소를 [카티킨 워크스페이스](<https://moveit.github.io/moveit_tutorials/doc/getting_started/getting_started.html#create-a-catkin-workspace>)에 클론합니다. 이 튜토리얼에서는 [panda_moveit_config](<https://github.com/moveit/panda_moveit_config>)의 Franka Emika의 Panda 로봇 설정을 사용합니다:
    
    
    cd ~/ws_moveit/src
    git clone -b $ROS_DISTRO-devel https://github.com/moveit/moveit_grasps.git
    

rosdep 도구를 사용하여 의존성을 자동으로 설치합니다:
    
    
    rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO
    

워크스페이스를 빌드합니다:
    
    
    catkin build
    

### Debian에서 설치[](<moveit_grasps_tutorial.md#install-from-debian> "Link to this heading")

**참고:** 이 패키지는 2019년 4월 11일 기준으로 아직 출시되지 않았습니다:
    
    
    sudo apt-get install ros-$ROS_DISTRO-moveit-grasps
    

## 데모 스크립트[](<moveit_grasps_tutorial.md#demo-scripts> "Link to this heading")

MoveIt Grasps를 시연하고 MoveIt Grasps 구성 파라미터를 시각화하는 4개의 데모 스크립트를 제공합니다.

데모를 실행하기 전에 먼저 다음 명령으로 Rviz를 시작해야 합니다:
    
    
    roslaunch moveit_grasps rviz.launch
    

기본 설정은 두 손가락 그립퍼를 사용합니다. 흡착 그립퍼를 사용한 데모를 실행하려면 Rviz를 실행할 때 그립퍼를 지정하세요:
    
    
    roslaunch moveit_grasps rviz.launch gripper:=suction
    

**주의:** [panda_moveit_config](<https://github.com/moveit/panda_moveit_config>)의 릴리스 버전은 소스 버전보다 뒤쳐질 수 있습니다. 데모에서 문제가 발생하면, 먼저 [panda_moveit_config](<https://github.com/moveit/panda_moveit_config>)를 소스에서 다운로드하여 빌드하는 것이 좋습니다.

### 1) 전체 MoveIt Grasps 파이프라인[](<moveit_grasps_tutorial.md#the-entire-moveit-grasps-pipeline> "Link to this heading")

전체 MoveIt Grasps 파이프라인을 보려면 다음을 실행하세요:
    
    
    roslaunch moveit_grasps grasp_pipeline_demo.launch
    

[![../../../_images/grasp_pipeline_demo.gif](../../../_images/grasp_pipeline_demo.gif) ](<../../../_images/grasp_pipeline_demo.gif>)

### 2) 그립퍼 파라미터 시각화[](<moveit_grasps_tutorial.md#visualize-gripper-parameters> "Link to this heading")

그립퍼별 파라미터를 시각화하려면:
    
    
    roslaunch moveit_grasps grasp_poses_visualizer_demo.launch
    

결과는 다음과 같아야 합니다:

[![../../../_images/moveit_grasps_poses.jpg](../../../_images/moveit_grasps_poses.jpg) ](<../../../_images/moveit_grasps_poses.jpg>)

### 3) 그립 생성 시각화[](<moveit_grasps_tutorial.md#visualize-grasp-generation> "Link to this heading")

이 도구는 그립 생성 중에 점수가 어떻게 작동하는지 여러 개념을 보여줍니다. 선택된 그립은 다음과 같은 방법을 기반으로 합니다:

>   * _이상적인 TCP 그립 포즈_ : 생성기는 입력된 선호 그립을 기반으로 선택된 그립을 편향시킵니다. 예를 들어, '물체를 잡을 때 엔드 이펙터가 왼쪽 아래로 향하도록'이라고 말할 수 있습니다.
> 
>   * _포즈 기반 그립 점수 가중치_ : 특정 traslational 또는 회전 축의 가중치를 증가시켜 해당 축에 대한 점수를 높입니다.
> 
>   * _깊이 기반 그립 점수 가중치_ : 다른 파라미터보다 더 깊은 그립 깊이(손가락이 물체를 둘러싸는 정도)를 편향시킵니다.
> 
>   * _너비 기반 그립 점수 가중치_ : (평행 핑거 그립퍼만 해당) 다른 파라미터보다 더 넓은 핑거 그립(물체와 손가락 패드 사이의 가용 공간)을 편향시킵니다.
> 
>   * _오버행 그립 점수 가중치_ : (흡착 그립퍼만 해당) 흡착 그립을 물체와의 완전한 겹침 방향으로 편향시킵니다. 이 점수 메트릭은 흡착 영역이 물체와 접촉하는 백분의 몇의 제곱을 사용합니다. 제곱을 사용함으로써 여러 흡착 영역(보크셀)을 가진 흡착 그립퍼는 한 보크셀에서 100% 겹침을 가진 해보다는 두 보크셀에서 각각 50% 겹침을 가진 해에 편향됩니다.
> 
> 


시각화하려면:
    
    
    roslaunch moveit_grasps grasp_generator_demo.launch
    

[![../../../_images/grasp_generator_demo.png](../../../_images/grasp_generator_demo.png) ](<../../../_images/grasp_generator_demo.png>)

### 4) 그립 필터[](<moveit_grasps_tutorial.md#grasp-filter> "Link to this heading")

그립 필터링을 시연하려면:
    
    
    roslaunch moveit_grasps grasp_filter_demo.launch
    

필터링된 경우, 색상은 다음을 나타냅니다:

  * 빨간색 - IK로 필터링된 그립

  * 핑크색 - 충돌로 필터링된 그립

  * 마젠타색 - 절단 평면으로 필터링된 그립

  * 노란색 - 방향으로 필터링된 그립

  * 파란색 - IK로 사전 그립 필터링됨

  * 시안색 - 충돌로 사전 그립 필터링됨

  * 초록색 - 유효함





### 5) 흡착 그립 파이프라인[](<moveit_grasps_tutorial.md#suction-grasp-pipeline> "Link to this heading")

흡착 그립퍼를 사용할 때 파이프라인을 시연하려면 다음을 실행하세요:
    
    
    roslaunch moveit_grasps suction_grasp_pipeline_demo.launch
    

## 개념적 개요[](<moveit_grasps_tutorial.md#conceptual-overview> "Link to this heading")

MoveIt Grasps은 세 가지 주요 구성 요소로 기반됩니다:

>   * _그립 생성기_ 는 엔드 이펙터 키네마틱과 물체 형태를 사용하여 그립 포즈를 샘플링하고 기하학적 점수 함수를 사용해 최적화합니다.
> 
>   * _그립 필터_ 는 IK 솔루션을 검색하여 그립 후보의 가능성을 검증합니다.
> 
>   * _그립 플래너_ 는 접근, 리프트 및 후퇴 카르테시안 경로를 계산하여 완전한 그립 동작을 구성합니다.
> 
> 


참고: 이상적으로는 _그립 플래너_ 가 새로운 _MoveIt 태스크 생성기_ 로 단계적으로 대체될 것입니다.

전체 그립 파이프라인을 실행하려면 세 가지 구성 요소를 순서대로 적용해야 합니다.

또한, _그립 생성기_ 는 다음 구성 요소를 사용합니다:

>   * _그립 스코어러_ 는 문제/응용 프로그램에 대한 알려진 정보를 기반으로 어떤 그립이 유리한지 판단하기 위한 여러 휴리스틱을 지원합니다.
> 
> 


예를 들어, 생성, 필터링 및 그립 동작 계획은 파일 [src/grasp_pipeline_demo.cpp](<https://github.com/moveit/moveit_grasps/blob/melodic-devel/src/demo/grasp_pipeline_demo.cpp>)에서 찾을 수 있습니다. 실행 방법은 아래에 나와 있습니다.

### 로봇에 구애받지 않는 구성[](<moveit_grasps_tutorial.md#robot-agnostic-configuration> "Link to this heading")

MoveIt Grasps은 두 가지 구성 파일을 지정해야 합니다:

  * _ROBOT_grasp_data.yaml_ 은 각 로봇에 맞춤으로 로봇의 엔드 이펙터 기하학을 설명합니다.

  * _moveit_grasps_config.yaml_ 은 _그립 생성기_ , _그립 필터_ 및 _그립 플래너_ 의 동작을 구성합니다. 또한, MoveIt Grasps 사용을 훨씬 쉽게 만드는 많은 선택적 디버깅 및 시각화 옵션을 포함합니다.




이 튜토리얼 외에도, 다음 예시 파일의 주석을 보고 파라미터에 대한 추가 설명을 확인하세요:

**ROBOT_grasp_data.yaml**

정준 예시 엔드 이펙터 구성은 Franka Emika의 Panda를 사용합니다: [config_robot/panda_grasp_data.yaml](<https://github.com/moveit/moveit_grasps/blob/melodic-devel/config_robot/panda_grasp_data.yaml>).

이 파일에서는 흡착 또는 핑거 그립퍼용으로 MoveIt Grasps를 맞춤 설정하는 데 필요한 모든 그립퍼별 파라미터를 찾을 수 있습니다.

_ROBOT_grasp_data.yaml_ 파일 내 파라미터에 대한 그림 설명

  1. 핑거 그립퍼 파라미터


[![../../../_images/finger_gripper_explanation.jpg](../../../_images/finger_gripper_explanation.jpg) ](<../../../_images/finger_gripper_explanation.jpg>)

  2. 흡착 그립퍼 파라미터


[![../../../_images/suction_gripper_explanation.jpg](../../../_images/suction_gripper_explanation.jpg) ](<../../../_images/suction_gripper_explanation.jpg>)

`*` 이 변수들은 _ROBOT_grasp_data.yaml_ 파일에서 직접 구성할 수 있습니다.

`**` 툴 센터 포인트 링크의 이름은 _ROBOT_grasp_data.yaml_ 파일의 _tcp_name_ 변수를 설정하여 구성할 수 있습니다.

**moveit_grasps_config.yaml**

_그립 생성기_ , _그립 필터_ 및 _그립 플래너_ 의 예시 구성 파일은 [config/moveit_grasps_config.yaml](<https://github.com/moveit/moveit_grasps/blob/melodic-devel/config/moveit_grasps_config.yaml>)에서 찾을 수 있습니다.

### 로봇에 구애받지 않는 구성 적용[](<moveit_grasps_tutorial.md#applying-robot-agnostic-configuration> "Link to this heading")

YAML 구성 파일을 적용하려면,grasping 애플리케이션 또는 ROS 노드에서 rosparam으로 로드합니다. 예를 들어, 파일 [launch/grasp_pipeline_demo.launch](<https://github.com/moveit/moveit_grasps/blob/melodic-devel/launch/grasp_pipeline_demo.launch>)의 아래 세그먼트를 참조하세요:
    
    
    <node name="moveit_grasps_demo" pkg="moveit_grasps" type="moveit_grasps_pipeline_demo">
      <param name="ee_group_name" value="hand"/>
      <param name="planning_group_name" value="panda_arm"/>
      <rosparam command="load" file="$(find moveit_grasps)/config_robot/panda_grasp_data.yaml"/>
      <rosparam command="load" file="$(find moveit_grasps)/config/moveit_grasps_config.yaml"/>
    </node>
    

로봇의 계획 그룹과 엔드 이펙터 그룹은 두 YAML 파일 외부에서 파라미터 `ee_group_name` 및 `planning_group_name` 아래에서 외부적으로 지정해야 합니다.

파라미터가 상당히 많기 때문에, 효과를 시각화할 수 있는 다양한 데모 런치 파일이 있습니다. 이 튜토리얼 뒤에 나오는 데모 런치 파일에 구성을 적용할 수 있습니다.

### 추가 구성 노트[](<moveit_grasps_tutorial.md#additional-configuration-notes> "Link to this heading")

**tcp_to_eef_mount_transform**

`tcp_to_eef_mount_transform`은 그립 포즈에 사용되는 툴 센터 포인트에서 엔드 이펙터 마운트 링크까지의 변환을 나타냅니다. 이 파라미터는 코드를 재컴파일하지 않고도 다양한 URDF 엔드 이펙터가 함께 작동할 수 있도록 제공됩니다.

MoveIt에서 구동되는 엔드 이펙터 손가락은 일반적으로 손목 링크 또는 palm 링크인 부모 링크를 항상 가져야 합니다. 이 wrist_link은 물체를 잡을 때 Z-축이 물체를 향하도록 palm이 있어야 합니다. 즉, 검지 손가락이 가리키는 방향입니다.

이 관례는 1955년 John Craig의 "Robotics"에 제시되었습니다. 그러나 많은 URDF가 이 관례를 따르지 않으므로, 이 변환을 사용하여 이를 수정할 수 있습니다.

또한, x축은 잡은 객체를 따라 위쪽으로 가리켜야 합니다. 예를 들어, (맥주) 병을 잡을 때 병의 원형 축을 따라야 합니다.

y축은 하나의 손가락을 향해 가리켜야 합니다.

**선반에서 선반 picking으로 전환**

GraspGenerator의 `setIdealGraspPoseRPY()` 및 `setIdealGraspPose()` 메서드를 사용하여 이상적인 그립 방향을 선택할 수 있습니다.

이러한 메서드는 원하는 방향에 가까운 그립 후보에 점수를 주는 데 사용됩니다.

이 기능은 bin 및 선반 picking과 같은 응용 프로그램에서 유용합니다. bin에서는 물체를 수직 방향으로 맞춘 그립으로 집고, 선반에서는 물체를 수평 방향으로 맞춘 그립으로 집고 싶을 때 유용합니다.

## 테스트된 로봇[](<moveit_grasps_tutorial.md#tested-robots> "Link to this heading")

  * UR5

  * Jaco2

  * Baxter

  * [REEM](<http://wiki.ros.org/Robots/REEM>)

  * Panda



