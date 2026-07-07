---
source: https://moveit.picknik.ai/main/doc/api/python_api/_autosummary/moveit.core.robot_model.html
---

# moveit.core.robot_model[](<moveit.core.robot_model.md#module-moveit.core.robot_model> "이 항목 링크")

클래스

[`JointModelGroup`](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup> "moveit.core.robot_model.JointModelGroup") | 로봇 모델의 일부인 조인트 그룹의 표현.  
---|---  
[`RobotModel`](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel> "moveit.core.robot_model.RobotModel") | 운동학 모델의 표현.  
[`VariableBounds`](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds> "moveit.core.robot_model.VariableBounds") |   
  
_class _moveit.core.robot_model.JointModelGroup[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup> "이 정의 링크")
    

로봇 모델의 일부인 조인트 그룹의 표현.

_property _active_joint_model_bounds[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.active_joint_model_bounds> "이 정의 링크")
    

_property _active_joint_model_names[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.active_joint_model_names> "이 정의 링크")
    

_property _eef_name[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.eef_name> "이 정의 링크")
    

_property _joint_model_names[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.joint_model_names> "이 정의 링크")
    

그룹의 조인트 모델 이름.

유형:
    

list[str]

_property _link_model_names[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.link_model_names> "이 정의 링크")
    

_property _name[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.name> "이 정의 링크")
    

조인트 모델 그룹의 이름.

유형:
    

str

satisfies_position_bounds()[](<moveit.core.robot_model.md#moveit.core.robot_model.JointModelGroup.satisfies_position_bounds> "이 정의 링크")
    

_class _moveit.core.robot_model.RobotModel[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel> "이 정의 링크")
    

운동학 모델의 표현.

_property _end_effectors[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.end_effectors> "이 정의 링크")
    

TODO

get_joint_model_group()[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.get_joint_model_group> "이 정의 링크")
    

이름으로 조인트 모델 그룹 인스턴스를 가져옵니다. :Parameters: **joint_model_group_name** (_str_) – 반환할 조인트 모델 그룹의 이름.

Returns:
    

`moveit_py.core.JointModelGroup` – joint_model_group_name 매개변수에 해당하는 조인트 모델 그룹 인스턴스.

get_model_info()[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.get_model_info> "이 정의 링크")
    

로봇 모델과 관련된 정보의 요약이 포함된 형식화된 문자열을 가져옵니다. :returns: _str_ – 일반적인 로봇 모델 정보를 포함하는 형식화된 문자열.

has_joint_model_group()[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.has_joint_model_group> "이 정의 링크")
    

로봇 모델에 지정된 이름을 가진 조인트 모델 그룹이 존재하는지 확인합니다. :returns: _bool_ – 조인트 모델 그룹이 존재하면 true.

_property _joint_model_group_names[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.joint_model_group_names> "이 정의 링크")
    

로봇 모델의 조인트 모델 그룹 이름.

유형:
    

list of str

_property _joint_model_groups[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.joint_model_groups> "이 정의 링크")
    

로봇 모델에서 사용 가능한 조인트 모델 그룹.

유형:
    

list of moveit_py.core.JointModelGroup

_property _model_frame[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.model_frame> "이 정의 링크")
    

`moveit_py.core.RobotState`를 사용할 때 이 모델의 변환이 계산되는 프레임을 가져옵니다. 이 프레임은 루트 조인트에 따라 달라지며, SRDF에서 추출하거나 루트 링크의 이름으로 간주됩니다.

유형:
    

str

_property _name[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.name> "이 정의 링크")
    

로봇 모델의 이름.

유형:
    

str

_property _root_joint_name[](<moveit.core.robot_model.md#moveit.core.robot_model.RobotModel.root_joint_name> "이 정의 링크")
    

루트 조인트의 이름.

유형:
    

str

_class _moveit.core.robot_model.VariableBounds[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds> "이 정의 링크")
    

_property _acceleration_bounded[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.acceleration_bounded> "이 정의 링크")
    

_property _jerk_bounded[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.jerk_bounded> "이 정의 링크")
    

_property _max_acceleration[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.max_acceleration> "이 정의 링크")
    

_property _max_jerk[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.max_jerk> "이 정의 링크")
    

_property _max_position[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.max_position> "이 정의 링크")
    

_property _max_velocity[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.max_velocity> "이 정의 링크")
    

_property _min_acceleration[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.min_acceleration> "이 정의 링크")
    

_property _min_jerk[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.min_jerk> "이 정의 링크")
    

_property _min_position[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.min_position> "이 정의 링크")
    

_property _min_velocity[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.min_velocity> "이 정의 링크")
    

_property _position_bounded[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.position_bounded> "이 정의 링크")
    

_property _velocity_bounded[](<moveit.core.robot_model.md#moveit.core.robot_model.VariableBounds.velocity_bounded> "이 정의 링크")
    
