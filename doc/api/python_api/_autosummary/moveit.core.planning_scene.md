---
source: https://moveit.picknik.ai/main/doc/api/python_api/_autosummary/moveit.core.planning_scene.html
---

# moveit.core.planning_scene[](<moveit.core.planning_scene.md#module-moveit.core.planning_scene> "Link to this heading")

Classes

[`PlanningScene`](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene> "moveit.core.planning_scene.PlanningScene") | 계획 인스턴스가 보는 환경의 표현.  
---|---  
  
_class _moveit.core.planning_scene.PlanningScene[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene> "Link to this definition")
    

계획 인스턴스가 보는 환경의 표현. 환경 기하학, 로봇 기하학 및 상태를 유지합니다.

_property _allowed_collision_matrix[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.allowed_collision_matrix> "Link to this definition")
    

apply_collision_object()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.apply_collision_object> "Link to this definition")
    

충돌 객체를 계획 씬에 적용합니다.

매개변수:
    

  * **object** (_moveit_msgs.msg.CollisionObject_) – 계획 씬에 적용할 충돌 객체입니다.

  * **color** (_moveit_msgs.msg.ObjectColor, optional_) – 충돌 객체의 색상. 지정되지 않은 경우 None으로 기본값이 설정됩니다.




check_collision()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.check_collision> "Link to this definition")
    

현재 상태가 충돌 중인지 확인하고, 필요한 경우 계산 전에 현재 상태의 충돌 변환을 업데이트합니다.

매개변수:
    

  * **collision_request** (`moveit_py.core.CollisionRequest`) – 사용할 충돌 요청입니다.

  * **collision_result** (`moveit_py.core.CollisionResult`) – 업데이트할 충돌 결과입니다.



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision_request ()**

  * **collision_result ()**

  * **state ()**



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision_request ()**

  * **collision_result ()**

  * **state ()**

  * **acm ()**



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

check_collision_unpadded()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.check_collision_unpadded> "Link to this definition")
    

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision_request ()**

  * **collision_result ()**



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision_request ()**

  * **collision_result ()**

  * **state ()**



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision_request ()**

  * **collision_result ()**

  * **state ()**

  * **acm ()**



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

check_self_collision()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.check_self_collision> "Link to this definition")
    

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision_request ()**

  * **collision_result ()**



반환값:
    

_bool_ – 상태가 충돌 중이면 true, 아니면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision request ()**

  * **collision_result ()**

  * **state ()**



반환값:
    

_bool_ – 상태가 자체 충돌 중이면 true, 아니면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **collision request ()**

  * **collision_result ()**

  * **state ()**

  * **acm()**



반환값:
    

_bool_ – 상태가 자체 충돌 중이면 true, 아니면 false입니다.

_property _current_state[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.current_state> "Link to this definition")
    

로봇의 현재 상태입니다.

유형:
    

`moveit_py.core.RobotState`

get_frame_transform()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.get_frame_transform> "Link to this definition")
    

프레임 ID에 해당하는 변환을 가져옵니다. ID가 링크 이름, 연결된 바디 ID 또는 충돌 객체인 경우 이를 알고 있습니다. 변환을 사용할 수 없는 경우 단위 행렬을 반환합니다.

매개변수:
    

**frame_id** (_str_) – 변환을 가져올 프레임 ID입니다.

반환값:
    

`numpy.ndarray` – 프레임 ID에 해당하는 변환입니다.

is_path_valid()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.is_path_valid> "Link to this definition")
    

주어진 경로가 유효한지 확인합니다. 각 상태는 유효성(충돌 회피 및 실행 가능성)에 대해 검사됩니다.

매개변수:
    

  * **trajectory** (`moveit_py.core.RobotTrajectory`) – 확인할 경로입니다.

  * **joint_model_group_name** (_str_) – 경로를 확인할 조인트 모델 그룹 이름입니다.

  * **verbose** (_bool_)

  * **invalid_index** (_list_)



반환값:
    

_bool_ – 경로가 유효하면 true, 아니면 false입니다.

is_state_colliding()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.is_state_colliding> "Link to this definition")
    

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **joint_model_group_name** (_str_) – 충돌을 확인할 그룹의 이름입니다.

  * **verbose** (_bool_) – true인 경우 충돌 중인 링크의 이름을 출력합니다.



반환값:
    

_bool_ – 로봇 상태가 충돌 중이면 true, 그렇지 않으면 false입니다.

로봇 상태가 충돌 중인지 확인합니다.

매개변수:
    

  * **robot_state** (`moveit_py.core.RobotState`) – 충돌을 확인할 로봇 상태입니다.

  * **joint_model_group_name** (_str_) – 충돌을 확인할 그룹의 이름입니다.

  * **verbose** (_bool_) – true인 경우 충돌 중인 링크의 이름을 출력합니다.



반환값:
    

_bool_ – 로봇 상태가 충돌 중이면 true, 그렇지 않으면 false입니다.

