---
source: https://moveit.picknik.ai/main/doc/how_to_contribute/how_to_contribute_to_site.html
---

# 이 사이트에 기여하는 방법[](<how_to_contribute_to_site.md#how-to-contribute-to-this-site> "Link to this heading")

이 사이트에 변경 사항을 성공적으로 제출하기 위해 알아야 할 사항을 설명합니다.

## 학습 목표[](<how_to_contribute_to_site.md#learning-objectives> "Link to this heading")

  * 로컬에서 이 웹사이트를 빌드하는 방법.

  * 깨진 링크를 확인하는 방법.

  * 맞춤법과 포맷을 확인하는 방법.

  * 코드 변경을 위해 로컬에서 CI를 실행하는 방법.




## 요구 사항[](<how_to_contribute_to_site.md#requirements> "Link to this heading")

  * Ubuntu 20.04

  * ROS 2 Galactic

  * Docker

  * [moveit2_tutorials 저장소](<https://github.com/moveit/moveit2_tutorials>)의 사본이 있는 colcon 워크스페이스 (이미 가지고 있지 않은 경우, [Getting Started](<../tutorials/getting_started/getting_started.md>) 튜토리얼이 이를 생성하는 과정을 안내합니다).




## 단계[](<how_to_contribute_to_site.md#steps> "Link to this heading")

  1. 로컬에서 웹사이트 빌드 및 보기




> 먼저 `cd` 명령으로 moveit2_tutorials 저장소의 루트 디렉터리로 이동하세요 (Getting Started [튜토리얼](<../tutorials/getting_started/getting_started.md>)을 따랐다면, 이는 `~/ws_moveit/src/moveit2_tutorials`입니다). 해당 디렉터리에서 다음 명령을 실행합니다:
>     
>     
>     make html
>     # 자동으로 웹사이트를 새로 만든 변경 사항에 따라 재빌드하려면 다음 줄을 실행하세요
>     while inotifywait -re modify,move,create,delete .; do
>       make html
>     done
>     
> 
> 그런 다음 웹 브라우저에서 로컬 사이트를 열 수 있습니다: `./build/html/index.html`. 예를 들어, 기본 브라우저에서 로컬 사이트를 열려면 다음 명령을 실행하세요:
>     
>     
>     xdg-open ./build/html/index.html
>     

  2. 깨진 링크 테스트




> 깨진 링크를 테스트하려면 `htmlproofer` 스크립트를 실행하세요. 이 스크립트를 실행하려면 일부 Python 의존성을 설치해야 할 수 있습니다. `pip`를 사용하여 이러한 의존성을 설치하는 경우, 가상 환경을 생성하는 것이 좋습니다.
>     
>     
>     python3 -m venv .venv
>     source .venv/bin/activate
>     
> 
> 그런 다음 `pip`을 사용하여 필요한 패키지를 설치할 수 있습니다:
>     
>     
>     pip3 install --upgrade --requirement requirements.txt
>     
> 
> 다음 명령으로 `htmlproofer` 스크립트를 실행할 수 있습니다:
>     
>     
>     ./htmlproofer.sh
>     

  3. 포맷터 및 맞춤법 검사기 실행




> 포맷팅 및 맞춤법 검사를 위해 [pre-commit](<https://pre-commit.com/>)을 사용합니다. 다음 명령으로 pip를 통해 설치할 수 있습니다:
>     
>     
>     python3 -m pip install --user pre-commit
>     
> 
> 로컬에서 pre-commit을 실행하여 포맷팅과 맞춤법을 수정하려면:
>     
>     
>     pre-commit run --all
>     

  4. 로컬에서 industrial_ci 실행하여 CI 실행하기




>   * 워크스페이스에 [industrial_ci](<https://github.com/ros-industrial/industrial_ci>)의 사본을 복제합니다.
> 
>   * 워크스페이스를 빌드하고 소스를 설정합니다.
> 
>   * 워크스페이스 디렉터리에서 다음 명령을 실행하여 CI에서 수행되는 것과 동일하게 코드 변경 사항을 테스트합니다:
>         
>         ros2 run industrial_ci rerun_ci src/moveit2_tutorials \
>           DOCKER_IMAGE='moveit/moveit2:rolling-source' \
>           UPSTREAM_WORKSPACE='moveit2_tutorials.repos' \
>           TARGET_CMAKE_ARGS='-DCMAKE_BUILD_TYPE=Release' \
>           CCACHE_DIR="$HOME/.ccache" \
>           CLANG_TIDY='true'
>         
> 
> 


## 추가 읽기[](<how_to_contribute_to_site.md#further-reading> "Link to this heading")

  * [MoveIt 튜토리얼 작성 방법](<how_to_write_tutorials.md>)

  * [MoveIt How-To 가이드 작성 방법](<how_to_write_how_to_guides.md>)

  * [콘텐츠 교차 참조 방법](<how_to_cross_reference.md>)



