---
source: https://moveit.picknik.ai/main/doc/how_to_guides/persistent_scenes_and_states/persistent_scenes_and_states.html
---

# Warehouse - 지속적인 씬과 상태[](<persistent_scenes_and_states.md#warehouse-persistent-scenes-and-states> "이 헤더로 연결")

RViz의 “MotionPlanning” 플러그인은 계획 씬과 로봇 상태를 영구적으로 저장할 수 있는 기능을 제공합니다. 현재, [warehouse_ros](<https://github.com/moveit/warehouse_ros>)를 기반으로 한 두 가지 저장 플러그인을 사용할 수 있습니다:

  * [warehouse_ros_mongo](<https://github.com/moveit/warehouse_ros_mongo>), MongoDB를 백엔드로 사용

  * [warehouse_ros_sqlite](<https://github.com/moveit/warehouse_ros_sqlite>), SQLite를 백엔드로 사용




두 플러그인을 선호하는 패키지 관리자로 설치할 수 있습니다 (예: `apt-get install ros-rolling-warehouse-ros-mongo`) 또는 [소스에서 빌드](<../../tutorials/getting_started/getting_started.md>)할 수 있습니다 (물론, `src` 폴더에 해당 리포지토리를 체크아웃해야 합니다).

## 저장 플러그인 선택[](<persistent_scenes_and_states.md#storage-plugin-selection> "이 헤더로 연결")

워하우스 플러그인과 설정은 MoveIt 구성의 런치 파일에 지정해야 합니다. MongoDB 플러그인을 사용하지 않으려면 `persistent_scenes_demo.launch.py`를 조정해야 합니다. 저장 플러그인은 파라미터 `warehouse_plugin`에 의해 결정됩니다. 유효한 옵션은 MongoDB용 `warehouse_ros_mongo::MongoDatabaseConnection`과 SQLite용 `warehouse_ros_sqlite::DatabaseConnection`입니다. 또한, 파라미터 `warehouse_host`와 `warehouse_port`가 연결 세부 정보를 구성합니다. SQLite 플러그인의 경우, `warehouse_host`는 데이터베이스 파일의 경로를 포함하고, `warehouse_port`는 사용되지 않습니다. 데이터베이스 파일이 아직 존재하지 않는 경우, 빈 데이터베이스가 생성됩니다.

  * warehouse_ros 옵션이 포함된 딕셔너리 추가



    
    
    warehouse_ros_config = {
        # warehouse_ros_sqlite용
        "warehouse_plugin": "warehouse_ros_sqlite::DatabaseConnection",
        "warehouse_host": sqlite_database,
        # warehouse_ros_mongodb용 대신 다음 사용
        # "warehouse_port": 33829,
        # "warehouse_host": "localhost",
        # "warehouse_plugin": "warehouse_ros_mongo::MongoDatabaseConnection",
    }
    

  * Move Group 구성에 추가



    
    
    run_move_group_node = Node(
        package="moveit_ros_move_group",
        executable="move_group",
        output="screen",
        parameters=[
            moveit_config.to_dict(),
            # 여기
            warehouse_ros_config,
        ],
    )
    

  * RViz 구성에도 추가



    
    
    rviz_node = Node(
        package="rviz2",
        executable="rviz2",
        output="log",
        arguments=["-d", rviz_config_file],
        parameters=[
            moveit_config.robot_description,
            moveit_config.robot_description_semantic,
            moveit_config.robot_description_kinematics,
            moveit_config.planning_pipelines,
            moveit_config.joint_limits,
            # 여기
            warehouse_ros_config,
        ],
    )
    

  * 선택 사항: MongoDB 서버 시작 (필요한 경우 주석 해제)



    
    
    # mongodb_server_node = Node(
    #    package="warehouse_ros_mongo",
    #    executable="mongo_wrapper_ros.py",
    #    parameters=[
    #        warehouse_ros_config,
    #    ],
    #    output="screen",
    # )
    

## 저장소 백엔드에 연결[](<persistent_scenes_and_states.md#connecting-to-the-storage-backend> "이 헤더로 연결")

데모를 실행하려면 `git lfs install`을 실행하여 git lfs를 설치하고, 워크스페이스에 [moveit_benchmark_resources](<https://github.com/moveit/moveit_benchmark_resources.git>)를 클론해야 합니다.

저장 플러그인을 선택하고 launch.py 파일을 구성한 후, 다음 명령으로 RViz를 실행합니다:
    
    
    ros2 launch moveit2_tutorials persistent_scenes_demo.launch.py
    

RViz에서 “MotionPlanning” 창의 “Context” 탭으로 이동합니다. 연결 세부 정보(MongoDB의 호스트/포트, SQLite의 파일 경로)를 확인하고 “Connect”를 클릭합니다.

[![../../../_images/rviz_connect.png](../../../_images/rviz_connect.png) ](<../../../_images/rviz_connect.png>)

그 후, RViz의 현재 모든 상태와 씬을 지울 것인지 묻는 대화 상자가 나타납니다 (데이터베이스는 영향받지 않으며, 지속적인 데이터는 이에 영향을 받지 않습니다). RViz를 막 시작했으므로 “예”를 안전하게 선택할 수 있습니다.

## 씬과 상태 저장/로드[](<persistent_scenes_and_states.md#saving-loading-scenes-and-states> "이 헤더로 연결")

성공적으로 연결되었으므로, 로봇 상태와 계획된 씬을 저장하고 복원할 수 있습니다. 이는 RViz의 “저장된 씬” 및 “저장된 상태” 탭에서 수행할 수 있습니다.

시작 상태를 저장하려면 green 조작기를 올바른 위치로 드래그하고 “Start 저장”을 클릭합니다. 목표 상태(orange 조작기)는 “목표 저장” 버튼으로 저장할 수 있습니다. 상태를 복원하려면 목록에서 선택하고 “시작으로 설정” 또는 “목표로 설정”을 클릭합니다.
