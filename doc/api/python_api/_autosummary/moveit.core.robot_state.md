---
source: https://moveit.picknik.ai/main/doc/api/python_api/_autosummary/moveit.core.robot_state.html
---

# moveit.core.robot_state[](<moveit.core.robot_state.md#module-moveit.core.robot_state> "링크를 이 제목으로 연결")

함수

[`robotStateToRobotStateMsg`](<moveit.core.robot_state.md#moveit.core.robot_state.robotStateToRobotStateMsg> "moveit.core.robot_state.robotStateToRobotStateMsg") |   
---|---  
  
클래스

[`RobotState`](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState> "moveit.core.robot_state.RobotState") | 로봇의 상태 표현.  
---|---  
  
_class _moveit.core.robot_state.RobotState[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState> "이 정의를 위한 링크")
    

로봇의 상태 표현. 최하위 수준에서 상태는 변수의 집합입니다. 각 변수는 이름과 함께 위치, 속도, 가속도 및 힘이 연결될 수 있습니다. 효율성을 위해 힘과 가속도는 메모리 영역을 공유하므로(같은 상태에서 가속도와 힘을 모두 설정하면 작동하지 않을 수 있음), 하나의 자유도를 가진 관절은 하나의 변수에 대응되며, 여러 자유도를 가진 관절은 여러 변수에 대응됩니다. 변수 수준, JointModel 수준(참조: JointModel), JointModelGroup 수준(참조: JointModelGroup)에서 작업이 허용됩니다. 효율성 때문에 상태는 게을러진 방식으로 기구학을 계산합니다. 이는 상태의 update() 함수가 호출되지 않은 경우 문제가 발생할 수 있습니다.

clear_attached_bodies()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.clear_attached_bodies> "이 정의를 위한 링크")
    

접힌 물체 모두를 지웁니다. PlanningScene 인스턴스를 통해서만 객체를 붙일 수 있습니다. 이 메서드를 사용하면 이 RobotState 인스턴스와 연결된 연결된 객체를 제거할 수 있습니다.

_property _dirty[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.dirty> "이 정의를 위한 링크")
    

로봇 상태가 더러운 경우 True입니다.

유형:
    

bool

get_frame_transform()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_frame_transform> "이 정의를 위한 링크")
    

모델 프레임(모델 루트)에서 frame_id로 식별된 프레임까지의 변환 행렬을 반환합니다. frame_id를 찾을 수 없는 경우, frame_found은 false로 설정되고 항등 변환이 반환됩니다. 이 메서드는 로봇 상태 내에서 정의된 프레임에만 제한되며 충돌 세계의 충돌 객체는 포함되지 않습니다. 충돌 세계 객체에 대해서는 PlanningScene.getFrameTransform 메서드를 사용하세요.

매개변수:
    

**frame_id** (_str_) – 변환을 가져올 프레임의 ID.

반환값:
    

`numpy.ndarray` – 모델 프레임에서 frame_id로 식별된 프레임까지의 변환 행렬.

get_global_link_transform()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_global_link_transform> "이 정의를 위한 링크")
    

지정된 링크의 전역 프레임에서의 변환을 반환합니다.

매개변수:
    

**link_name** (_str_) – 변환을 가져올 링크의 이름.

반환값:
    

`numpy.ndarray` – 지정된 링크의 전역 프레임에서의 변환.

get_jacobian()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_jacobian> "이 정의를 위한 링크")
    

지정된 그룹의 마지막 링크를 기준으로 자코비안을 계산합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 자코비안을 계산할 joint model 그룹의 이름.

  * **reference_point_position** (`numpy.ndarray`) – 링크 프레임에서의 기준점 위치.



반환값:
    

`numpy.ndarray` – 기준점을 기준으로 지정된 그룹의 자코비안.

예외:
    

**Exception** – 그룹이 체인이 아닌 경우.

주어진 링크의 특정 점을 기준으로, 지정된 그룹에 대한 자코비안을 계산합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 자코비안을 계산할 joint model 그룹의 이름.

  * **link_name** (_str_) – 자코비안을 계산할 링크 모델의 이름.

  * **reference_point_position** (`numpy.ndarray`) – 링크 프레임에서의 기준점 위치.

  * **use_quaternion_representation** (_bool_) – true인 경우, 자코비안은 쿼터니언 표현을 사용하고, false인 경우 기본적으로 오일러 각도 표현을 사용합니다.



반환값:
    

`numpy.ndarray` – 기준점을 기준으로 지정된 그룹의 자코비안.

get_joint_group_accelerations()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_joint_group_accelerations> "이 정의를 위한 링크")
    

주어진 그룹에 대해, 그룹을 구성하는 변수의 가속도 값을 가져옵니다.

매개변수:
    

**joint_model_group_name** (_str_) – 가속도를 복사할 joint model 그룹의 이름.

반환값:
    

`numpy.ndarray` – joint model 그룹의 관절 가속도.

get_joint_group_positions()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_joint_group_positions> "이 정의를 위한 링크")
    

주어진 그룹에 대해, 그룹을 구성하는 변수의 위치 값을 가져옵니다.

매개변수:
    

**joint_model_group_name** (_str_) – 위치를 복사할 joint model 그룹의 이름.

반환값:
    

`numpy.ndarray` – joint model 그룹의 관절 위치.

get_joint_group_velocities()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_joint_group_velocities> "이 정의를 위한 링크")
    

