---
source: https://moveit.picknik.ai/main/doc/tutorials/getting_started/getting_started.html
---

# 시작하기[](<getting_started.md#getting-started> "Link to this heading")

여기서 튜토리얼을 원활하게 실행하기 위한 환경을 설정할 것입니다. 이 과정은 colcon 워크스페이스를 생성하고, MoveIt의 최신 소스 코드를 다운로드하여 모두 소스에서 빌드함으로써 최신 수정 사항과 개선 사항을 적용하도록 보장합니다.

MoveIt의 모든 소스 코드를 빌드하는 데는 CPU 속도와 사용 가능한 RAM에 따라 20~30분이 소요될 수 있습니다. 성능이 낮은 시스템을 사용하거나 더 빠르게 시작하고 싶다면 [Docker 가이드](<../../how_to_guides/how_to_setup_docker_containers_in_ubuntu.md>)를 참고하세요.

## ROS 2 및 colcon 설치[](<getting_started.md#install-ros-2-and-colcon> "Link to this heading")

MoveIt 2는 여러 버전의 ROS 2를 지원합니다. 원하는 버전을 설치하세요. 주로 Ubuntu 22.04 또는 24.04에 설치된 ROS 2를 지원하지만, 아래 지침에 작은 변경을 적용하면 다른 방법과 플랫폼에서도 작동할 수 있습니다. 시작 단계라면 Ubuntu 24.04에서 최신 안정 버전인 ROS 2 Jazzy를 사용하는 것이 가장 원활한 경험을 제공합니다.

  * [Rolling Ridley](<https://docs.ros.org/en/rolling/Installation.html>) \- Rolling Development Release

  * [Jazzy Jalisco](<https://docs.ros.org/en/jazzy/Installation.html>) \- 최신 LTS 릴리스 - 2024년 5월

  * [Humble Hawksbill](<https://docs.ros.org/en/humble/Installation.html>) \- 지원되는 LTS 릴리스 - 2022년 5월




ROS 2 설치 튜토리얼을 따라가는 중에 단계를 놓치기 쉽습니다. 다음 단계에서 오류가 발생하면 ROS 2를 올바르게 설치했는지 다시 확인하는 것이 좋은 시작점입니다. 사용자들이 자주 esque는 단계 중 하나는 ROS 2 설치 자체를 소스싱하는 것입니다. 설치한 ROS 2 버전을 소스싱하는 것을 잊지 마세요.
    
    
    source /opt/ros/jazzy/setup.bash
    

참고

ROS 1의 setup 스크립트와 달리, ROS 2에서는 setup 스크립트가 현재 사용 중인 ROS 버전을 자동으로 변경하려고 하지 않습니다. 이는 이전에 다른 버전의 ROS를 소스싱했거나 `.bashrc` 파일에 포함되어 있는 경우, 빌드 단계에서 오류가 발생할 수 있음을 의미합니다. 이를 해결하려면 `.bashrc`에서 소스싱하는 내용을 변경하고 새 터미널을 시작하세요.

시스템 의존성을 설치하기 위해 [rosdep](<http://wiki.ros.org/rosdep>)을 설치하세요 :
    
    
    sudo apt install python3-rosdep
    

ROS 2를 설치한 후에는 가장 최신 패키지가 설치되어 있는지 확인하세요 :
    
    
    sudo rosdep init
    rosdep update
    sudo apt update
    sudo apt dist-upgrade
    

[Colcon](<https://docs.ros.org/en/rolling/Tutorials/Colcon-Tutorial.html#install-colcon>)을 설치하세요. 이는 ROS 2 빌드 시스템이며 [mixin](<https://github.com/colcon/colcon-mixin-repository>)과 함께 사용합니다 :
    
    
    sudo apt install python3-colcon-common-extensions
    sudo apt install python3-colcon-mixin
    colcon mixin add default https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml
    colcon mixin update default
    

[vcstool](<https://index.ros.org/d/python3-vcstool/>)을 설치하세요 :
    
    
    sudo apt install python3-vcstool
    

## Colcon 워크스페이스 생성 및 튜토리얼 다운로드[](<getting_started.md#create-a-colcon-workspace-and-download-tutorials> "Link to this heading")

튜토리얼을 진행하려면 [colcon](<https://docs.ros.org/en/rolling/Tutorials/Colcon-Tutorial.html#install-colcon>) 워크스페이스가 설정되어 있어야 합니다.
    
    
    mkdir -p ~/ws_moveit/src
    

## MoveIt 및 튜토리얼 소스 코드 다운로드[](<getting_started.md#download-source-code-of-moveit-and-the-tutorials> "Link to this heading")

Colcon 워크스페이스로 이동하여 MoveIt 튜토리얼 소스를 클론하세요. 여기서 `<branch>`는 예를 들어 ROS Humble의 경우 `humble`이거나, 튜토리얼의 최신 버전의 경우 `main`이 될 수 있습니다 :
    
    
    cd ~/ws_moveit/src
    git clone -b <branch> https://github.com/moveit/moveit2_tutorials
    

다음으로 MoveIt의 나머지 소스 코드를 다운로드하겠습니다 :
    
    
    vcs import --recursive < moveit2_tutorials/moveit2_tutorials.repos
    

가져오기 명령은 GitHub 인증 정보를 요청할 수 있습니다. 그냥 Enter 키를 여러 번 눌러 진행하세요(“인증 실패” 오류는 무시해도 됩니다).

## Colcon 워크스페이스 빌드[](<getting_started.md#build-your-colcon-workspace> "Link to this heading")

먼저 이전에 설치된 MoveIt 바이너리를 모두 제거하세요 :
    
    
    sudo apt remove ros-$ROS_DISTRO-moveit*
    

다음 단계에서는 워크스페이스에 아직 없는 패키지 의존성을 Debian 패키지로 설치합니다. 이 단계는 MoveIt 및 모든 종속성을 설치하는 단계입니다 :
    
    
    sudo apt update && rosdep install -r --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
    

다음 명령은 Colcon 워크스페이스를 구성합니다 :
    
    
    cd ~/ws_moveit
    colcon build --mixin release
    

이 빌드 명령은 컴퓨터 속도와 사용 가능한 RAM에 따라 오래 걸릴 수 있습니다(32GB RAM을 권장합니다).

경고

이 명령으로 빌드되는 일부 패키지는 최대 16GB의 RAM이 필요할 수 있습니다. 기본적으로 `colcon`은 가능한 한 많은 패키지를 동시에 빌드하려고 합니다. 컴퓨터 메모리가 부족하거나 빌드가 일반적으로 완료되지 않는 경우, 위에 있는 `colcon` 명령에 `--executor sequential`을 추가하여 한 번에 하나의 패키지만 빌드하도록 시도해 보거나, `--parallel-workers <X>`을 사용하여 동시에 빌드하는 패키지 수를 제한할 수 있습니다. 더욱 제한된 기기를 사용 중이라면 `MAKEFLAGS="-j4 -l1" colcon build --executor sequential`을 시도해 볼 수 있습니다.

모든 것이 잘 진행되면 “Summary: X packages finished” 메시지를 볼 수 있을 것입니다. 여기서 X는 예를 들어 50일 수 있습니다. 문제가 발생하면 [ROS 설치](<https://docs.ros.org/en/rolling/Installation.html>)를 다시 확인해 보세요.

## Colcon 워크스페이스 설정[](<getting_started.md#setup-your-colcon-workspace> "Link to this heading")

Colcon 워크스페이스를 소스싱하세요 :
    
    
    source ~/ws_moveit/install/setup.bash
    

선택 사항: 이전 명령을 `.bashrc`에 추가하세요 :
    
    
    echo 'source ~/ws_moveit/install/setup.bash' >> ~/.bashrc
    

참고

`setup.bash`를 `~/.bashrc`에 자동으로 소스싱하는 것은 필수가 아니며, 여러 개의 Colcon 워크스페이스를 동시에 사용하는 고급 사용자들은 종종 이를 생략합니다. 하지만 간단함을 위해 이를 권장합니다.

## 다음 단계[](<getting_started.md#next-step> "Link to this heading")

잘 하셨습니다! 다음으로, [RViz의 인터랙티브 모션 플래닝 플러그인을 사용해 로봇 시각화하기](<../quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)를 진행합니다.
