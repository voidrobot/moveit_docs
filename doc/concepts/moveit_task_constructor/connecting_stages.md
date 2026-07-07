---
source: https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/connecting_stages.html
---

# 연결 단계[](<connecting_stages.md#connecting-stages> "이 헤딩에 연결")

MTC는 `Connect`라고 하는 연결 단계만 제공합니다.

연결 단계는 시작 상태와 목표 상태 사이의 실행 가능한 궤적을 계산합니다.

## Connect[](<connecting_stages.md#connect> "이 헤딩에 연결")

`Connect` 단계는 인접한 단계에서 주어진 시작 및 목표 상태 사이의 동작 계획을 찾아 두 단계를 연결합니다.

기본 비용 항은 경로 길이에 기반합니다.

이 단계의 기본 계획 시간은 1.0초입니다.

사용자가 설정해야 하는 속성[](<connecting_stages.md#id2> "이 테이블에 연결") 속성 이름 | 속성을 설정하는 함수 | 설명  
---|---|---  
merge_mode |  | 계획 작업 수행 시 사용할 병합 전략을 정의합니다. 이 매개변수는 열거형 타입입니다. SEQUENTIAL(순차적 궤적 저장) 또는 WAYPOINTS(웨이포인트를 따라 궤적 연결) 중 하나를 선택할 수 있습니다. 기본값은 WAYPOINTS입니다.  
path_constaints | void setPathConstraints(moveit_msgs/Constraints path_constraints) | 궤적 유지 중에 적용해야 하는 제약 조건  
merge_time_parameterization |  | 기본값은 TOTG (Time-Optimal Trajectory Generation)입니다. TOTG에 대한 자세한 내용은 [시간 매개변수화 튜토리얼](<../../examples/time_parameterization/time_parameterization_tutorial.md#time-parameterization-algorithms>)을 참조하세요.  
  
[Connect에 대한 API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1Connect.html>).

코드 예시
    
    
    auto node = std::make_shared<rclcpp::Node>();
    // connect에 사용되는 플래너
    auto pipeline = std::make_shared<solvers::PipelinePlanner>(node, "ompl", "RRTConnectkConfigDefault");
    // 피킹에 연결
    stages::Connect::GroupPlannerVector planners = { { "arm", pipeline }, { "gripper", pipeline } };
    auto connect = std::make_unique<stages::Connect>("connect", planners);
    
