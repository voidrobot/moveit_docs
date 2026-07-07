---
source: https://moveit.picknik.ai/main/doc/examples/perception_pipeline/perception_pipeline_tutorial.html
---

# 인식 파이프라인 튜토리얼[](<perception_pipeline_tutorial.md#perception-pipeline-tutorial> "이 제목으로 링크")

## 소개[](<perception_pipeline_tutorial.md#introduction> "이 제목으로 링크")

MoveIt은 [Octomap](<http://octomap.github.io/>)을 통해 3D 센서를 원활하게 통합할 수 있습니다.

올바르게 구성하면 rviz에서 다음과 같은 내용을 볼 수 있어야 합니다.

MoveIt 인식 파이프라인 데모 

## 시작하기[](<perception_pipeline_tutorial.md#getting-started> "이 제목으로 링크")

[Getting Started](<../../tutorials/getting_started/getting_started.md>)를 완료하지 않았더라도 이 튜토리얼의 데모를 여전히 실행할 수 있습니다. 그러나 이 튜토리얼에서 진행 상황을 더 잘 이해하기 위해 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 먼저 따라가는 것이 좋습니다. 이 섹션에서는 MoveIt을 사용하여 로봇의 3D 센서를 구성하는 방법을 안내합니다. MoveIt에서 3D 인식과 관련된 주요 구성 요소는 Occupancy Map Updater입니다. 이 업dater는 다양한 유형의 입력을 처리하기 위해 플러그인 아키텍처를 사용합니다. 현재 MoveIt에서 사용 가능한 플러그인은 다음과 같습니다:

  * PointCloud Occupancy Map Updater: 점 구름(`sensor_msgs/msg/PointCloud2`)을 입력으로 받을 수 있습니다.

  * Depth Image Occupancy Map Updater: 깊이 이미지(`sensor_msgs/msg/Image`)를 입력으로 받을 수 있습니다.




## 저장소 백엔드에 연결하기[](<perception_pipeline_tutorial.md#connecting-to-the-storage-backend> "이 제목으로 링크")

데모를 실행하려면 `git lfs install`을 실행하여 git lfs를 설치하고, 워크스페이스에 [moveit_benchmark_resources](<https://github.com/moveit/moveit_benchmark_resources.git>)를 클론해야 합니다.

## Octomap 생성을 위한 3D 점 구름 데이터 생성 방법[](<perception_pipeline_tutorial.md#how-to-create-3d-pointcloud-data-for-octomap-creation> "이 제목으로 링크")

이 튜토리얼에서는 [moveit_benchmark_resources 내에 이전에 기록된 3D 점 구름 데이터](<https://github.com/moveit/moveit_benchmark_resources/tree/main/moveit_benchmark_resources/bag_files/depth_camera_bag>)를 사용할 수 있거나, 직접 백 파일(.bag)을 기록할 수 있습니다. 백 파일 기록을 위해서는 먼저 `depth_camera_envrionment.launch.py` 파일을 실행한 후 다음 명령어를 사용하여 백 파일을 기록해야 합니다.

쉘 1에서 다음 명령을 실행합니다:
    
    
    ros2 launch moveit2_tutorials depth_camera_environment.launch.py
    

쉘 2에서 다음 명령을 실행합니다:
    
    
    ros2 bag record /camera_1/points /camera_1/depth/image_raw /camera_1/depth/camera_info /camera_2/points /camera_2/depth/image_raw /camera_2/depth/camera_info /tf /tf_static
    

쉘 1의 명령을 실행하면 두 대의 깊이 카메라와 그 사이에 테이블이 있는 가젯보 환경이 실행됩니다. 이 가젯보 환경은 3D 센서 데이터를 얻기 위해 사용됩니다. 가젯보 환경은 다음과 같은 이미지와 같아야 합니다.

![../../../_images/perception_pipeline_demo_gazebo_screen.png](../../../_images/perception_pipeline_demo_gazebo_screen.png) ![../../../_images/perception_pipeline_depth_camera_environment.png](../../../_images/perception_pipeline_depth_camera_environment.png)

`depth_camera_environment.launch.py`에 대한 자세한 설명은 GitHub의 [depth_camera_environment.launch.py](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/perception_pipeline/launch/depth_camera_environment.launch.py>)의 주석을 참고하세요.

쉘 2의 명령어에서는 MoveIt 인식 파이프라인이 TF를 수신하여 점 구름 포인트의 좌표를 `world` 프레임으로 변환해야 하기 때문에 카메라 토픽과 tf 토픽 모두를 저장해야 합니다. 또한 `depth_camera_environment.launch.py`에서 world에서 카메라 프레임까지의 정적 tf를 게시하는 이유는 로봇과 점 구름 간의 변환을 결정하고, MoveIt의 센서 플러그인이 이 변환을 나중에 사용하기 때문입니다.

참고로, GitHub의 [이 rviz 파일](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/perception_pipeline/rviz2/depth_camera_environment.rviz>)을 사용하여 rviz에서 점 구름 토픽을 시각화할 수도 있습니다.

다음 단계에서는 기록된 백 파일을 사용하여 옥토맵을 생성합니다.

## 3D 센서 구성[](<perception_pipeline_tutorial.md#configuration-for-3d-sensors> "이 제목으로 링크")

MoveIt은 주변 세계를 표현하기 위해 옥트리 기반 프레임워크를 사용합니다. 위에서 언급한 _Octomap_ 매개변수는 이 표현을 위한 구성 매개변수입니다:

  * _octomap_frame_ : 이 표현이 저장될 좌표 프레임을 지정합니다. 이동 로봇을 사용하는 경우 이 프레임은 세계의 고정된 프레임이어야 합니다. pointcloud 및 이미지 토픽과 같은 ROS 메시지의 frame_id 필드를 통해 이 프레임을 플러그인에 설정할 수 있습니다.

  * _octomap_resolution_ : 이 표현이 유지되는 해상도(미터 단위)를 지정합니다.

  * _max_range_ : 이 노드에 대한 모든 센서 입력에 적용할 최대 범위 값(미터 단위)을 지정합니다.




이제 백 파일 재생 시 `/camera_1/points`, `/camera_1/depth/image_raw`, `/camera_1/depth/camera_info`, `/camera_2/points`, `/camera_1/depth/image_raw`, `/camera_1/depth/camera_info`, `/tf` 및 `/tf_static` 토픽을 볼 수 있습니다. MoveIt이 계획 파이프라인에서 이러한 점 구름 토픽을 처리하도록 다음 구성 파일을 생성해야 합니다. GitHub에서 전체 `sensors_3d.yaml` 구성 파일을 확인하려면 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/perception_pipeline/config/sensors_3d.yaml>)로 이동하세요.

sensors_3d.yaml:
    
    
    sensors:
      - camera_1_pointcloud
      - camera_2_depth_image
    camera_1_pointcloud:
        sensor_plugin: occupancy_map_monitor/PointCloudOctomapUpdater
        point_cloud_topic: /camera_1/points
        max_range: 5.0
        point_subsample: 1
        padding_offset: 0.1
        padding_scale: 1.0
        max_update_rate: 1.0
        filtered_cloud_topic: /camera_1/filtered_points
    camera_2_depth_image:
        sensor_plugin: occupancy_map_monitor/DepthImageOctomapUpdater
        image_topic: /camera_2/depth/image_raw
        queue_size: 5
        near_clipping_plane_distance: 0.3
        far_clipping_plane_distance: 5.0
        shadow_threshold: 0.2
        padding_scale: 1.0
        max_update_rate: 1.0
        filtered_cloud_topic: /camera_2/filtered_points
    

### 점 구름에 대한 구성[](<perception_pipeline_tutorial.md#configurations-for-point-cloud> "이 제목으로 링크")

일반적인 매개변수는 다음과 같습니다:

  * _sensor_plugin_ : 사용 중인 플러그인의 이름입니다.

  * _max_update_rate_ : 옥토맵 표현이 이 값보다 작거나 같은 비율로 업데이트됩니다.




점 클라우드 업데이터에 특정된 매개변수는 다음과 같습니다:

  * _point_cloud_topic_ : 점 구름을 수신할 토픽을 지정합니다.

  * _max_range_ : (미터 단위) 이 거리보다 먼 점은 사용되지 않습니다.

  * _point_subsample_ : point_subsample마다 한 개의 점을 선택합니다.

  * _padding_offset_ : 로봇의 메시에서 링크를 필터링할 때 적용할 패딩 크기(미터 단위)를 지정합니다.

  * _padding_scale_ : 로봇의 메시에서 링크를 필터링할 때 적용할 스케일링 요소를 지정합니다.

  * _filtered_cloud_topic_ : 필터링된 구름이 게시될 토픽(주로 디버깅용). 필터링된 구름은 자체 필터링이 수행된 후 결과 구름입니다.




### 깊이 이미지에 대한 구성[](<perception_pipeline_tutorial.md#configurations-for-depth-image> "이 제목으로 링크")

**일반적인 매개변수는 다음과 같습니다:**

  * _sensor_plugin_ : 사용 중인 플러그인의 이름입니다.

  * _max_update_rate_ : 옥토맵 표현이 이 값보다 작거나 같은 비율로 업데이트됩니다.




**깊이 맵 업데이터에 특정된 매개변수는 다음과 같습니다:**

  * _image_topic_ : 깊이 이미지를 수신할 토픽을 지정합니다.

  * _queue_size_ : 대기열에 넣을 이미지의 수입니다.

  * _near_clipping_plane_distance_ : 시야 부족이 시작되는 최소 거리입니다.

  * _far_clipping_plane_distance_ : 시야 부족이 시작되는 최대 거리입니다.

  * _shadow_threshold_ : 엔티티 아래의 그림자 맵의 최소 밝기 이하에서 동적 그림자가 가시화됩니다.

  * _padding_offset_ : 패딩의 크기(센티미터 단위).

  * _padding_scale_ : 패딩의 스케일.

  * _filtered_cloud_topic_ : 필터링된 구름이 게시될 토픽(주로 디버깅용). 필터링된 구름은 자체 필터링이 수행된 후 결과 구름입니다.




## 데모 실행[](<perception_pipeline_tutorial.md#running-demo> "이 제목으로 링크")

마지막 단계는 `perception_pipeline_demo.launch.py`를 실행하고 이전에 기록한 백 파일을 재생하는 것입니다. 다음 명령을 사용하여 이러한 하위 단계를 적용할 수 있습니다.

쉘 3에서:
    
    
    ros2 launch moveit2_tutorials perception_pipeline_demo.launch.py
    

쉘 4에서:
    
    
    ros2 bag play -r 5 <your_bag_file> --loop
    

[perception_pipeline_demo.launch.py](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/perception_pipeline/launch/perception_pipeline_demo.launch.py>)는 [MoveIt Quickstart in RViz](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>) 내의 [demo.launch.py](<https://github.com/moveit/moveit2_tutorials/blob/main/doc//doc/tutorials/quickstart_in_rviz/launch/demo.launch.py>)과 유사하지만 몇 가지 세부 사항이 다릅니다. `perception_pipeline_demo.launch.py`에서는 다음 라인이 `moveit_config`에 추가됩니다.

`perception_pipeline_demo.launch.py`의 줄 51, 52, 53에서 이러한 추가 라인을 찾을 수 있습니다:
    
    
    .sensors_3d(file_path = os.path.join(
                get_package_share_directory("moveit2_tutorials"),
                "config/sensors_3d.yaml"))
    

마지막으로, 모든 데모 코드는 GitHub의 [perception_pipeline 디렉터리](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/perception_pipeline>)에서 확인할 수 있습니다.
