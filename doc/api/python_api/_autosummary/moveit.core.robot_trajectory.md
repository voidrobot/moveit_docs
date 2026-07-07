---
source: https://moveit.picknik.ai/main/doc/api/python_api/_autosummary/moveit.core.robot_trajectory.html
---

# moveit.core.robot_trajectory[](<moveit.core.robot_trajectory.md#module-moveit.core.robot_trajectory> "Link to this heading")

Classes

[`RobotTrajectory`](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory> "moveit.core.robot_trajectory.RobotTrajectory") | 이동 경로의 웨이포인트 시퀀스와 이들 웨이포인트 사이의 지속 시간을 유지합니다.  
---|---  
  
_class _moveit.core.robot_trajectory.RobotTrajectory[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory> "Link to this definition")
    

이동 경로의 웨이포인트 시퀀스와 이들 웨이포인트 사이의 지속 시간을 유지합니다.

apply_ruckig_smoothing()[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.apply_ruckig_smoothing> "Link to this definition")
    

경로에 Ruckig 평활화 알고리즘을 적용합니다.

매개변수:
    

  * **velocity_scaling_factor** (_float_) – 속도 스케일링 요소.

  * **acceleration_scaling_factor** (_float_) – 가속도 스케일링 요소.

  * **mitigate_overshoot** (_bool_) – 평활화 중 오버슈트를 완화할지 여부(기본값: false).

  * **overshoot_threshold** (_float_) – 평활화 중 허용되는 최대 오버슈트(기본값: 0.01).



반환값:
    

_bool_ – 경로가 성공적으로 재타이밍된 경우 true, 그렇지 않은 경우 false.

apply_totg_time_parameterization()[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.apply_totg_time_parameterization> "Link to this definition")
    

Time-Optimal Trajectory Generation (TOTG) 알고리즘을 사용하여 경로에 시간 매개변수화를 추가합니다.

매개변수:
    

  * **velocity_scaling_factor** (_float_) – 속도 스케일링 요소.

  * **acceleration_scaling_factor** (_float_) – 가속도 스케일링 요소.

  * **path_tolerance** (_float_) – 시간 매개변수화에 사용할 경로 허용 오차(기본값: 0.1).

  * **resample_dt** (_float_) – 시간 매개변수화에 사용할 시간 단계(기본값: 0.1).

  * **min_angle_change** (_float_) – 시간 매개변수화에 사용할 최소 각도 변화(기본값: 0.001).



반환값:
    

_bool_ – 경로가 성공적으로 재타이밍된 경우 true, 그렇지 않은 경우 false.

_property _average_segment_duration[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.average_segment_duration> "Link to this definition")
    

경로의 구간 평균 지속 시간.

유형:
    

float

_property _duration[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.duration> "Link to this definition")
    

경로의 전체 지속 시간.

유형:
    

float

get_robot_trajectory_msg()[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.get_robot_trajectory_msg> "Link to this definition")
    

경로를 moveit_msgs.msg.RobotTrajectory 메시지 형태로 반환합니다.

매개변수:
    

**joint_filter** (_list[string]_) – 메시지 생성 시 고려할 관절 목록. 비어 있는 경우 모든 관절을 사용합니다.

반환값:
    

_moveit_msgs.msg.RobotTrajectory_ – ROS 경로 메시지.

get_waypoint_durations()[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.get_waypoint_durations> "Link to this definition")
    

경로에서 이전 웨이포인트로부터의 지속 시간을 반환합니다.

반환값:
    

_list of float_ – 경로의 각 웨이포인트에 대한 이전 웨이포인트로부터의 지속 시간 목록.

_property _joint_model_group_name[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.joint_model_group_name> "Link to this definition")
    

이 경로가 적용되는 조인트 모델 그룹의 이름.

유형:
    

str

_property _robot_model[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.robot_model> "Link to this definition")
    

이 경로가 적용되는 로봇 모델.

유형:
    

`moveit_py.core.RobotModel`

set_robot_trajectory_msg()[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.set_robot_trajectory_msg> "Link to this definition")
    

moveit_msgs.msg.RobotTrajectory 메시지에서 경로를 설정합니다.

매개변수:
    

  * **robot_state** (`moveit_py.core.RobotState`) – 참조 로봇 시작 상태.

  * **msg** (_moveit_msgs.msg.RobotTrajectory_) – ROS 로봇 경로 메시지.




unwind()[](<moveit.core.robot_trajectory.md#moveit.core.robot_trajectory.RobotTrajectory.unwind> "Link to this definition")
    

경로를 언와인드(뒤로 감기)합니다.
