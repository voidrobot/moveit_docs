---
source: https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/propagating_stages.html
---

# 전파 단계[](<propagating_stages.md#propagating-stages> "이 제목으로 연결")

전파 단계는 이웃 상태 중 하나에서 솔루션을 받아 문제를 해결한 다음, 반대쪽 이웃에게 결과를 전달합니다.

구현 방식에 따라 이 단계는 솔루션을 앞으로, 뒤로, 또는 양쪽으로 전달할 수 있습니다.

MTC는 다음과 같은 전파 단계를 제공합니다:

  * `ModifyPlanningScene`

  * `MoveRelative`

  * `MoveTo`

  * `FixCollisionObjects`




## ModifyPlanningScene[](<propagating_stages.md#modifyplanningscene> "이 제목으로 연결")

`ModifyPlanningScene` 단계는 로봇을 움직이지 않고 PlanningScene에 수정을 적용합니다.

기본적으로 이 단계는 양방향으로 결과를 전파합니다.

기본 비용 항목은 상수 0입니다.

이 단계는 다음 기능을 포함합니다:
 * 링크 간 충돌 검사 활성화 및 비활성화
 * 로봇 링크에 객체 연결 및 분리
 * scene에서 객체 생성 및 제거

객체 연결 예시 코드
    
    
    auto stage = std::make_unique<stages::ModifyPlanningScene>("attach object");
    stage->attachObject("object_name", "gripper_frame_name");
    

충돌 허용 예시 코드
    
    
    auto stage = std::make_unique<stages::ModifyPlanningScene>("Allow collision between object and gripper");
    stage->allowCollisions("object_name", "gripper_frame_name", true);
    

[ModifyPlanningScene API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1ModifyPlanningScene.html>).

## MoveRelative[](<propagating_stages.md#moverelative> "이 제목으로 연결")

`MoveRelative` 단계는 카테시안 움직임을 수행하는 데 사용됩니다.

기본적으로 이 단계는 양방향으로 결과를 전파합니다.

이 단계의 기본 계획 시간은 1.0s입니다.

기본 비용 항목은 경로 길이에 따라 달라집니다.

