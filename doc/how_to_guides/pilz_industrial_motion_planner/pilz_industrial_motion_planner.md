---
source: https://moveit.picknik.ai/main/doc/how_to_guides/pilz_industrial_motion_planner/pilz_industrial_motion_planner.html
---

# Pilz 산업 모션 플래너[](<pilz_industrial_motion_planner.md#pilz-industrial-motion-planner> "Link to this heading")

`pilz_industrial_motion_planner`은 MoveIt을 사용하여 포인트-포인트, 선형, 원형과 같은 표준 로봇 움직임을 계획하기 위한 궤적 생성기를 제공합니다.

`*_moveit_config` 패키지에서 해당 계획 파이프라인(`pilz_industrial_motion_planner_planning_planner.yaml`)을 로드하면, `move_group` 노드가 제공하는 사용자 인터페이스(C++, Python 또는 RViz)를 통해 궤적 생성 기능을 이용할 수 있습니다. 예를 들어 `/plan_kinematic_path` 서비스 및 `/move_action` 액션이 있습니다. 자세한 사용 튜토리얼은 [MoveItCpp 튜토리얼](<../../examples/moveit_cpp/moveitcpp_tutorial.md>) 및 [Move Group C++ 인터페이스](<../../examples/move_group_interface/move_group_interface_tutorial.md>)를 참조하십시오.

## 조인트 제한[](<pilz_industrial_motion_planner.md#joint-limits> "Link to this heading")

플래너는 Pilz 계획 파이프라인을 운영하는 ROS 노드의 매개변수에서 최대 속도와 가속도를 사용합니다. MoveIt Setup Assistant를 사용하면 파일 `joint_limits.yaml`이 적절한 기본값으로 자동 생성되어 시작 시 로드됩니다.

지정된 제한은 URDF 로봇 설명의 제한을 재정의합니다. URDF와 매개변수 파일 모두에서 위치 제한과 속도 제한을 설정하는 것은 가능하지만, 가속도 제한은 매개변수 파일을 통해서만 설정할 수 있다는 점에 유의하십시오. 또한 일반적인 `has_acceleration` 및 `max_acceleration` 매개변수에 더해 `has_deceleration` 및 `max_deceleration`(<0.0)도 설정할 수 있는 기능을 추가했습니다.

제한은 노드 매개변수의 제한이 URDF에 설정된 매개변수보다 더 엄격하거나 최소한 동일해야 한다는 전제 하에 병합됩니다.

현재로서는 계산된 궤적이 모든 제한 중 가장 엄격한 조합을 모든 조인트에 대한 공통 제한으로 사용함으로써 제한을 준수합니다.

## 카테시안 제한[](<pilz_industrial_motion_planner.md#cartesian-limits> "Link to this heading")

카테시안 궤적 생성(LIN/CIRC)의 경우, 플래너는 3D 카테시안 공간에서의 최대 속도에 대한 정보가 필요합니다. 즉, translational(직선)/rotational(회전) 속도/가속도/감속을 노드 매개변수에서 다음과 같이 설정해야 합니다:
    
    
    cartesian_limits:
      max_trans_vel: 1
      max_trans_acc: 2.25
      max_trans_dec: -5
      max_rot_vel: 1.57
    

`*_moveit_config` 패키지에서 `pilz_cartesian_limits.yaml`라는 이름의 파일에서 카테시안 속도 및 가속도 제한을 지정할 수 있습니다.

플래너는 직선 및 회전 사다리꼴 모양에 대해 동일한 가속도 비율을 가정합니다. 회전 가속도는 `max_trans_acc / max_trans_vel * max_rot_vel`로 계산됩니다(감속도 마찬가지로 계산됩니다).

## 계획 인터페이스[](<pilz_industrial_motion_planner.md#planning-interface> "Link to this heading")

이 패키지는 모션 계획의 입력 및 출력으로 `moveit_msgs::msgs::MotionPlanRequest` 및 `moveit_msgs::msg::MotionPlanResponse`를 사용합니다. 각 계획 알고리즘에 필요한 매개변수는 아래에서 설명합니다.

