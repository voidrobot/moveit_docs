---
source: https://moveit.picknik.ai/main/doc/examples/kinematics_configuration/kinematics_configuration_tutorial.html
---

# 운동학 구성[](<kinematics_configuration_tutorial.md#kinematics-configuration> "Link to this heading")

이 섹션에서는 로봇의 운동학을 구성하는 일부 매개변수를 검토합니다.

## kinematics.yaml 파일[](<kinematics_configuration_tutorial.md#the-kinematics-yaml-file> "Link to this heading")

MoveIt Setup Assistant가 생성한 kinematics.yaml 파일은 MoveIt에 대한 주요 운동학 구성 파일입니다. [panda_moveit_config GitHub 프로젝트](<https://github.com/moveit/panda_moveit_config/blob/melodic-devel/config/kinematics.yaml>)에서 Panda 로봇의 전체 예시 파일을 확인할 수 있습니다:
    
    
    panda_arm:
      kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
      kinematics_solver_search_resolution: 0.005
      kinematics_solver_timeout: 0.05
      kinematics_solver_attempts: 3
    

### 매개변수[](<kinematics_configuration_tutorial.md#parameters> "Link to this heading")

사용 가능한 매개변수 세트는 다음과 같습니다:
    

  * _kinematics_solver_ : 사용할 운동학 솔버 플러그인의 이름입니다. 이 이름이 플러그인 설명 파일에서 지정한 이름과 일치해야 한다는 점에 유의하세요. 예를 들어 `example_kinematics/ExampleKinematicsPlugin`과 같습니다.

  * _kinematics_solver_search_resolution_ : 이 매개변수는 역운동학에서 중복 공간을 탐색할 때 솔버가 사용할 해상도를 지정합니다. 예를 들어 7 DOF 팔의 중복 관절로 지정된 하나의 관절을 사용할 수 있습니다.

  * _kinematics_solver_timeout_ : 역운동학 솔버가 각 내부 반복에 수행할 수 있는 기본 타임아웃(초)을 지정합니다. 일반적인 반복(예: 수치 솔버의 경우)은 시드 상태에서 무작위로 재시작한 후 솔루션 사이클(이 타임아웃이 적용되는 부분)으로 구성됩니다. 솔버는 여러 번 재시작할 수 있으며, 기본 재시작 횟수는 아래의 kinematics_solver_attempts 매개변수에 의해 정의됩니다.

  * _kinematics_solver_attempts_ : 솔버에서 수행할 무작위 재시작 횟수입니다. 각 재시작 후의 솔루션 사이클은 위의 kinematics_solver_timeout 매개변수에 의해 정의된 타임아웃을 갖습니다. 일반적으로 이 타임아웃을 낮게 설정하고 개별 솔루션 사이클에서 빠르게 실패하는 것이 더 나은 접근 방식입니다.




### KDL 운동학 플러그인[](<kinematics_configuration_tutorial.md#the-kdl-kinematics-plugin> "Link to this heading")

KDL 운동학 플러그인은 Orocos KDL 패키지가 제공하는 수치 역운동학 솔버를 래핑합니다.
    

  * 현재 MoveIt에서 기본적으로 사용되는 운동학 플러그인입니다.

  * URDF에 지정된 관절 제한을 준수하며(URDF에 안전 제한이 지정된 경우それを 사용합니다).

  * KDL 운동학 플러그인은 현재 직렬 체인에서만 작동합니다.




### LMA 운동학 플러그인[](<kinematics_configuration_tutorial.md#the-lma-kinematics-plugin> "Link to this heading")

LMA(Levenberg-Marquardt) 운동학 플러그인도 Orocos KDL 패키지가 제공하는 수치 역운동학 솔버를 래핑합니다.
    

  * URDF에 지정된 관절 제한을 준수하며(URDF에 안전 제한이 지정된 경우それを 사용합니다).

  * LMA 운동학 플러그인은 현재 직렬 체인에서만 작동합니다.

  * 사용법: `kinematics_solver: lma_kinematics_plugin/LMAKinematicsPlugin`




### 캐시된 IK 플러그인[](<kinematics_configuration_tutorial.md#the-cached-ik-plugin> "Link to this heading")

캐시된 IK 운동학 플러그인은 IK 솔루션의 영구 캐시를 생성합니다. 이 캐시는 다른 IK 솔버의 속도를 높이기 위해 사용됩니다. IK 솔버에 대한 호출은 캐시에서 유사한 상태를 시드로 사용합니다. 이것이 해결책을 반환하지 못하면, 사용자가 지정한 시드 상태를 사용하여 IK 솔버를 다시 호출합니다. 캐시의 상태와 충분히 다른 새로운 IK 솔루션은 캐시에 추가됩니다. 주기적으로 캐시는 디스크에 저장됩니다.

캐시된 IK 운동학 플러그인을 사용하려면 로봇의 `kinematics.yaml` 파일을 수정해야 합니다. 다음과 같은 줄을:
    
    
    manipulator:
      kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
    

다음과 같이 변경합니다:
    
    
    manipulator:
      kinematics_solver: cached_ik_kinematics_plugin/CachedKDLKinematicsPlugin
      # 캐싱을 위한 선택적 매개변수:
      max_cache_size: 10000
      min_pose_distance: 1
      min_joint_config_distance: 4
    

캐시 크기는 절대 상한(`max_cache_size`)으로 제어하거나, 엔드 이펙터 자세(`min_pose_distance`) 또는 로봇 관절 상태(`min_joint_config_distance`)에 대한 거리 임계값으로 제어할 수 있습니다. 일반적으로 캐시 파일은 현재 작업 디렉터리(보통 `${HOME}/.ros`, `roslaunch`를 실행한 디렉터리가 아님)에 저장되며, 각 로봇별 하위 디렉터리에 저장됩니다. `kinematics_solver`의 가능한 값은 다음과 같습니다:

  * _cached_ik_kinematics_plugin/CachedKDLKinematicsPlugin_ : 기본 KDL IK 솔버용 래퍼입니다.

  * _cached_ik_kinematics_plugin/CachedSrvKinematicsPlugin_ : ROS 서비스 호출을 통해 외부 IK 솔버와 통신하는 솔버용 래퍼입니다.

  * _cached_ik_kinematics_plugin/CachedTRACKinematicsPlugin_ : [TRAC IK 솔버](<https://bitbucket.org/traclabs/trac_ik>)용 래퍼입니다. 이 솔버는 컴파일 시간에 TRAC IK 운동학 플러그인이 감지된 경우에만 사용할 수 있습니다.

  * _cached_ik_kinematics_plugin/CachedUR5KinematicsPlugin_ : UR5 팔용 해석적 IK 솔버용 래퍼입니다(UR3 및 UR10용 유사한 솔버도 존재합니다). 이는 설명용 목적만으로 제공되며, 캐싱은 솔버에 추가 오버헤드를 유발합니다.




자세한 정보는 [캐시된 IK README](<https://github.com/moveit/moveit/blob/master/moveit_kinematics/cached_ik_kinematics_plugin/README.md>)를 참조하세요.

## 위치 전용 IK[](<kinematics_configuration_tutorial.md#position-only-ik> "Link to this heading")

위치 전용 IK는 KDL 운동학 플러그인을 사용하는 경우에만 쉽게 활성화할 수 있습니다. 특정 그룹에 대해 IK를 해결하려는 경우 kinematics.yaml 파일에 다음 줄을 추가하면 됩니다:
    
    
    position_only_ik: True
    
