---
source: https://moveit.picknik.ai/main/doc/how_to_guides/how_to_setup_docker_containers_in_ubuntu.html
---

# Ubuntu에서 MoveIt 2 Docker 컨테이너 설정 방법[](<how_to_setup_docker_containers_in_ubuntu.md#how-to-set-up-moveit-2-docker-containers-in-ubuntu> "링크 이동")

이 가이드는 MoveIt 2 종속성을 갖는 Docker 컨테이너를 빠르게 설정하는 방법을 단계별로 안내합니다. MoveIt을 빠르게 시작하고 실행할 수 있도록 docker-compose 구성 파일을 포함하고 있습니다! 이 가이드는 복잡한 설정 없이 별도의 환경에서 MoveIt을 빠르게 실행하고 작업하려는 사람들을 위해 만들어졌습니다. 이 가이드에서는 ROS2 Rolling 환경을 설정할 것입니다.

## 학습 목표[](<how_to_setup_docker_containers_in_ubuntu.md#learning-objectives> "링크 이동")

  * `docker compose`를 사용하여 MoveIt 2 Docker 컨테이너와 튜토리얼 실행하는 방법




## 요구 사항[](<how_to_setup_docker_containers_in_ubuntu.md#requirements> "링크 이동")

  * Ubuntu 22.04 또는 24.04

  * [Ubuntu용 Docker 설치](<https://docs.docker.com/engine/install/ubuntu/>)

  * [Docker용 NVIDIA 드라이버](<https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#setting-up-nvidia-container-toolkit>)

  * [docker compose (Docker Desktop을 통해 이미 설치되지 않은 경우)](<https://docs.docker.com/compose/install/>)




## 단계[](<how_to_setup_docker_containers_in_ubuntu.md#steps> "링크 이동")

1\. Docker와 docker compose 설치 (요구 사항 섹션의 링크 참조) 및 [Linux Post Install 안내](<https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user>)를 따르세요. 추가 단계를 완료하지 않으면 모든 `docker` 명령 앞에 `sudo`를 붙여야 합니다.

  2. 터미널 세션을 열고 `docker-compose.yml` 다운로드

 
> 
>     wget https://raw.githubusercontent.com/moveit/moveit2_tutorials/main/.docker/docker-compose.yml
>     

  3. 컨테이너 시작 (컴포즈 V1을 사용하는 경우 `docker-compose`에 하이픈을 붙여야 할 수 있음)
         
         DOCKER_IMAGE=main-rolling-tutorial-source docker compose run --rm --name moveit2_container gpu
         

`DOCKER_IMAGE`를 `main-jazzy-tutorial-source` 또는 `humble-humble-tutorial-source` 같은 다른 Docker 이미지 이름으로 대체할 수 있습니다. 이는 `<MoveIt 브랜치 이름>-<ROS 배포판 이름>-tutorial-source` 규칙을 따릅니다.

마찬가지로, NVIDIA GPU 드라이버를 사용하지 않으려는 경우 `gpu` 서비스 이름을 `cpu`로 대체할 수 있으며, `moveit2_container` 대신 다른 이름을 지정하여 컨테이너 이름을 변경할 수 있습니다. `--rm` 인수는 컨테이너를 중지(또는 종료)할 때 컨테이너를 제거합니다. 그렇지 않으면 `docker start moveit2_container`를 사용하여 수정한 컨테이너를 디스크에 보관하고 시작할 수 있습니다.




4\. 이제 Docker 컨테이너 내부의 작업 공간 디렉터리에 있어야 하며, [Planning Around Objects](<../tutorials/planning_around_objects/planning_around_objects.md>) 및 [Pick and Place with MoveIt Task Constructor](<../tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.md>) 튜토리얼이 완료된 상태입니다. `ros2 launch moveit2_tutorials demo.launch.py` 같은 실행 명령을 시도해 보세요.

> 다른 터미널을 통해 컨테이너에 진입하려면 다음을 사용하세요:
>
>>
>> 
>>     docker exec -it moveit2_container /bin/bash
>>     

## 추가 읽기[](<how_to_setup_docker_containers_in_ubuntu.md#further-reading> "링크 이동")

  * MoveIt과 관련된 Docker 모범 사례에 대한 자세한 내용은 [이 블로그 글](<https://picknik.ai/ros/robotics/docker/2021/07/20/Vatan-Aksoy-Tezer-Docker.html>)을 참조하세요. Vatan Aksoy Tezer와 Brennand Pierce가 작성했습니다.

  * `rolling`, `jazzy`, `humble`용 태그가 지정된 이미지가 MoveIt 2 Docker 이미지를 기반으로 빌드되어 [여기](<https://hub.docker.com/r/moveit/moveit2/tags>)에 있습니다.

  * MoveIt 2 Docker 컨테이너용 더 많은 태그가 지정된 이미지를 [여기](<https://hub.docker.com/r/moveit/moveit2/tags>)에서 찾을 수 있습니다. 태그된 이미지는 ROS 2 버전 출시와 일치합니다. 컨테이너의 `release` 버전은 바이너리를 통해 MoveIt 2가 설치된 환경을 제공합니다. `source` 버전의 Docker 이미지는 소스에서 MoveIt 2를 빌드합니다. 위의 링크에서 태그 이름(예: `main-rolling-tutorial-source`)으로 `DOCKER_IMAGE` 환경 변수를 대체하여 이러한 이미지를 사용할 수 있지만, 대신 [이 docker-compose.yml](<https://raw.githubusercontent.com/moveit/moveit2_tutorials/main/_scripts/docker-compose.yml>)을 사용해야 합니다(단순히 다른 위치로 복사하고 거기서 `docker compose` 명령을 실행하면 됨).