`MotionPlanRequest`를 작성하는 일반적인 소개는 [Pose 목표로 계획하기](<../../examples/move_group_interface/move_group_interface_tutorial.md#move-group-interface-planning-to-pose-goal>)를 참조하십시오.

`MotionPlanRequest`의 `planner_id`에 `"PTP"`, `"LIN"` 또는 `"CIRC"`를 지정할 수 있습니다.

## PTP 모션 명령[](<pilz_industrial_motion_planner.md#the-ptp-motion-command> "Link to this heading")

이 플래너는 사다리꼴 조인트 속도 프로파일을 갖는 완전히 동기화된 포인트-포인트 궤적을 생성합니다. 모든 조인트가 동일한 최대 조인트 속도/가속도/감속 제한을 갖는다고 가정합니다. 만약 그렇지 않다면, 가장 엄격한 제한이 적용됩니다. 목표에 도달하는 데 가장 오랜 시간이 걸리는 축이リード 축으로 선택됩니다. 다른 축은 리드 축과 동일한 가속도/정속도/감속 단계를 공유하도록 감속됩니다.

![사다리꼴 램프가 있는 PTP 속도 프로파일 - 가장 지속 시간이 긴 축이 최대 속도를 결정](../../../_images/ptp.png)

### PTP 입력 매개변수 (`moveit_msgs::MotionPlanRequest`)[](<pilz_industrial_motion_planner.md#ptp-input-parameters-in-moveit-msgs-motionplanrequest> "Link to this heading")

  * `planner_id`: `"PTP"`

  * `group_name`: 계획 그룹의 이름

  * `max_velocity_scaling_factor`: 최대 조인트 속도의 스케일링 팩터

  * `max_acceleration_scaling_factor`: 최대 조인트 가속도/감속의 스케일링 팩터

  * `start_state/joint_state/(name, position and velocity)`: 시작 상태의 조인트 이름/위치/속도(선택 사항)

  * `goal_constraints`: (목표는 조인트 공간 또는 카테시안 공간에서 주어질 수 있음)

  * 조인트 공간에서의 목표인 경우
    
    * `goal_constraints/joint_constraints/joint_name`: 목표 조인트 이름

    * `goal_constraints/joint_constraints/position`: 목표 조인트 위치

  * 카테시안 공간에서의 목표인 경우
    
    * `goal_constraints/position_constraints/header/frame_id`: 이 데이터와 연결된 프레임

    * `goal_constraints/position_constraints/link_name`: 목표 링크 이름

    * `goal_constraints/position_constraints/constraint_region`: 목표 점의 경계 부피

    * `goal_constraints/position_constraints/target_point_offset`: (링크 프레임에서의) 목표 링크上的 목표 점에 대한 오프셋(선택 사항)




### PTP 계획 결과 (`moveit_msg::MotionPlanResponse`)[](<pilz_industrial_motion_planner.md#ptp-planning-result-in-moveit-msg-motionplanresponse> "Link to this heading")

  * `trajectory_start`: 계획된 궤적의 첫 번째 로봇 상태

  * `trajectory/joint_trajectory/joint_names`: 생성된 조인트 궤적의 조인트 이름 목록

  * `trajectory/joint_trajectory/points/(positions,velocities,accelerations,time_from_start)`: 생성된 웨이포인트 목록. 각 점에는 모든 조인트의 위치/속도/가속도(조인트 이름과 동일한 순서)와 시작부터의 시간이 포함됩니다. 마지막 점은 속도와 가속도가 0이 됩니다.

  * `group_name`: 계획 그룹의 이름

  * `error_code/val`: 모션 계획의 오류 코드




## LIN 모션 명령[](<pilz_industrial_motion_planner.md#the-lin-motion-command> "Link to this heading")

이 플래너는 시작 및 목표 자세 사이에 선형 카테시안 궤적을 생성합니다. 플래너는 카테시안 제한을 사용하여 카테시안 공간에서 사다리꼴 속도 프로파일을 생성합니다. 직선 이동은 시작 및 목표 위치 벡터 사이의 선형 보간입니다. 회전 이동은 시작 및 목표 방향 사이의 쿼터니언 SLERP입니다. 직선 이동과 회전 이동은 시간적으로 동기화됩니다. 이 플래너는 속도가 0인 시작 상태만 허용합니다. 계획 결과는 조인트 궤적입니다. 사용자는 조인트 공간 제한 위반으로 인해 모션 계획이 실패하는 경우 카테시안 속도/가속도 스케일링 팩터를 조정해야 합니다.

### LIN 입력 매개변수 (`moveit_msgs::MotionPlanRequest`)[](<pilz_industrial_motion_planner.md#lin-input-parameters-in-moveit-msgs-motionplanrequest> "Link to this heading")

  * `planner_id`: `"LIN"`

  * `group_name`: 계획 그룹의 이름

  * `max_velocity_scaling_factor`: 최대 카테시안 직선/회전 속도의 스케일링 팩터

  * `max_acceleration_scaling_factor`: 최대 카테시안 직선/회전 가속도/감속의 스케일링 팩터

  * `start_state/joint_state/(name, position and velocity`: 시작 상태의 조인트 이름/위치.

  * `goal_constraints` (목표는 조인트 공간 또는 카테시안 공간에서 주어질 수 있음)

    * 조인트 공간에서의 목표인 경우

      * `goal_constraints/joint_constraints/joint_name`: 목표 조인트 이름

      * `goal_constraints/joint_constraints/position`: 목표 조인트 위치

    * 카테시안 공간에서의 목표인 경우

      * `goal_constraints/position_constraints/header/frame_id`: 이 데이터와 연결된 프레임

      * `goal_constraints/position_constraints/link_name`: 목표 링크 이름

      * `goal_constraints/position_constraints/constraint_region`: 목표 점의 경계 부피

      * `goal_constraints/position_constraints/target_point_offset`: (링크 프레임에서의) 목표 링크上的 목표 점에 대한 오프셋(선택 사항)




### LIN 계획 결과 (`moveit_msg::MotionPlanResponse`)[](<pilz_industrial_motion_planner.md#lin-planning-result-in-moveit-msg-motionplanresponse> "Link to this heading")

  * `trajectory_start`: 계획된 궤적의 첫 번째 로봇 상태

  * `trajectory/joint_trajectory/joint_names`: 생성된 조인트 궤적의 조인트 이름 목록

  * `trajectory/joint_trajectory/points/(positions,velocities,accelerations,time_from_start)`: 생성된 웨이포인트 목록. 각 점에는 모든 조인트의 위치/속도/가속도(조인트 이름과 동일한 순서)와 시작부터의 시간이 포함됩니다. 마지막 점은 속도와 가속도가 0이 됩니다.

  * `group_name`: 계획 그룹의 이름

  * `error_code/val`: 모션 계획의 오류 코드




## CIRC 모션 명령[](<pilz_industrial_motion_planner.md#the-circ-motion-command> "Link to this heading")

이 플래너는 시작 및 목표 자세 사이의 카테시안 공간에서 원호 궤적을 생성합니다. 경로 제약을 주는 두 가지 옵션이 있습니다:

  * 원의 _중심_ 점: 플래너는 항상 시작과 목표 사이의 짧은 호를 생성하며, 반원을 생성할 수 없습니다.

  * 호 위의 _중간_ 점: 생성된 궤적은 항상 중간 점을 통과합니다. 플래너는 완전한 원을 생성할 수 없습니다.




카테시안 제한, 즉 translational(직선)/rotational(회전) 속도/가속도/감속을 설정해야 하며, 플래너는 이러한 제한을 사용하여 카테시안 공간에서 사다리꼴 속도 프로파일을 생성합니다. 회전 이동은 시작 및 목표 방향 사이의 쿼터니언 SLERP입니다. 직선 이동과 회전 이동은 시간적으로 동기화됩니다. 이 플래너는 속도가 0인 시작 상태만 허용합니다. 계획 결과는 조인트 궤적입니다. 사용자는 조인트 제한 위반으로 인해 모션 계획이 실패하는 경우 카테시안 속도/가속도 스케일링 팩터를 조정해야 합니다.

### CIRC 입력 매개변수 (`moveit_msgs::MotionPlanRequest`)[](<pilz_industrial_motion_planner.md#circ-input-parameters-in-moveit-msgs-motionplanrequest> "Link to this heading")

  * `planner_id`: `"CIRC"`

  * `group_name`: 계획 그룹의 이름

  * `max_velocity_scaling_factor`: 최대 카테시안 직선/회전 속도의 스케일링 팩터

  * `max_acceleration_scaling_factor`: 최대 카테시안 직선/회전 가속도/감속의 스케일링 팩터

  * `start_state/joint_state/(name, position and velocity`: 시작 상태의 조인트 이름/위치.

  * `goal_constraints` (목표는 조인트 공간 또는 카테시안 공간에서 주어질 수 있음)

    * 조인트 공간에서의 목표인 경우

      * `goal_constraints/joint_constraints/joint_name`: 목표 조인트 이름

      * `goal_constraints/joint_constraints/position`: 목표 조인트 위치

    * 카테시안 공간에서의 목표인 경우

      * `goal_constraints/position_constraints/header/frame_id`: 이 데이터와 연결된 프레임

      * `goal_constraints/position_constraints/link_name`: 목표 링크 이름

      * `goal_constraints/position_constraints/constraint_region`: 목표 점의 경계 부피

      * `goal_constraints/position_constraints/target_point_offset`: (링크 프레임에서의) 목표 링크上的 목표 점에 대한 오프셋(선택 사항)

  * `path_constraints` (중간/중심 점의 위치)

    * `path_constraints/name`: 중간 또는 중심

    * `path_constraints/position_constraints/constraint_region/primitive_poses/point`: 점의 위치




### CIRC 계획 결과 (`moveit_msg::MotionPlanResponse`)[](<pilz_industrial_motion_planner.md#circ-planning-result-in-moveit-msg-motionplanresponse> "Link to this heading")

  * `trajectory_start`: 계획된 궤적의 첫 번째 로봇 상태

  * `trajectory/joint_trajectory/joint_names`: 생성된 조인트 궤적의 조인트 이름 목록

  * `trajectory/joint_trajectory/points/(positions,velocities,accelerations,time_from_start)`: 생성된 웨이포인트 목록. 각 점에는 모든 조인트의 위치/속도/가속도(조인트 이름과 동일한 순서)와 시작부터의 시간이 포함됩니다. 마지막 점은 속도와 가속도가 0이 됩니다.

  * `group_name`: 계획 그룹의 이름

  * `error_code/val`: 모션 계획의 오류 코드




## 예제[](<pilz_industrial_motion_planner.md#examples> "Link to this heading")

다음 명령을 실행하면
    
    
    ros2 launch moveit_resources_panda_moveit_config demo.launch.py
    

RViz 모션 플래닝 패널을 통해 플래너와 상호작용할 수 있습니다.

![rviz 그림](../../../_images/rviz_planner.png)

MoveGroup 인터페이스를 통해 플래너를 사용하려면 [MoveGroup 인터페이스 C++ 예제](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/pilz_industrial_motion_planner/src/pilz_move_group.cpp>)를 참조하십시오. 이를 실행하려면 별도의 터미널에서 다음 명령을 실행하십시오:
    
    
    ros2 launch moveit2_tutorials pilz_moveit.launch.py
    ros2 run moveit2_tutorials pilz_move_group
    

MoveIt 태스크 생성기를 통해 플래너를 사용하려면 [MoveIt 태스크 생성기 C++ 예제](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/pilz_industrial_motion_planner/src/pilz_mtc.cpp>)를 참조하십시오. 이를 실행하려면 별도의 터미널에서 다음 명령을 실행하십시오:
    
    
    ros2 launch moveit2_tutorials mtc_demo.launch.py
    ros2 launch moveit2_tutorials pilz_mtc.launch.py
    

## 플래너 사용[](<pilz_industrial_motion_planner.md#using-the-planner> "Link to this heading")

_pilz_industrial_motion_planner::CommandPlanner_은 MoveIt 모션 계획 파이프라인으로 제공되므로, MoveIt을 사용하는 모든 다른 조작기와 함께 사용할 수 있습니다. 플러그인을 로드하려면 `move_group` 노드가 시작되기 전에 파라미터 `/move_group/<pipeline_name>/planning_plugins`를 `[pilz_industrial_motion_planner/CommandPlanner]`로 설정해야 합니다. 예를 들어, [panda_moveit_config 패키지](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config>)에는 다음과 같이 `pilz_industrial_motion_planner` 파이프라인이 설정되어 있습니다:
    
    
    ros2 param get /move_group pilz_industrial_motion_planner.planning_plugins
    
    문자열 값은: pilz_industrial_motion_planner/CommandPlanner
    

명령 플래너를 사용하려면 카테시안 제한을 정의해야 합니다. 제한은 `<robot_description>_planning` 네임스페이스 하에 있어야 하며, 여기서 `<robot_description>`은 URDF가 로드된 매개변수 이름을 의미합니다. 예를 들어, URDF가 `/robot_description`에 로드된 경우 카테시안 제한은 `/robot_description_planning`에 정의되어야 합니다.

`*_moveit_config` 패키지에서 `pilz_cartesian_limits.yaml` 파일을 사용하여 이를 설정할 수 있습니다. 이 파일의 예시는 [panda_moveit_config](<https://github.com/moveit/moveit_resources/blob/ros2/panda_moveit_config/config/pilz_cartesian_limits.yaml>)에서 확인할 수 있습니다.

제한이 올바르게 설정되었는지 확인하려면 `move_group` 노드의 매개변수를 확인할 수 있습니다. 예를 들어,
    
    
    ros2 param list /move_group --filter .*cartesian_limits
    
    /move_group:
        robot_description_planning.cartesian_limits.max_rot_vel
        robot_description_planning.cartesian_limits.max_trans_acc
        robot_description_planning.cartesian_limits.max_trans_dec
        robot_description_planning.cartesian_limits.max_trans_vel
    

## 여러 세그먼트의 시퀀스[](<pilz_industrial_motion_planner.md#sequence-of-multiple-segments> "Link to this heading")

여러 궤적을 연결하고 한 번에 계획하려면 시퀀스 기능을 사용할 수 있습니다.これにより、計画のオーバーヘッドが削減され、中間点で停止することなく事前に記述されたパスをたどることができます。

**注意:** シーケンスのコマンドの計画が失敗した場合、シーケンス内のすべてのコマンドは実行されません。

**注意:** シーケンスのコマンドには、複数のグループ（例: "マニピュレーター"、"グリッパー"）のコマンドを含めることができます。

### ユーザーインターフェースのシーケンス機能[](<pilz_industrial_motion_planner.md#user-interface-sequence-capability> "Link to this heading")

特殊なMoveIt機能として知られる[command list manager](<https://github.com/moveit/moveit2/blob/main/moveit_planners/pilz_industrial_motion_planner/include/pilz_industrial_motion_planner/command_list_manager.hpp>)は、`moveit_msgs::msg::MotionSequenceRequest`を入力として取ります。このリクエストには、上記で説明した後の目標のリストと、追加の`blend_radius`パラメータが含まれます。与えられた`blend_radius`（メートル単位）がゼロより大きい場合、対応する軌道は次の目標と結合され、ロボットが現在の目標で停止しないようにします。TCPが目標よりも`blend_radius`以内に近づくと、次の目標に向かって移動することが許可されます。現在の目標の周りの球体から離れると、ブレンドなしで移動していた場合の軌道に戻ります。

![ブレンド図](../../../_images/blend_radius.png)

実装詳細は[PDFとして利用可能](<https://github.com/moveit/moveit2/blob/main/moveit_planners/pilz_industrial_motion_planner/doc/MotionBlendAlgorithmDescription.pdf>)です。

### `MotionSequenceRequest`の制限[](<pilz_industrial_motion_planner.md#restrictions-for-motionsequencerequest> "Link to this heading")

  * 最初の目標のみが開始状態を持つことができます。その後の目標は、前の目標から開始します。

  * 連続する2つの`blend_radius`の球体は重ならない必要があります。`blend_radius`(i) + `blend_radius`(i+1)は、目標間の距離より小さなければなりません。




### サービスインターフェース[](<pilz_industrial_motion_planner.md#service-interface> "Link to this heading")

サービス`plan_sequence_path`は、`moveit_msgs::msg::MotionSequenceRequest`のジョイント軌道を生成し、ユーザーに返却します（実行は行われません）。

`MoveGroupSequenceService`および`MoveGroupSequenceAction`を使用するには、[Pilz モーション プランナー シーケンス例](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/pilz_industrial_motion_planner/src/pilz_sequence.cpp>)を参照してください。これを実行するには、別々のターミナル에서 다음 명령을 실행하십시오:
    
    
    ros2 launch moveit2_tutorials pilz_moveit.launch.py
    ros2 run moveit2_tutorials pilz_sequence
    

このサービスとアクションのために、`move_group`の起動ファイルを変更して、これらのPilz モーション プランナーの機能を含める必要があります。代わりに使用される新しい[`pilz_moveit.launch.py`](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/pilz_industrial_motion_planner/launch/pilz_moveit.launch.py>)は以下の通りです:
    
    
    moveit_config = (
       MoveItConfigsBuilder("moveit_resources_panda")
       .robot_description(file_path="config/panda.urdf.xacro")
       .trajectory_execution(file_path="config/gripper_moveit_controllers.yaml")
       .planning_scene_monitor(
          publish_robot_description=True, publish_robot_description_semantic=True
       )
       .planning_pipelines(
          pipelines=["pilz_industrial_motion_planner"]
       )
       .to_moveit_configs()
    )
    
    # Pilz Industrial Motion Planner MoveGroupSequenceActionおよびMoveGroupSequenceServiceサーバーを起動
    move_group_capabilities = {
       "capabilities": "pilz_industrial_motion_planner/MoveGroupSequenceAction pilz_industrial_motion_planner/MoveGroupSequenceService"
    }
    

[`pilz_sequence.cpp`ファイル](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/pilz_industrial_motion_planner/src/pilz_sequence.launch.py>)は、順番に到達する2つのターゲットポーズを作成します。
    
    
    // ----- モーションシーケンスアイテム 1
    // MotionSequenceItemを作成
    moveit_msgs::msg::MotionSequenceItem item1;
    
    // ポーズブレンド半径を設定
    item1.blend_radius = 0.1;
    
    // MotionSequenceItemの設定
    item1.req.group_name = PLANNING_GROUP;
    item1.req.planner_id = "LIN";
    item1.req.allowed_planning_time = 5.0;
    item1.req.max_velocity_scaling_factor = 0.1;
    item1.req.max_acceleration_scaling_factor = 0.1;
    
    moveit_msgs::msg::Constraints constraints_item1;
    moveit_msgs::msg::PositionConstraint pos_constraint_item1;
    pos_constraint_item1.header.frame_id = "world";
    pos_constraint_item1.link_name = "panda_hand";
    
    // ターゲットポーズを設定
    auto target_pose_item1 = [] {
       geometry_msgs::msg::PoseStamped msg;
       msg.header.frame_id = "world";
       msg.pose.position.x = 0.3;
       msg.pose.position.y = -0.2;
       msg.pose.position.z = 0.6;
       msg.pose.orientation.x = 1.0;
       msg.pose.orientation.y = 0.0;
       msg.pose.orientation.z = 0.0;
       msg.pose.orientation.w = 0.0;
       return msg;
    } ();
    item1.req.goal_constraints.push_back(kinematic_constraints::constructGoalConstraints("panda_link8", target_pose_item1));
    

サービスクライアントを初期化する必要があります:
    
    
    // MoveGroupSequenceサービスクライアント
    using GetMotionSequence = moveit_msgs::srv::GetMotionSequence;
    auto service_client = node->create_client<GetMotionSequence>("/plan_sequence_path");
    
    // アクションサーバーが起動していることを確認
    while (!service_client->wait_for_service(std::chrono::seconds(10)))
    {
       RCLCPP_WARN(LOGGER, "Waiting for service /plan_sequence_path to be available...");
    }
    

その後、リクエストを作成します:
    
    
    // リクエストを作成
    auto service_request = std::make_shared<GetMotionSequence::Request>();
    service_request->request.items.push_back(item1);
    service_request->request.items.push_back(item2);
    

サービス呼び出しが完了すると、メソッド`future.wait_for(timeout_duration)`は、指定された`timeout_duration`が経過するか、結果が利用可能になるまでブロックします。いずれか早い方になります。戻り値は結果の状態を示します。この処理は、futureが準備できるまで毎秒行われます。
    
    
    // サービスを呼び出し、結果を処理
    auto service_future = service_client->async_send_request(service_request);
    
    // 軌道を描画する関数
    auto const draw_trajectory_tool_path =
       [&moveit_visual_tools, jmg = move_group_interface.getRobotModel()->getJointModelGroup("panda_arm")](
          auto const& trajectories) {
       for (const auto& trajectory : trajectories) {
          moveit_visual_tools.publishTrajectoryLine(trajectory, jmg);
       }
    };
    
    // 結果を待機
    std::future_status service_status;
    do
    {
       switch (service_status = service_future.wait_for(std::chrono::seconds(1)); service_status)
       {
          case std::future_status::deferred:
          RCLCPP_ERROR(LOGGER, "Deferred");
          break;
          case std::future_status::timeout:
          RCLCPP_INFO(LOGGER, "Waiting for trajectory plan...");
          break;
          case std::future_status::ready:
          RCLCPP_INFO(LOGGER, "Service ready!");
          break;
       }
    } while (service_status != std::future_status::ready);
    

futureの応答は`future.get()`メソッドで読み取ります。
    
    
    auto service_response = service_future.get();
    if (service_response->response.error_code.val == moveit_msgs::msg::MoveItErrorCodes::SUCCESS)
    {
       RCLCPP_INFO(LOGGER, "Planning successful");
    
       // 計画された軌道にアクセス
       auto trajectory = service_response->response.planned_trajectories;
       draw_trajectory_tool_path(trajectory);
       moveit_visual_tools.trigger();
    }
    else
    {
       RCLCPP_ERROR(LOGGER, "Planning failed with error code: %d", service_response->response.error_code.val);
    
       rclcpp::shutdown();
       return 0;
    }
    

この場合、計画された軌道が描画されます。最初と第二の軌道に対して、ブレンド半径が0と0.1である場合の比較は以下の通りです。

![軌道比較](../../../_images/trajectory_comparison.jpeg)

### アクションインターフェース[](<pilz_industrial_motion_planner.md#action-interface> "Link to this heading")

`MoveGroup`アクションインターフェースと同様に、ユーザーはアクションサーバー`/sequence_move_group`を通じて`moveit_msgs::MotionSequenceRequest`を計画および実行できます。

一点だけ、`MoveGroupSequenceAction`は標準のMoveGroup機能と異なります。ロボットがすでに目標位置にある場合でも、パスはまだ実行されます。基盤となるPlannerManagerは、個々の`moveit_msgs::msg::MotionPlanRequest`の制約がすでに満たされているかどうかを確認できますが、`MoveGroupSequenceAction`機能はこのようなチェックを実装していません。これにより、円形またはそれに相当するパスでの移動を許可します。

アクションクライアントを初期化する必要があります:
    
    
    // MoveGroupSequenceアクションクライアント
    using MoveGroupSequence = moveit_msgs::action::MoveGroupSequence;
    auto action_client = rclcpp_action::create_client<MoveGroupSequence>(node, "/sequence_move_group");
    
    // アクションサーバーが起動していることを確認
    if (!action_client->wait_for_action_server(std::chrono::seconds(10)))
    {
       RCLCPP_ERROR(LOGGER, "Error waiting for action server /sequence_move_group");
       return -1;
    }
    

その後、リクエストを作成します:
    
    
    // MotionSequenceRequestを作成
    moveit_msgs::msg::MotionSequenceRequest sequence_request;
    sequence_request.items.push_back(item1);
    sequence_request.items.push_back(item2);
    

ゴールとプランニングオプションを設定します。ゴール応答コールバックと結果コールバックも含めることができます。
    
    
    // アクションゴールを作成
    auto goal_msg = MoveGroupSequence::Goal();
    goal_msg.request = sequence_request;
    
    // プランニングオプション
    goal_msg.planning_options.planning_scene_diff.is_diff = true;
    goal_msg.planning_options.planning_scene_diff.robot_state.is_diff = true;
    // goal_msg.planning_options.plan_only = true; // 軌道のみを計画する場合はコメントを解除
    

最後に、ゴールリクエストを送信し、応答を待機します:
    
    
    // アクションゴールを送信
    auto goal_handle_future = action_client->async_send_goal(goal_msg, send_goal_options);
    
    // 結果を取得
    auto action_result_future = action_client->async_get_result(goal_handle_future.get());
    
    // 結果を待機
    std::future_status action_status;
    do
    {
       switch (action_status = action_result_future.wait_for(std::chrono::seconds(1)); action_status)
       {
          case std::future_status::deferred:
          RCLCPP_ERROR(LOGGER, "Deferred");
          break;
          case std::future_status::timeout:
          RCLCPP_INFO(LOGGER, "Executing trajectory...");
          break;
          case std::future_status::ready:
          RCLCPP_INFO(LOGGER, "Action ready!");
          break;
       }
    } while (action_status != std::future_status::ready);
    
    if (action_result_future.valid())
    {
       auto result = action_result_future.get();
       RCLCPP_INFO(LOGGER, "Action completed. Result: %d", static_cast<int>(result.code));
    }
    else
    {
       RCLCPP_ERROR(LOGGER, "Action couldn't be completed.");
    }
    

 motionの実行中に中지止가 필요한 경우、次のように 액션을 취소할 수 있습니다:
    
    
    auto future_cancel_motion = client->async_cancel_goal(goal_handle_future_new.get());
    