주어진 그룹에 대해, 그룹을 구성하는 변수의 속도 값을 가져옵니다.

매개변수:
    

**joint_model_group_name** (_str_) – 속도를 복사할 joint model 그룹의 이름.

반환값:
    

`numpy.ndarray` – joint model 그룹의 관절 속도.

get_pose()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.get_pose> "이 정의를 위한 링크")
    

로봇 모델에 정의된 링크의 포즈를 가져옵니다.

매개변수:
    

**link_name** (_str_) – 포즈를 가져올 링크의 이름.

반환값:
    

_geometry_msgs.msg.Pose_ – 링크의 포즈를 포함하는 ROS 기하 메시지.

_property _joint_accelerations[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.joint_accelerations> "이 정의를 위한 링크")
    

_property _joint_efforts[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.joint_efforts> "이 정의를 위한 링크")
    

_property _joint_positions[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.joint_positions> "이 정의를 위한 링크")
    

_property _joint_velocities[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.joint_velocities> "이 정의를 위한 링크")
    

_property _robot_model[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.robot_model> "이 정의를 위한 링크")
    

이 로봇 상태와 연결된 로봇 모델 인스턴스.

유형:
    

`moveit_py.core.RobotModel`

set_from_ik()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_from_ik> "이 정의를 위한 링크")
    

지정된 그룹에 대한 역기구학을 풀어서 결과 상태를 로봇의 상태로 설정합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 상태를 설정할 joint model 그룹의 이름.

  * **geometry_pose** (_geometry_msgs.msg.Pose_) – 역기구학을 풀 끝 effector의 포즈.

  * **tip_name** (_str_) – 끝 effector의 끝이 되는 링크의 이름.

  * **timeout** (_float_) – IK 솔루션을 찾기 위해 기다릴 시간 양.




set_joint_group_accelerations()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_joint_group_accelerations> "이 정의를 위한 링크")
    

지정된 joint model 그룹의 관절 가속도를 설정합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 가속도를 설정할 joint model 그룹의 이름.

  * **acceleration_values** (`numpy.ndarray`) – joint model 그룹의 관절 가속도.




set_joint_group_active_positions()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_joint_group_active_positions> "이 정의를 위한 링크")
    

지정된 joint model 그룹의 관절의 활성 위치를 설정합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 활성 위치를 설정할 joint model 그룹의 이름.

  * **position_values** (`numpy.ndarray`) – joint model 그룹의 관절 위치.




set_joint_group_positions()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_joint_group_positions> "이 정의를 위한 링크")
    

지정된 joint model 그룹의 관절 위치를 설정합니다.

매개변수:
    

  * **joint_model_group_name** (_str_)

  * **position_values** (`numpy.ndarray`) – joint model 그룹의 관절 위치.




set_joint_group_velocities()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_joint_group_velocities> "이 정의를 위한 링크")
    

지정된 joint model 그룹의 관절 속도를 설정합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 속도를 설정할 joint model 그룹의 이름.

  * **velocity_values** (`numpy.ndarray`) – joint model 그룹의 관절 속도.




set_to_default_values()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_to_default_values> "이 정의를 위한 링크")
    

모든 관절을 기본 위치로 설정합니다. 기본 위치는 0이며,それが境界内にない場合は最小値と最大値の中間になります。

SRDF에 정의된 위치 이름으로 그룹의 관절을 설정합니다.

매개변수:
    

  * **joint_model_group** (`moveit_py.core.JointModelGroup`) – 기본 값을 설정할 joint model 그룹.

  * **name** (_str_) – 로봇 모델 SRDF에 정의된 사전 정의된 상태의 이름.




SRDF에 정의된 위치 이름으로 그룹의 관절을 설정합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 기본 값을 설정할 joint model 그룹의 이름.

  * **name** (_str_) – 로봇 모델 SRDF에 정의된 사전 정의된 상태의 이름.




set_to_random_positions()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.set_to_random_positions> "이 정의를 위한 링크")
    

모든 관절을 기본 범위 내의 무작위 위치로 설정합니다.

주어진 joint model 그룹의 모든 관절을 기본 범위 내의 무작위 위치로 설정합니다.

매개변수:
    

**joint_model_group** (`moveit_py.core.JointModelGroup`) – 무작위 값을 설정할 joint model 그룹.

_property _state_info[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.state_info> "이 정의를 위한 링크")
    

로봇 상태의 상태 정보.

유형:
    

str

_property _state_tree[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.state_tree> "이 정의를 위한 링크")
    

로봇 상태의 상태 트리를 나타냅니다.

유형:
    

str

update()[](<moveit.core.robot_state.md#moveit.core.robot_state.RobotState.update> "이 정의를 위한 링크")
    

상태 변환을 업데이트합니다.

매개변수:
    

  * **force** (_bool_) – true인 경우, 변환을 처음부터 강제로 업데이트합니다.

  * **category** (_str_) – 업데이트할 범주를 지정합니다. "All"은 모든 변환을 업데이트하며, "links_only" 및 "collisions_only"는 각각 링크 또는 충돌 변환만 업데이트하도록 보장합니다.




moveit.core.robot_state.robotStateToRobotStateMsg()[](<moveit.core.robot_state.md#moveit.core.robot_state.robotStateToRobotStateMsg> "이 정의를 위한 링크")
    
