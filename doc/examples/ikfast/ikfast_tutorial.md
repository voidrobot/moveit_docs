---
source: https://moveit.picknik.ai/main/doc/examples/ikfast/ikfast_tutorial.html
---

# IKFast Kinematics 솔버[](<ikfast_tutorial.md#ikfast-kinematics-solver> "이 제목으로 링크")

[![../../../_images/openrave_panda.png](../../../_images/openrave_panda.png) ](<../../../_images/openrave_panda.png>)

이 섹션에서는 MoveIt용 IKFast 플러그인을 구성하는 방법을 단계별로 안내합니다.

## IKFast란?[](<ikfast_tutorial.md#what-is-ikfast> "이 제목으로 링크")

IKFast, Robot Kinematics Compiler은 Rosen Diankov의 [OpenRAVE](<http://openrave.org>) 모션 계획 소프트웨어 내에서 제공되는 강력한 역 kinematics 솔버입니다. IKFast는 분석적 해를 허용하는 공통 패턴을 찾기 위해 복잡한 kinematic 체인을 자동으로 분석하고, 이러한 해를 찾는 C++ 코드를 생성합니다. 결과적으로, IKFast는 최근 프로세서에서 몇 마이크로초 내에 찾을 수 있는 극도로 안정적인 솔루션을 제공합니다.

## MoveIt IKFast[](<ikfast_tutorial.md#moveit-ikfast> "이 제목으로 링크")

MoveIt은 OpenRAVE에서 생성된 cpp 파일을 사용하여 MoveIt용 IKFast kinematics 플러그인을 생성하는 도구를 제공합니다. 이 튜토리얼에서는 로봇을 설정하여 IKFast의 힘을 활용하는 단계를 단계별로 안내합니다. MoveIt IKFast는 ROS Melodic에서 6DOF 및 7DOF 로봇 팔 조작기로 테스트되었습니다. 이론적으로는 작동하지만, 현재 MoveIt IKFast는 7DOF 이상의 팔을 지원하지 않습니다.

## 시작하기[](<ikfast_tutorial.md#getting-started> "이 제목으로 링크")

이미 하지 않았다면, [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

[Setup Assistant](<../setup_assistant/setup_assistant_tutorial.md>)를 사용하여 생성된 로봇용 MoveIt 구성 패키지가 있어야 합니다.

OpenRAVE는 MoveIt 자체만큼 복잡한 계획 프레임워크이며 설치가 까다로울 수 있습니다. 특히 공개 문서가 더 이상 유지되지 않기 때문입니다. 다행히도 personalrobotics에서 Ubuntu 14.04 기반의 [docker 이미지](<https://hub.docker.com/r/personalrobotics/ros-openrave>)를 제공하며, 여기에는 OpenRAVE 0.9.0과 ROS Indigo가 설치되어 있어 한 번 솔버 코드를 생성하는 데 사용할 수 있습니다.

이 튜토리얼에 제공된 명령은 자동으로 이 Docker 이미지를 다운로드하고 시작하므로 현재는 추가 단계가 필요하지 않습니다.

## IKFast MoveIt 플러그인 생성[](<ikfast_tutorial.md#creating-the-ikfast-moveit-plugin> "이 제목으로 링크")

복사 및 붙여넣기를 용이하게 하기 위해 로봇 이름을 환경 변수로 정의하는 것을 권장합니다:
    
    
    export MYROBOT_NAME="panda_arm"
    

OpenRAVE는 URDF 대신 Collada를 사용하여 로봇을 설명합니다. 로봇의 URDF를 Collada로 자동 변환하려면 .urdf 파일을 제공해야 합니다. .urdf 파일이 [xacro](<http://wiki.ros.org/xacro/>) 파일에서 생성된 경우, 다음 명령을 사용하여 URDF를 생성할 수 있습니다:
    
    
    ros2 run xacro xacro -o $MYROBOT_NAME.urdf $MYROBOT_NAME.urdf.xacro
    

### IK 유형 선택[](<ikfast_tutorial.md#select-ik-type> "이 제목으로 링크")

해결하고 싶은 IK 유형을 선택해야 합니다. 자세한 내용은 [이 페이지](<http://openrave.org/docs/latest_stable/openravepy/ikfast/#ik-types>)를 참조하세요. 가장 일반적인 IK 유형은 _transform6d_입니다.

### 계획 그룹 선택[](<ikfast_tutorial.md#choose-planning-group> "이 제목으로 링크")

로봇에 하나 이상의 팔 또는 "계획 그룹"이 있고 IKFast 솔버를 생성하려면 각 그룹에 대해 다음 프로세스를 반복해야 합니다. 다음 지침에서는 하나의 `<planning_group_name>`을 선택했다고 가정합니다. 또한, 해결할 체인의 베이스 링크와 엔드 이펙터 링크의 이름을 알아야 합니다.

### IKFast MoveIt 플러그인 생성[](<ikfast_tutorial.md#generate-ikfast-moveit-plugin> "이 제목으로 링크")

IKFast MoveIt 플러그인을 생성하려면 다음 명령을 실행하세요:
    
    
    ros2 run moveit_kinematics auto_create_ikfast_moveit_plugin.sh --iktype Transform6D $MYROBOT_NAME.urdf <planning_group_name> <base_link> <eef_link>
    

이 과정의 속도와 성공은 로봇의 복잡성에 따라 달라집니다. 베이스 또는 손목에서 3개의 축이 교차하는 일반적인 6DOF 조작기는 솔버 코드를 생성하는 데 몇 분만 걸립니다. 생성 절차의詳細한 설명 및 프로세스 추가 조정에 대해서는 [생성 과정 조정](<ikfast_tutorial.md#tweaking-the-creation-process>)을 참조하세요.

위 명령은 현재 폴더에 `$MYROBOT_NAME_<planning_group_name>_ikfast_plugin`이라는 새로운 ROS 패키지를 생성합니다. 따라서 새로운 패키지가 감지되도록 워크스페이스를 다시 빌드해야 합니다:
    
    
    colcon build
    

## 사용법[](<ikfast_tutorial.md#usage> "이 제목으로 링크")

IKFast 플러그인은 성능이 크게 향상된 기본 KDL IK 솔버 대신 드롭인 대체품으로 사용할 수 있습니다. MoveIt 구성 파일은 생성 스크립트에 의해 자동으로 편집되어야 하지만, 일부 경우에는 이 작업이 실패할 수 있습니다.在这种情况下, 로봇의 kinematics.yaml 파일의 _kinematics_solver_ 매개변수를 사용하여 KDL과 IKFast 솔버 간에 전환할 수 있습니다:

다음 부분을 편집하세요:
    
    
    <planning_group>:
      kinematics_solver: <myrobot_name>_<planning_group>_ikfast_plugin/IKFastKinematicsPlugin
    

### 플러그인 테스트[](<ikfast_tutorial.md#test-the-plugin> "이 제목으로 링크")

MoveIt RViz Motion Planning 플러그인을 사용하고 인터랙티브 마커를 활용하여 올바른 IK 해가 발견되는지 확인하세요.

## 플러그인 업데이트[](<ikfast_tutorial.md#updating-the-plugin> "이 제목으로 링크")

MoveIt 또는 IKFast에 향후 변경 사항이 발생하면 스크립트를 사용하여 이 플러그인을 다시 생성해야 할 수 있습니다. 이를 용이하게 하기 위해, IKFast MoveIt 패키지의 루트에 _update_ikfast_plugin.sh_이라는 bash 스크립트가 자동으로 생성되었습니다. 이 스크립트는 OpenRAVE에서 생성된 .cpp 솔버 파일로부터 플러그인을 다시 생성합니다.

## 생성 과정 조정[](<ikfast_tutorial.md#tweaking-the-creation-process> "이 제목으로 링크")

IKFast MoveIt 플러그인 생성 과정은 생성 스크립트에 의해 순차적으로 수행되는 여러 단계로 구성됩니다:

  1. [personalrobotics](<https://hub.docker.com/r/personalrobotics/ros-openrave>)가 제공하는 도커 이미지 다운로드

  2. OpenRAVE에 필요한 Collada 형식으로 ROS URDF 파일 변환:
         
         ros2 run collada_urdf urdf_to_collada $MYROBOT_NAME.urdf $MYROBOT_NAME.dae
         

가끔 URDF 파일을 Collada로 변환할 때 부동 소수점 문제가 발생하여 OpenRAVE가 IK 해를 찾는 것을 방해할 수 있습니다. 유틸리티 스크립트를 사용하여 .dae 파일의 모든 숫자를 n 소수점 자리로 쉽게 반올림할 수 있습니다. 경험상 5 소수점 자리를 권장하지만, OpenRAVE ikfast 생성기가 해를 찾는 데 너무 오래 걸리는 경우(예: 1시간 이상), 정확도를 낮추는 것이 도움이 될 수 있습니다. 예를 들어:
         
         ros2 run moveit_kinematics round_collada_numbers.py $MYROBOT_NAME.dae $MYROBOT_NAME.rounded.dae 5
         

  3. OpenRAVE IKFast 도구를 실행하여 C++ 솔버 코드 생성

  4. 생성된 솔버를 감싸는 MoveIt IKFast 플러그인 패키지 생성




`auto_create_ikfast_moveit_plugin.sh` 스크립트는 입력 파일의 파일 확장자를 평가하여 실행할 단계를 결정합니다. `.dae` 파일의 정확도를 조정한 후와 같은 중간의 어느 단계에서든 스크립트를 다시 실행하려면, 이전 단계의 해당 출력 파일(`.dae` 또는 `.cpp`)을 초기 `.urdf` 파일 대신 입력으로 제공하기만 하면 됩니다.
