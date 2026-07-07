---
source: https://moveit.picknik.ai/main/doc/how_to_guides/pick_ik/pick_ik_tutorial.html
---

# pick_ik 역운동학 솔버[](<pick_ik_tutorial.md#pick-ik-kinematics-solver> "링크를 이 제목으로 연결")

[pick_ik](<https://github.com/PickNikRobotics/pick_ik>)은 PickNik Robotics에서 개발한 MoveIt 2와 호환되는 역운동학(IK) 솔버입니다. 강력하고 사용자 정의 가능한 IK 솔루션을 제공하도록 설계되었으며, 다양한 기능을 제공합니다.

`pick_ik`의 솔버는 [bio_ik](<https://github.com/TAMS-Group/bio_ik>)의 재구현으로, 글로벌 옵티마이저와 로컬 옵티마이저를 통합합니다. 글로벌 옵티마이저는 진화 알고리즘을 활용해 솔루션 공간 내에서 대안을 탐색하고 전역 최적값을 찾습니다. 글로벌 옵티마이저가 얻어낸 결과를 기반으로, 로컬 옵티마이저는 경사 하강법을 적용해 솔루션을 반복적으로 개선합니다. 글로벌 옵티마이저가 제공하는 잠재적 최적해를 입력으로 받아 정확도를 높이고 궁극적으로 가장 최적인 솔루션으로 수렴하도록 개선합니다.

## 시작하기[](<pick_ik_tutorial.md#getting-started> "링크를 이 제목으로 연결")

진행하기 전에 [Getting Started Guide](<../../tutorials/getting_started/getting_started.md>)에 명시된 단계를 완료했는지 확인하세요.

또한, 로봇에 특화된 MoveIt 구성 패키지가 있어야 합니다. 이 패키지는 [MoveIt Setup Assistant](<../../examples/setup_assistant/setup_assistant_tutorial.md>)를 사용해 생성할 수 있습니다.

## 설치[](<pick_ik_tutorial.md#installation> "링크를 이 제목으로 연결")

### 바이너리에서 설치[](<pick_ik_tutorial.md#from-binaries> "링크를 이 제목으로 연결")

ROS 2 설치가 소스되었는지 확인하고 다음 명령을 실행하세요.
    
    
    sudo apt install ros-$ROS_DISTRO-pick-ik
    

### 소스에서 설치[](<pick_ik_tutorial.md#from-source> "링크를 이 제목으로 연결")

colcon 작업 공간을 생성합니다.
    
    
    export COLCON_WS=~/ws_moveit2/
    mkdir -p $COLCON_WS/src
    

작업 공간의 src 디렉터리에 이 저장소를 클론합니다.
    
    
    cd $COLCON_WS/src
    git clone -b main https://github.com/PickNikRobotics/pick_ik.git
    

colcon 믹스인을 설정합니다.
    
    
    sudo apt install python3-colcon-common-extensions
    sudo apt install python3-colcon-mixin
    colcon mixin add default https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml
    colcon mixin update default
    

작업 공간을 빌드합니다.
    
    
    cd /path/to/your/workspace
    colcon build --mixin release
    

## 사용법[](<pick_ik_tutorial.md#usage> "링크를 이 제목으로 연결")

### pick_ik을 Kinematics 플러그인으로 사용하기[](<pick_ik_tutorial.md#using-pick-ik-as-a-kinematics-plugin> "링크를 이 제목으로 연결")

[MoveIt Setup Assistant](<../../examples/setup_assistant/setup_assistant_tutorial.md>)를 사용해 로봇을 MoveIt과 함께 사용하기 위한 구성 파일을 생성하거나, 로봇의 config 디렉터리에 있는 `kinematics.yaml` 파일을 편집해 pick_ik을 IK 솔버로 사용할 수 있습니다.
    
    
    panda_arm:
        kinematics_solver: pick_ik/PickIkPlugin
        kinematics_solver_timeout: 0.05
        kinematics_solver_attempts: 3
        mode: global
        position_scale: 1.0
        rotation_scale: 0.5
        position_threshold: 0.001
        orientation_threshold: 0.01
        cost_threshold: 0.001
        minimal_displacement_weight: 0.0
        gd_step_size: 0.0001
    

참고

`pick_ik`을 설치한 후 다음 명령을 실행해 사전 구성된 데모를 실행할 수도 있습니다.
    
    
    ros2 launch moveit2_tutorials demo_pick_ik.launch.py
    

이 명령은 [MoveIt Quickstart in RViz](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>) 튜토리얼의 데모와 유사하게 실행됩니다. 다만 이 데모는 구체적으로 `moveit2_tutorials/doc/pick_ik/config` 디렉터리에 위치한 robot kinematics 구성 파일 `kinematics_pick_ik.yaml`을 사용합니다 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/pick_ik/config/kinematics_pick_ik.yaml>).

### 매개변수 설명[](<pick_ik_tutorial.md#parameter-description> "링크를 이 제목으로 연결")

매개변수의 전체 목록은 [parameters YAML 파일](<https://github.com/PickNikRobotics/pick_ik/blob/main/src/pick_ik_parameters.yaml>)을 참조하세요.

시작하기에 유용한 주요 매개변수는 다음과 같습니다:

  * `mode`: `local`을 선택하면 이 솔버는 오직 로컬 경사 하강만 수행하고, `global`을 선택하면 진화 알고리즘도 활성화합니다. 글로벌 솔버를 사용하면 성능은 낮아지지만, 로컬 최소값에서 벗어나기 어려운 경우 도움이 될 수 있습니다. 상대 이동 / Cartesian 보간 / 엔드포인트 조깅 같은 경우에는 `local`을, 초기 조건이 멀리 떨어진 목표를 해결해야 할 경우에는 `global`을 사용하는 것을 권장합니다.

  * `memetic_<property>`: `global` 솔버를 사용할 때만 적용되는 속성들입니다. 그 중 핵심은 `memetic_num_threads`로, 여러 스레드에서 진화 알고리즘을 실행할 수 있도록 활성화했습니다.

  * `position_threshold` / `orientation_threshold`: 포즈 차이가 각각 미터와 라디안 단위로 이 임계값보다 작을 때만 최적화가 성공으로 간주됩니다. 예를 들어 `position_threshold`가 0.001이면 1 mm 정확도를 의미하고, `orientation_threshold`가 0.01이면 0.01 라디안 정확도를 의미합니다.

  * `cost_threshold`: 이 솔버는 목표 pose와의 거리, 초기 추측과의 관절 이동량, 그리고 사용자가 추가할 수 있는 맞춤 비용 함수를 기반으로 비용 함수를 구성합니다. 최적화는 비용이 `cost_threshold`보다 작을 때만 성공으로 간주됩니다. 참고: 맞춤 비용 함수를 추가하는 경우, 이 임계값을 상대적으로 높게 설정하고 대신 `position_threshold`와 `orientation_threshold`를 판정 기준으로 사용하는 것이 좋습니다. 이 비용 임계값은 보다 일반적인 지침 역할을 합니다.

  * `approximate_solution_position_threshold` / `approximate_solution_orientation_threshold`: 엔드포인트 서보 같은 근사 IK 해를 사용하는 애플리케이션에서, `pick_ik`이 목표 프레임에서 크게 벗어난 해를 반환할 수 있어 해결책의 갑작스러운 변화가 발생할 수 있습니다. 이를 방지하기 위해 이 매개변수들은 최대 평행 이동 및 회전 변위를 정의합니다. 대부분의 애플리케이션에서는 몇 센티미터와 몇 도 정도 수준으로 설정하는 것을 권장합니다.

  * `position_scale`: 회전 전용 IK을 원한다면これを 0.0으로 설정하세요. 맞춤 `IKCostFn`(당신의 `setFromIK()` 호출에서 제공)을 해결하고 싶다면 `position_scale`과 `rotation_scale` 모두를 0.0으로 설정하세요. 기타 다른 값을 사용하여 위치 목표에 가중치를 줄 수도 있습니다; 이것은 비용 함수의 일부입니다. 참고: `position_scale = 0.0`을 사용할 경우 `position_threshold`을 사용하는 모든 검사는 무시됩니다.

  * `rotation_scale`: 위치 전용 IK을 원한다면これを 0.0으로 설정하세요. 위치와 방향을 동등하게 다뤄야 한다면これを 1.0으로 설정하세요. 중간 값도 사용할 수 있습니다; 이것은 비용 함수의 일부입니다. 참고: `rotation_scale = 0.0`을 사용할 경우 `orientation_threshold`을 사용하는 모든 검사는 무시됩니다.

  * `minimal_displacement_weight`: 이는 초기 추정치와 솔루션 사이의 관절 각도 차이를 확인하는 표준 비용 함수 중 하나입니다. 멀리 떨어진 목표를 해결해야 할 경우,これを 0으로 두는 것이 좋습니다. 그렇지 않으면 비용 함수가 이유 없이 증가할 수 있습니다. 경로에 따라 Cartesian 보간이나 엔드포인트 조깅을 수행하는 서보와 같은 경우에는 0.001과 같은 작은 비영 값을 설정하는 것이 좋습니다.

  

이 솔버는 RViz에서 실시간으로 테스트할 수 있습니다. 이 플러그인은 [generate_parameter_library](<https://github.com/PickNikRobotics/generate_parameter_library>) 패키지를 사용하여 매번 솔브 시 매개변수 변에 응답하기 때문입니다. 따라서 ROS 2 명령줄 인터페이스를 사용하여 값을 실시간으로 변경할 수 있습니다. 예를 들어,
    
    
    ros2 param set /rviz2 robot_description_kinematics.panda_arm.mode global
    
    ros2 param set /rviz2 robot_description_kinematics.panda_arm.minimal_displacement_weight 0.001
    
