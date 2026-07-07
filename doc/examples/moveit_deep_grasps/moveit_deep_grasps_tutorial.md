---
source: https://moveit.picknik.ai/main/doc/examples/moveit_deep_grasps/moveit_deep_grasps_tutorial.html
---

# MoveIt Deep Grasps[](<moveit_deep_grasps_tutorial.md#moveit-deep-grasps> "Link to this heading")

이 튜토리얼에서는 MoveIt Task Constructor 내에서 [Grasp Pose Detection (GPD)](<https://github.com/atenpas/gpd>) 및 [Dex-Net](<https://berkeleyautomation.github.io/dex-net/>)을 사용하는 방법을 보여줍니다.

GPD(왼쪽)와 Dex-Net(오른쪽)은 실린더를 집기 위한 grasp pose를 생성하는 데 사용되었습니다.

[![gif1](../../../_images/mtc_gpd_panda.gif)](<../../../_images/mtc_gpd_panda.gif>) [![gif2](../../../_images/mtc_gqcnn_panda.gif)](<../../../_images/mtc_gqcnn_panda.gif>)

## 시작하기[](<moveit_deep_grasps_tutorial.md#getting-started> "Link to this heading")

아직 하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)에 있는 단계들을 완료했는지 확인하세요.

데모를 실행하기 위해 추가 의존성을 설치해야 합니다. 따라서 깊은 grasp 패키지들은 별도의 저장소에 위치해 있습니다. 자세한 설치 방법, 데모 실행 방법, 깊이 센서 시뮬레이션 방법, 성능 팁은 [Deep Grasp Demo](<https://github.com/PickNikRobotics/deep_grasp_demo>)를 참조하세요.

이 저장소는 rviz에서 결과를 시각화하고 원하는 경우 Gazebo를 사용할 수 있는 데모를 포함합니다.

## 개념적 개요[](<moveit_deep_grasps_tutorial.md#conceptual-overview> "Link to this heading")

MoveIt Task Constructor에는 `DeepGraspPose` 생성기 단계가 있습니다. 이 단계는 GPD 또는 Dex-Net의 구현을 직접 포함하지 않습니다. 대신, ROS 액션 메시지를 통해 MoveIt Task Constructor와의 통신이 이루어집니다. `DeepGraspPose` 단계는 액션 클라이언트를 포함하며, 이 클라이언트는 액션 서버와 통신합니다. 액션 서버의 구현은 `moveit_task_constructor_gpd` 및 `moveit_task_constructor_dexnet` 패키지에 모두 들어 있습니다. 액션 서버는 grasp 후보와 관련 비용을 피드백으로서 액션 클라이언트로 전송합니다.

메시지의 관련 필드는 `moveit_task_constructor_msgs/action/SampleGraspPoses.action`에서 확인할 수 있습니다.

`DeepGraspPose` 단계 사용은 간단합니다. 현재 작업에 다음 단계를 추가하기만 하면 됩니다. 구현 예시는 [Deep Grasp Task](<https://github.com/PickNikRobotics/deep_grasp_demo/blob/master/deep_grasp_task/src/deep_pick_place_task.cpp#L207>)에서 확인할 수 있습니다.

    
    
    auto stage = std::make_unique<stages::DeepGraspPose<moveit_task_constructor_msgs::SampleGraspPosesAction>>(
      action_name, "generate grasp pose");
    

템플릿 파라미터는 액션 메시지입니다. 서버와 클라이언트 간 통신의 네임스페이스인 `action_name`을 지정하세요. 선택적으로 grasp 샘플링 및 서버 연결 타임아웃을 제공할 수 있습니다. 기본값은 무제한 시간으로 설정됩니다.

## Grasp Pose Detection[](<moveit_deep_grasps_tutorial.md#grasp-pose-detection> "Link to this heading")

GPD는 포인트 클라우드에서 grasp 후보를 샘플링하고 CNN을 사용하여 해당 grasp 후보가 성공할지 분류합니다. 데모에서는 포인트 클라우드에서 테이블 평면을 자동으로 분할합니다. 이는 GPD가 해당 평면을 제거하지 않으면 그 주변에서 grasp 후보를 샘플링하기 때문에 유용합니다.

[gpd_config.yaml](<https://github.com/PickNikRobotics/deep_grasp_demo/blob/master/moveit_task_constructor_gpd/config/gpd_config.yaml>)의 `workspace` 및 `num_samples` 파라미터는 성능을 향상시킬 수 있습니다. 첫 번째 파라미터는 포인트 클라우드 프레임의 원점을 중심으로 grasp 후보를 검색할 정육면체의 부피를 지정합니다. 두 번째 파라미터는 grasp 후보를 감지하기 위해 클라우드에서 샘플링할 샘플 수를 지정합니다.

## Dex-Net[](<moveit_deep_grasps_tutorial.md#id1> "Link to this heading")

Dex-Net은 이미지에서 grasp 후보를 샘플링합니다. 컬러 이미지와 깊이 이미지를 제공해야 합니다. Dex-Net은 grasp 품질 합성 신경망(GQ-CNN)을 사용하여 grasp 후보가 성공할 확률을 예측합니다. GQ-CNN은 아래를 향한 카메라로 찍은 이미지에서 훈련되었기 때문에 네트워크는 카메라 뷰 포인트에 민감하며, 카메라가 아래를 향하고 있을 때 성능이 가장 좋습니다.

[dex-net_4.0_pj.yaml](<https://github.com/BerkeleyAutomation/gqcnn/blob/master/cfg/examples/replication/dex-net_4.0_pj.yaml#L11>)에서 `deterministic` 파라미터를 0으로 설정하여 비결정적 grasp 샘플링을 사용하세요.

## 데모 실행하기[](<moveit_deep_grasps_tutorial.md#running-the-demos> "Link to this heading")

데모에서 사용되는 포인트 클라우드와 이미지가 제공되지만, Gazebo에서 시뮬레이션된 깊이 카메라의 센서 데이터를 선택적으로 사용할 수도 있습니다.

카메라 뷰 포인트에 민감하기 때문에 Dex-Net 데모에서는 제공된 실린더 이미지를 사용하는 것이 권장됩니다.

[Camera View Point](<https://github.com/PickNikRobotics/deep_grasp_demo#Camera-View-Point>) 섹션에서는 카메라를 다른 위치로 변경하는 방법을 보여줍니다. 이는 객체에 따라 성능을 향상시킬 수 있습니다.

[Depth Sensor Data](<https://github.com/PickNikRobotics/deep_grasp_demo#Depth-Sensor-Data>) 섹션에서는 시뮬레이션된 깊이 카메라를 사용하여 데이터를 수집하는 방법을 보여줍니다.

### 가짜 컨트롤러[](<moveit_deep_grasps_tutorial.md#fake-controllers> "Link to this heading")

먼저 기본 환경을 실행하세요:
    
    
    roslaunch moveit_task_constructor_demo demo.launch
    

다음으로 GPD 또는 Dex-Net 데모 중 하나를 실행하세요:
    
    
    roslaunch moveit_task_constructor_gpd gpd_demo.launch
    roslaunch moveit_task_constructor_dexnet dexnet_demo.launch
    

결과는 튜토리얼 상단의 두 애니메이션과 유사해야 합니다.

### Gazebo[](<moveit_deep_grasps_tutorial.md#gazebo> "Link to this heading")

Gazebo 지원을 위해 [deep grasp demo 설치 가이드](<https://github.com/PickNikRobotics/deep_grasp_demo#Install>)를 완료했는지 확인하세요.

**gpd_demo.launch**의 **load_cloud** 인수와 **dexnet_demo.launch**의 **load_images** 인수는 파일에서 센서 데이터를 로드할지 여부를 지정합니다. 시뮬레이션된 깊이 카메라를 사용하려면これらの引数のいずれかをfalseに設定してください。

먼저 Gazebo 환경을 실행하세요:
    
    
    roslaunch deep_grasp_task gazebo_pick_place.launch
    

다음으로 GPD 또는 Dex-Net 데모 중 하나를 실행하세요:
    
    
    roslaunch moveit_task_constructor_gpd gpd_demo.launch
    roslaunch moveit_task_constructor_dexnet dexnet_demo.launch
    

아래 애니메이션들은 Gazebo에서 시뮬레이션된 깊이 카메라를 사용하여 Dex-Net이 grasp pose를 생성하는 능력을 보여줍니다. GPD가 실린더를 성공적으로 집는 것을 볼 수 있을 것입니다. 그러나 바 클램프(오른쪽에서 볼 수 있음)와 같은 더 복잡한 객체에서는 알고리즘이 어려움을 겪을 수 있습니다. GPD로 성공적인 grasp를 생성할 수 있는지 확인하기 위해 `workspace` 및 `num_samples` 파라미터를 실험해 보세요.

[![gif3](../../../_images/gqcnn_cylinder_gazebo.gif)](<../../../_images/gqcnn_cylinder_gazebo.gif>) [![gif4](../../../_images/gqcnn_barclamp_gazebo.gif)](<../../../_images/gqcnn_barclamp_gazebo.gif>)