사용자가 설정해야 하는 속성[](<propagating_stages.md#id2> "이 테이블로 연결") 속성 이름 | 속성 설정 함수 | 설명  
---|---|---  
group | void setGroup(std::string group) | 계획 그룹의 이름.  
ik_frame | void setIKFrame(std::string group) | 카테시안 방향으로 이동할 프레임.  
min_distance | void setMinDistance(double distance) | 이동할 최소 거리. 기본값은 -1.0.  
max_distance | void setMaxDistance(double distance) | 이동할 최대 거리. 기본값은 0.0.  
path_constaints | void setPathConstraints(moveit_msgs/Constraints path_constaints) | 궤적 동안 유지할 제약 조건  
direction | void setDirection(geometry_msgs/TwistStamped twist) | 지정된 링크에서 트위스트 동작 수행.  
direction | void setDirection(geometry_msgs/Vector3Stamped direction) | 주어진 방향으로 링크 이동.  
direction | void setDirection(std::map<std::string, double> direction) | 지정된 관절 변수를 주어진 양만큼 이동  
  
[MoveRelative API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1MoveRelative.html>).

예시 코드
    
    
    const auto cartesian_planner = std::make_shared<moveit::task_constructor::solvers::CartesianPath>();
    auto approach_pose =
        std::make_unique<moveit::task_constructor::stages::MoveRelative>("Approach", cartesian_planner);
    // 솔루션을 뒤로만 전파
    stage_approach_grasp->restrictDirection(moveit::task_constructor::stages::MoveRelative::BACKWARD);
    stage_approach_grasp->setGroup("manipulator");
    stage_approach_grasp->setIKFrame("tool_frame");
    
    // z 방향으로 엔드 이펙터를 0.15m 이동
    const Eigen::Vector3d approach{ 0.0, 0.0, 0.15 };
    geometry_msgs::msg::Vector3Stamped approach_vector;
    tf2::toMsg(approach, approach_vector.vector);
    approach_vector.header.frame_id = "tool_frame";
    stage_approach_grasp->setDirection(approach_vector);
    

## MoveTo[](<propagating_stages.md#moveto> "이 제목으로 연결")

`MoveTo` 단계는 관절 상태 또는 카테시안 목표 자세로 이동하는 데 사용됩니다.

기본적으로 이 단계는 양방향으로 결과를 전파합니다.

이 단계의 기본 계획 시간은 1.0s입니다.

기본 비용 항목은 경로 길이에 따라 달라집니다.

이 단계에 설정해야 하는 속성은 아래 표에 나열되어 있습니다.

목표는 다양한 형식으로 지정할 수 있습니다.

사용자가 설정해야 하는 속성[](<propagating_stages.md#id3> "이 테이블로 연결") 속성 이름 | 속성 설정 함수 | 설명  
---|---|---  
group | void setGroup(std::string group) | 계획 그룹의 이름.  
ik_frame | void setIKFrame(geometry_msgs/PoseStamped pose) | 목표 자세로 이동할 프레임.  
goal | void setGoal(geometry_msgs/PoseStamped pose) | 링크를 주어진 자세로 이동  
goal | void setGoal(geometry_msgs/PointStamped point) | 현재 방향을 유지하면서 링크를 주어진 점으로 이동  
goal | void setGoal(std::string named_joint_pose) | 명명된 자세로 관절 모델 그룹 이동. 명명된 자세는 SRDF 파일에 설명되어야 함.  
goal | void setGoal(moveit_msgs/RobotState robot_state) | 메시지에 지정된 관절을 목표 값으로 이동.  
goal | void setGoal(std::map<std::string, double> joints) | 이름을 기준으로 관절을 매핑된 목표 값으로 이동.  
path_constaints | void setPathConstraints(moveit_msgs:::Constraints path_constaints) | 궤적 동안 유지할 제약 조건  
  
[MoveTo API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1MoveTo.html>).

예시 코드
    
    
    const auto joint_interpolation_planner =
        std::make_shared<moveit::task_constructor::solvers::JointInterpolationPlanner>();
    auto stage =
          std::make_unique<moveit::task_constructor::stages::MoveTo>("close gripper", joint_interpolation_planner);
    // 트래젝트 실행 정보 설정. 이는 그리퍼와 팔을 구동하는 컨트롤러 목록을 포함합니다.
    // 이 속성은 태스크 초기화 중에 설정되므로 이를 상속받을 수 있습니다.
    stage->properties().set("trajectory_execution_info",
                            std::any_cast<moveit::task_constructor::TrajectoryExecutionInfo>(task->properties().get("trajectory_execution_info")));
    stage->setGroup("gripper"));
    stage->setGoal("closed"); // SRDF에 명명된 그룹 상태
    stage->setTimeout(2.0);
    

## FixCollisionObjects[](<propagating_stages.md#fixcollisionobjects> "이 제목으로 연결")

`FixCollisionObjects` 단계는 충돌을 확인하고 해당하는 경우 해결합니다.

기본적으로 이 단계는 양방향으로 결과를 전파합니다.

기본 비용 항목은 상수 0입니다.

사용자가 설정해야 하는 속성[](<propagating_stages.md#id4> "이 테이블로 연결") 속성 이름 | 속성 설정 함수 | 설명  
---|---|---  
direction | void setDirection(geometry_msgs/Vector3 direction) | 충돌을 수정하기 위해 객체를 보정 방향으로 이동시키는 방향 벡터. 명시적으로 설정하지 않으면 기본 방향이 계산됩니다.  
penetration | void setMaxPenetration(double penetration) | 충돌 객체를 수정할 수 있는 최대 관통 길이. 객체의 충돌 길이가 설정값보다 크면 충돌을 수정하지 않습니다.  
  
예시 코드
    
    
    auto stage = std::make_unique<stages::FixCollisionObjects>();
    stage->setMaxPenetration(0.04);
    
