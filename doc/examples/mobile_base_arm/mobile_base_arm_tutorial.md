---
source: https://moveit.picknik.ai/main/doc/examples/mobile_base_arm/mobile_base_arm_tutorial.html
---

# 차동 구동 이동 베이스 및 팔을 위한 계획[](<mobile_base_arm_tutorial.md#planning-for-differential-drive-mobile-base-and-an-arm> "링크: 이 제목으로")

이 튜토리얼에서는 차동 구동 베이스를 갖춘 모바일 매니퓰레이터를 구성하여 MoveIt을 사용해 베이스 및 기타 자유도의 조정된 움직임을 계획하는 방법을 보여줍니다. 베이스만 계획하기 위해 MoveIt을 사용할 수 있지만, 이는 권장되지 않습니다. 순수 네비게이션에는 Nav2를 사용하세요. 이 튜토리얼은 Hello Robot의 Stretch 플랫폼을 시연 목적으로 사용하지만, 차동 구동 베이스를 갖춘 모든 모바일 매니퓰레이터에 동일한 접근 방식을 적용할 수 있습니다.

[![../../../_images/intro.png](../../../_images/intro.png) ](<../../../_images/intro.png>)

## 시작하기[](<mobile_base_arm_tutorial.md#getting-started> "링크: 이 제목으로")

아직 수행하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 설치[](<mobile_base_arm_tutorial.md#installation> "링크: 이 제목으로")

의존성을 설치합니다:
    
    
    cd ~/ws_moveit/src
    wget https://raw.githubusercontent.com/PickNikRobotics/stretch_ros/ros2/stretch_ros.repos
    vcs import < stretch_ros.repos
    rosdep install -r --from-paths . --ignore-src --rosdistro rolling -y
    

콜콘 워크스페이스를 빌드합니다:
    
    
    cd ~/ws_moveit
    colcon build --event-handlers desktop_notification- status- --cmake-args -DCMAKE_BUILD_TYPE=Release
    

콜콘 워크스페이스를 소싱합니다:
    
    
    source ~/ws_moveit/install/setup.bash
    

## 이동 베이스 및 팔을 위한 IK 솔버 설정[](<mobile_base_arm_tutorial.md#setting-up-ik-solver-for-mobile-base-and-arm> "링크: 이 제목으로")

키네마틱 플러그인을 설정하기 위해서는 두 개의 조인트 모델 그룹으로 구성된 조인트 모델 그룹이 필요합니다. 하나는 매니퓰레이터용이고, 다른 하나는 이동 베이스용으로, 평면 타입을 가진 단일 조인트만 포함하므로 `*.srdf` 파일에는 다음과 같이 있어야 합니다:
    
    
    <group name="manipulator">
      ...
    </group>
    <group name="mobile_base">
      <joint name="planar_joint" /> <!-- planar_joint은 평면 타입이어야 함 -->
    </group>
    <group name="mobile_base_manipulator">
      <group name="manipulator" />
      <group name="mobile_base" />
    </group>
    

`kinematics.yaml` 파일에서 `mobile_base_manipulator` 그룹은 `stretch_kinematics_plugin/StretchKinematicsPlugin`을 키네마틱 솔버로 가져야 합니다
    
    
    mobile_base_manipulator:
      kinematics_solver: stretch_kinematics_plugin/StretchKinematicsPlugin
      kinematics_solver_search_resolution: 0.005
      kinematics_solver_timeout: 0.1
    

스트레치 로봇에 어떻게 설정되어 있는지 확인하려면 [stretch_description.srdf](<https://github.com/PickNikRobotics/stretch_ros/blob/ros2/stretch_moveit_config/config/stretch_description.srdf#L29-L35>) 및 [kinematics.yaml](<https://github.com/PickNikRobotics/stretch_ros/blob/ros2/stretch_moveit_config/config/kinematics.yaml#L5-L8>)을 참조하세요.

소스 코드를 보려면 [stretch_kinematics_plugin](<https://github.com/PickNikRobotics/stretch_moveit_plugins/tree/main/stretch_kinematics_plugin>)를 살펴보세요.

## 베이스용 키네마틱 모델 설정[](<mobile_base_arm_tutorial.md#setting-up-the-kinematics-model-for-the-base> "링크: 이 제목으로")

차동 구동 베이스에 대한 계획을 생성하려면 두 개의 조인트 속성을 설정해야 합니다

### motion_model[](<mobile_base_arm_tutorial.md#motion-model> "링크: 이 제목으로")

이것은 평면 조인트 모델을 구성하는 데 사용되며, 두 가지 값을 가질 수 있습니다:

  * holonomic: 조인트는 어떤 방향으로든 이동할 수 있으며, 이는 motion_model 조인트 속성이 지정되지 않은 경우의 기본값입니다

  * diff_drive: 조인트는 차동 구동 제약을 갖게 되며(측면 이동 불가)



    
    
    <joint_property joint_name="planar_joint_name" property_name="motion_model" value="diff_drive" />
    

### min_translational_distance[](<mobile_base_arm_tutorial.md#min-translational-distance> "링크: 이 제목으로")

두 상태 사이의 거리가 `min_translational_distance`보다 작으면 움직임은 순수 회전이 되며, 기본값은 `1e-5`입니다. 자세한 내용은 [computeTurnDriveTurnGeometry](<https://github.com/moveit/moveit2/blob/main/moveit_core/robot_model/src/planar_joint_model.cpp#L149>)를 참조하여 왜これが 필요한지 확인하세요
    
    
    <joint_property joint_name="planar_joint_name" property_name="min_translational_distance" value="0.01" />
    

### angular_distance_weight[](<mobile_base_arm_tutorial.md#angular-distance-weight> "링크: 이 제목으로")

차동 구동 또는홀로노믹 평면 조인트 및 떠 있는 조인트에 설정할 수 있으며, 기본값은 `1.0`입니다.

이 값은 두 베이스 포즈 `(x0, y0, theta0)`와 `(x1, y1, theta1)` 사이의 거리를 계산할 때 사용되며, 위치와 방향의 거리의 가중 합으로 정의됩니다: `||(x0, y0) - (x1, y1)|| + angular_distance_weight * |theta0 - theta1|`.
    
    
    <joint_property joint_name="planar_joint_name" property_name="angular_distance_weight" value="0.5" />
    

## 코드 실행[](<mobile_base_arm_tutorial.md#running-the-code> "링크: 이 제목으로")

쉘을 열고 RViz를 시작하여 모든 것이 로드될 때까지 기다립니다:
    
    
    ros2 launch stretch_moveit_config demo.launch.py use_fake_controller:=True
    

차동 구동 베이스 및 팔을 위한 계획  충돌 객체를 계획 장면에 추가한 후 계획 

## 런치 파일[](<mobile_base_arm_tutorial.md#the-launch-file> "링크: 이 제목으로")

전체 런치 파일은 GitHub의 [여기](<https://github.com/PickNikRobotics/stretch_ros/blob/ros2/stretch_moveit_config/launch/demo.launch.py>)에 있습니다.
