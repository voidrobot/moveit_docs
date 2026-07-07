---
source: https://moveit.picknik.ai/main/doc/examples/hand_eye_calibration/hand_eye_calibration_tutorial.html
---

# 손-눈 캘리브레이션[](<hand_eye_calibration_tutorial.md#hand-eye-calibration> "이 제목으로 링크")

[MoveIt 캘리브레이션](<http://www.github.com/moveit/moveit_calibration>) 패키지는 손-눈 카메라 캘리브레이션을 수행하기 위한 플러그인 및 그래픽 인터페이스를 제공합니다. 캘리브레이션은 로봇 베이스의 프레임에 강성으로 장착된 카메라(눈-손)와 엔드 이펙터에 장착된 카메라(눈-안에 대해 수행할 수 있습니다. 이 튜토리얼은 눈-안 케이스를 다룹니다.

![../../../_images/hand_eye_calibration_demo.jpg](../../../_images/hand_eye_calibration_demo.jpg)

## 시작하기[](<hand_eye_calibration_tutorial.md#getting-started> "이 제목으로 링크")

대부분의 튜토리얼은 시뮬레이션만으로 진행할 수 있지만, 실제 캘리브레이션을 완료하려면 로봇 암과 카메라가 필요합니다.

아직 완료하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 반드시 완료하세요. 또한 [Setup Assistant 튜토리얼](<../setup_assistant/setup_assistant_tutorial.md>)에 설명된 대로 팔을 MoveIt과 함께 작동하도록 설정해야 합니다.

이 튜토리얼은 또한 이미지와 `sensor_msgs/CameraInfo` 토픽을 게시하고 정확한 내재 캘리브레이션 매개변수와 정확한 좌표 프레임을 갖는 카메라가 필요합니다. 필요할 경우 [camera_calibration](<http://wiki.ros.org/camera_calibration>) 패키지를 사용하여 내재 카메라 캘리브레이션을 수행하세요.

## MoveIt 캘리브레이션 레포지토리 클론 및 빌드[](<hand_eye_calibration_tutorial.md#clone-and-build-the-moveit-calibration-repo> "이 제목으로 링크")

워크스페이스의 `src` 디렉터리에서 MoveIt 캘리브레이션을 클론합니다:
    
    
    git clone git@github.com:moveit/moveit_calibration.git
    

그런 다음, 적절한 종속성이 설치되어 있는지 확인하고 패키지를 빌드합니다:
    
    
    rosdep install -y --from-paths . --ignore-src --rosdistro melodic
    catkin build
    source devel/setup.sh
    

## RViz 실행 및 캘리브레이션 플러그인 로드[](<hand_eye_calibration_tutorial.md#launch-rviz-and-load-calibration-plugin> "이 제목으로 링크")

로봇에 적절한 MoveIt 데모를 실행합니다. 예를 들어, `roslaunch panda_moveit_config demo.launch`를 실행합니다. RViz의 "패널" 메뉴에서 "새 패널 추가"를 선택합니다:

![../../../_images/choose_new_panel.png](../../../_images/choose_new_panel.png)

그런 다음, "HandEyeCalibration" 패널 유형을 선택합니다:

![../../../_images/add_handeye_panel.png](../../../_images/add_handeye_panel.png)

패널이 "대상" 탭이 활성화된 상태로 추가됩니다.

## 대상 생성 및 인쇄[](<hand_eye_calibration_tutorial.md#create-and-print-a-target> "이 제목으로 링크")

이제 시각적 캘리브레이션 대상을 생성합니다. 이 대상은 이미지 데이터에서 쉽게 식별할 수 있는 독특한 패턴을 가지고 있으며, 대상의 크기 측정 값을 제공함으로써 카메라 좌표 프레임에서의 대상의 자세를 추정할 수 있습니다. 손-눈 캘리브레이션을 수행할 때는 대상의 정확한 위치를 알 필요가 없습니다. 대상은 로봇 베이스의 프레임에서 정지해 있다면 5개 이상의 자세 시퀀스로부터 손-눈 캘리브레이션을 추정할 수 있기 때문입니다.

"대상" 탭의 "대상 파라미터" 섹션에서 기본 대상 파라미터를 사용합니다:

  * **마커, X** : 3

  * **마커, Y** : 4

  * **마커 크기 (px)** : 200

  * **마커 간격 (px)** : 20

  * **마커 테두리 (비트)** : 1

  * **ArUco 사전** : DICT_5X5_250




"대상 생성" 버튼을 눌러 대상 이미지를 생성합니다:

![../../../_images/aruco_target_handeye_panel.png](../../../_images/aruco_target_handeye_panel.png)

"대상 저장" 버튼을 사용하여 대상 이미지를 저장하고 인쇄합니다. 대상에 영향을 주는지 확인하기 위해 대상 파라미터를 실험해 볼 수 있지만, 인쇄한 대상에 사용한 파라미터를 기억해 두세요. 대상 인식에는 동일한 파라미터를 입력해야 합니다.

대상은 카메라에 의해 신뢰성 있게 현지화되려면 평평해야 합니다. 평평한 표면에 놓는 것만으로 충분하거나 보드에 장착할 수 있습니다. 마커 폭(검정 사각형의 외부 치수)과 마커 사이의 간격을 미터 단위로 측정하고, "대상 파라미터" 섹션의 적절한 상자에 입력합니다. 또한, "이미지 토픽"과 "CameraInfo 토픽" 드롭다운 메뉴에서 적절한 토픽을 선택합니다.

마지막으로 카메라가 쉽게 볼 수 있는 위치 근처에 대상을 배치합니다.

## 기하학적 맥락[](<hand_eye_calibration_tutorial.md#geometric-context> "이 제목으로 링크")

두 번째 탭인 "컨텍스트"에는 캘리브레이션을 수행하기 위한 기하학적 정보가 포함되어 있습니다.

  1. "센서 구성"을 "눈-안"으로 설정합니다.

  2. "센서 프레임"은 카메라 광학 프레임이며([REP 103](<https://www.ros.org/reps/rep-0103.html>)에서 지정된 오른쪽-아래-앞쪽 표준을 따릅니다).

  3. "객체 프레임"은 캘리브레이션 대상에 의해 정의된 프레임으로, 기본값은 "handeye_target"입니다.

  4. "엔드 이펙터 프레임"은 카메라와 강성으로 연결된 로봇 링크입니다.

  5. "로봇 베이스 프레임"은 캘리브레이션 대상이 정지해 있는 프레임입니다.


![../../../_images/context_tab.png](../../../_images/context_tab.png)

FOV 섹션은 RViz에서 카메라의 시야각을 렌더링하는 제어를 담당합니다. FOV를 보려면 "MarkerArray" 디스플레이를 추가하고 "/rviz_visual_tools" 토픽을 듣도록 설정합니다. (즉시 나타나지 않을 수 있습니다.)

마지막으로, 카메라 포즈에 대한 초기 추측을 설정하는 것은 필수가 아니지만, 캘리브레이션이 계산된 후에는 이 필드가 새로운 캘리브레이션으로 업데이트된다는 점에 유의하는 것이 좋습니다.

## 데이터셋 수집[](<hand_eye_calibration_tutorial.md#collect-dataset> "이 제목으로 링크")

다음으로, 캘리브레이션 데이터셋을 수집합니다. 좋은 캘리브레이션을 위해 여러 샘플을 캡처해야 합니다. 로봇 키네마틱스는 로봇 베이스 프레임에서의 엔드 이펙터의 포즈를 제공하며, 앞서 언급한 바와 같이 카메라 프레임에서의 캘리브레이션 대상의 포즈를 추정할 수 있습니다. 대상의 포즈가 로봇 베이스 프레임에서 정확히 알려져 있다면 카메라-엔드 이펙터 프레임 변환을 복구하기 위해 카메라-대상 변환의 단일 관측만 필요할 것입니다. 직접적인 카메라-엔드 이펙터 변환은 합성 카메라-대상-베이스-링크-엔드 이펙터 변환과 동등합니다. 그러나 더 나은 옵션은 Kostas Daniilidis의 이 논문<https://scholar.google.com/scholar?cluster=11338617350721919587>에 설명된 바와 같이 여러 포즈의 정보를 결합하여 베이스 프레임에서의 대상 포즈를 방정식에서 제거하는 것입니다.

따라서 캘리브레이션 데이터셋의 각 샘플은 로봇 베이스 프레임에서의 엔드 이펙터의 포즈와 카메라 프레임에서의 캘리브레이션 대상의 포즈로 구성된 포즈 쌍입니다. 이러한 샘플을 5개 이상 수집하면 캘리브레이션을 계산할 수 있습니다.

"캘리브레이션" 탭에서는 데이터셋을 수집하고 캘리브레이션을 계산 및 내보내기 위한 도구를 제공합니다. 이 시점에서는 RViz 디스플레이에 이미지 패널을 추가하여 카메라 뷰에서의 대상 감지를 확인하는 것도 도움이 됩니다. 이는 `/handeye_calibration/target_detection`에서 게시됩니다.

![../../../_images/calibrate_tab.png](../../../_images/calibrate_tab.png)

"캘리브레이션" 탭에서 "AX=XB 솔버" 드롭다운을 통해 사용할 캘리브레이션 솔버를 선택할 수 있습니다. 위 논문에서 참조한 Daniilidis 솔버가 기본값이며 대부분의 상황에서 좋은 선택입니다. "플래닝 그룹"은 기록될 조인트 그룹이므로 팔에 적합한 그룹으로 설정해야 합니다(`panda_moveit_config` 패키지의 경우 `panda_arm` 그룹을 사용해야 합니다).

대상이 팔 카메라에 보이고 대상 감지 이미지에서 대상에 축이 렌더링될 때, 첫 번째 캘리브레이션 샘플(포즈 쌍)을 수집할 준비가 된 것입니다. "수동 캘리브레이션" 섹션의 "샘플 취득" 버튼을 클릭하면 왼쪽 패널의 "포즈 샘플" 목록에 새로운 샘플이 추가됩니다. 샘플을 확장하면 베이스-엔드 이펙터 및 카메라-대상 변환 두 가지를 볼 수 있습니다.

다음으로, "MotionPlanning" 패널을 사용하여 팔을 새로운 포즈로 이동하거나, 로봇의 티칭 펜던트 또는 프리 드라이브 모드(있는 경우)를 사용하고 다시 "샘플 취득"을 클릭합니다. 각 포즈 쌍 간에 회전을 포함시키고, 항상 같은 축 주위로만 회전하지 마세요. 캘리브레이션을 고유하게 해결하려면 최소 두 개의 회전 축이 필요합니다(설명은 위의 Daniilidis 논문 링크를 참조하세요).

수동 샘플을 취득하는 동안 로봇 조인트 상태가 기록되어 나중에 동일한 포즈를 다시 사용하여 재캘리브레이션할 수 있습니다. 기록된 상태의 수는 패널 하단의 진행률 바 오른쪽에 표시되며, "설정" 섹션의 "조인트 상태 저장" 버튼을 사용하여 파일에 저장할 수 있습니다.

## 캘리브레이션 계산[](<hand_eye_calibration_tutorial.md#calculate-a-calibration> "이 제목으로 링크")

다섯 개의 샘플을 수집하면 캘리브레이션이 자동으로 수행되며, 새로운 샘플이 추가될 때마다 업데이트됩니다. 몇 개의 추가 샘플로 캘리브레이션이 크게 향상되며, 일반적으로 12~15개 샘플 후에 plateau에 도달합니다. 위치 및 방향은 위에서 언급한 바와 같이 "컨텍스트" 탭에 표시되며, publicada된 TF도 업데이트됩니다. "카메라 포즈 저장"을 클릭하여 캘리브레이션 결과를 내보냅니다. 이로써 캘리브레이션된 카메라 변환을 포함하는 스태틱 트랜스폼 퍼블리셔를 갖는 런치 파일이 생성됩니다.