is_state_constrained()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.is_state_constrained> "Link to this definition")
    

로봇 상태가 전달된 제약 조건을 충족하는지 확인합니다.

매개변수:
    

  * **state** (_moveit_py.core.RobotState_) – 제약 조건을 확인할 로봇 상태입니다.

  * **constraints** (_moveit_msgs.msg.Constraints_) – 확인할 제약 조건입니다.

  * **verbose** (_bool_)



반환값:
    

_bool_ – 상태가 제약 조건을 충족하면 true, 아니면 false입니다.

is_state_valid()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.is_state_valid> "Link to this definition")
    
knows_frame_transform()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.knows_frame_transform> "Link to this definition")
    

프레임 ID에 대한 변환이 알려져 있는지 확인합니다. ID가 링크 이름, 연결된 바디 ID 또는 충돌 객체인 경우 이를 알고 있습니다.

매개변수:
    

  * **robot_state** (`moveit_py.core.RobotState`) – 확인할 로봇 상태입니다.

  * **frame_id** (_str_) – 확인할 프레임 ID입니다.



반환값:
    

_bool_ – 변환이 알려져 있으면 true, 그렇지 않으면 false입니다.

프레임 ID에 대한 변환이 알려져 있는지 확인합니다. ID가 링크 이름, 연결된 바디 ID 또는 충돌 객체인 경우 이를 알고 있습니다.

매개변수:
    

**frame_id** (_str_) – 확인할 프레임 ID입니다.

반환값:
    

_bool_ – 변환이 알려져 있으면 true, 그렇지 않으면 false입니다.

load_geometry_from_file()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.load_geometry_from_file> "Link to this definition")
    
> 파일의 CollisionObjects를 PlanningScene에 로드합니다

매개변수:
    

**file_path_and_name** (_str_) – CollisionObjects를 로드할 파일입니다.

반환값:
    

_bool_ – 파일에서 로드에 성공하면 true, 아니면 false입니다.

_property _name[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.name> "Link to this definition")
    

계획 씬의 이름입니다.

유형:
    

str

_property _planning_frame[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.planning_frame> "Link to this definition")
    

계획이 수행되는 프레임입니다.

유형:
    

str

_property _planning_scene_message[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.planning_scene_message> "Link to this definition")
    
process_attached_collision_object()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.process_attached_collision_object> "Link to this definition")
    

연결된 충돌 객체를 계획 씬에 적용합니다.

매개변수:
    

**object** (_moveit_msgs.msg.AttachedCollisionObject_) – 계획 씬에 적용할 연결된 충돌 객체입니다.

process_octomap()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.process_octomap> "Link to this definition")
    

옥토맵을 계획 씬에 적용합니다.

매개변수:
    
**octomap** (_moveit_msgs.msg.Octomap_) – 계획 씬에 적용할 옥토맵입니다.

process_planning_scene_world()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.process_planning_scene_world> "Link to this definition")
    
계획 씬 월드 메시지를 처리합니다.

매개변수:
    
**msg** (`moveit_msgs.msg.PlanningSceneWorld`) – 처리할 계획 씬 월드 메시지입니다.

remove_all_collision_objects()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.remove_all_collision_objects> "Link to this definition")
    
계획 씬에서 모든 충돌 객체를 제거합니다. 이 메서드는 연결된 충돌 객체를 제외한 모든 충돌 객체를 씬에서 제거합니다.

_property _robot_model[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.robot_model> "Link to this definition")
    
이 계획 씬과 연결된 로봇 모델입니다.

유형:
    
`moveit_py.core.RobotModel`

save_geometry_to_file()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.save_geometry_to_file> "Link to this definition")
    
> PlanningScene의 CollisionObjects를 파일에 저장합니다

매개변수:
    
**file_path_and_name** (_str_) – CollisionObjects를 저장할 파일입니다.

반환값:
    
_bool_ – 파일 저장에 성공하면 true, 아니면 false입니다.

set_current_state()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.set_current_state> "Link to this definition")
    
`moveit_msgs::msg::RobotState` 메시지를 사용하여 현재 상태를 설정합니다.

인수: robot_state (moveit_msgs.msg.RobotState): 현재 상태로 설정할 로봇 상태 메시지입니다.

`moveit::core::RobotState` 객체를 사용하여 현재 상태를 설정합니다.

인수: robot_state (moveit_py.core.RobotState): 현재 상태로 설정할 로봇 상태 객체입니다.

set_object_color()[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.set_object_color> "Link to this definition")
    
충돌 객체의 색상을 설정합니다.

매개변수:
    
  * **object_id** (_str_) – 색상을 설정할 충돌 객체의 ID입니다.

  * **color** (_std_msgs.msg.ObjectColor_) – 충돌 객체의 색상입니다.




_property _transforms[](<moveit.core.planning_scene.md#moveit.core.planning_scene.PlanningScene.transforms> "Link to this definition")
    
