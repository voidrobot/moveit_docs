---
source: https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/generating_stages.html
---

# 스테이지 생성[](<generating_stages.md#generating-stages> "이 링크로 이동")

생성 스테이지는 인접한 스테이지로부터 입력을 받지 않습니다. 결과를 계산하고 인접한 스테이지로 전달합니다.

MTC는 다음 생성 스테이지를 제공합니다:

  * `CurrentState`

  * `FixedState`

  * 모니터링 생성기 - `GeneratePose`, `GenerateGraspPose`, `GeneratePlacePose` 및 `GenerateRandomPose`.




## CurrentState[](<generating_stages.md#currentstate> "이 링크로 이동")

`CurrentState` 스테이지는 `get_planning_scene` 서비스를 통해 현재 PlanningScene을 가져옵니다.

이 스테이지는 현재 로봇 상태에서 시작 상태를 설정하기 위해 MTC 작업 파이프라인의 시작 부분에서 자주 사용됩니다.

예제 코드
    
    
    auto current_state = std::make_unique<moveit::task_constructor::stages::CurrentState>("current_state");
    

[CurrentState API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1CurrentState.html>).

## FixedState[](<generating_stages.md#fixedstate> "이 링크로 이동")

`FixedState` 스테이지는 사전 정의된 PlanningScene 상태를 생성합니다.
    
    
    moveit::task_constructor::Task t;
    auto node = rclcpp::Node::make_shared("node_name");
    t.loadRobotModel(node);
    
    auto scene = std::make_shared<planning_scene::PlanningScene>(t.getRobotModel());
    auto& state = scene->getCurrentStateNonConst();
    state.setToDefaultValues();  // initialize state
    state.setToDefaultValues(state.getJointModelGroup("left_arm"), "home");
    state.setToDefaultValues(state.getJointModelGroup("right_arm"), "home");
    state.update();
    spawnObject(scene); // 사용자 정의 함수로 PlanningScene에 CollisionObject 추가
    
    auto initial = std::make_unique<stages::FixedState>();
    initial->setState(scene);
    

[FixedState API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1FixedState.html>).

## 모니터링 생성기[](<generating_stages.md#monitoring-generators> "이 링크로 이동")

모니터링 생성기는 다른 스테이지의 솔루션을 모니터링하고 활용하는 데 도움을 줍니다.

### GeneratePose[](<generating_stages.md#generatepose> "이 링크로 이동")

`GeneratePose`는 모니터링된 스테이지에서 제공하는 솔루션을 기반으로 포즈를 생성할 수 있는 모니터링 생성기 스테이지입니다.

### GenerateGraspPose[](<generating_stages.md#generategrasppose> "이 링크로 이동")

`GenerateGraspPose` 스테이지는 `GeneratePose`에서 파생된 모니터링 생성기입니다.

이 스테이지는 보통 `CurrentState` 스테이지를 모니터링합니다. 왜냐하면 최신 `PlanningScene`이 필요하기 때문입니다. 물체 주위에 그립 포즈를 생성하기 위해 물체의 위치가 필요하기 때문입니다.

이 스테이지는 원하는 속성을 설정하여 물체를 잡는 포즈를 생성하는 데 사용할 수 있습니다.

같은 속성을 설정하는 방법은 여러 가지가 있을 수 있습니다. 예를 들어, 아래 표에서 보는 것처럼 전 그립 포즈를 설정하는 두 가지 함수가 있습니다. 사용자는 SRDF의 그룹 상태를 나타내는 문자열 그룹 상태를 사용하거나, 명시적으로 RobotState를 정의하여 이 속성을 설정할 수 있습니다.

사용자가 설정해야 할 속성[](<generating_stages.md#id2> "이 테이블로 이동") 속성 이름 | 속성을 설정하는 함수 | 설명  
---|---|---  
eef | void setEndEffector(std::string eef) | 엔드 이펙터 이름  
object | void setObject(std::string object) | 잡을 물체. 이 물체는 PlanningScene에 존재해야 합니다.  
angle_delta | void setAngleDelta(double delta) | 각도 단계 (라디안). 대상 그립 포즈는 물체의 z 축 주위에서 샘플링됩니다.  
pregrasp | void setPreGraspPose(std::string pregrasp) | 전 그립 포즈. 예를 들어, 그립퍼는 그릴 전에 개방 상태여야 합니다. 여기서 pregrasp 문자열은 SRDF의 그룹 상태에 해당합니다.  
pregrasp | void setPreGraspPose(moveit_msgs/RobotState pregrasp) | 전 그립 포즈  
grasp | void setGraspPose(std::string grasp) | 그립 포즈  
grasp | void setGraspPose(moveit_msgs/RobotState grasp) | 그립 포즈  
  
최신 코드 상태는 API 문서를 참조하세요. [GenerateGraspPose API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1GenerateGraspPose.html>).

예제 코드
    
    
    auto initial_stage = std::make_unique<stages::CurrentState>("current state");
    task->add(initial_stage);
    
    auto gengrasp = std::make_unique<stages::GenerateGraspPose>("generate grasp pose");
    gengrasp->setPreGraspPose("open");
    gengrasp->setObject("object");
    gengrasp->setAngleDelta(M_PI / 10.);
    gengrasp->setMonitoredStage(initial_stage);
    task->add(gengrasp);
    

### GeneratePlacePose[](<generating_stages.md#generateplacepose> "이 링크로 이동")

`GeneratePlacePose` 스테이지는 `GeneratePose`에서 파생된 모니터링 생성기입니다.

이 스테이지는 배치 파이프라인을 위한 포즈를 생성합니다.

`GenerateGraspPose`가 `angle_delta` 간격으로 포즈를 생성하는 것과 달리, `GeneratePlacePose`는 물체의 형태에 따라 의존적인 고정 수량의 포즈를 샘플링한다는 점에 유의하세요.

예제 코드
    
    
    // 배치 포즈 생성
    auto stage = std::make_unique<stages::GeneratePlacePose>("generate place pose");
    stage->properties().configureInitFrom(Stage::PARENT, { "ik_frame" });
    stage->properties().set("marker_ns", "place_pose");
    stage->setObject(params.object_name);
    
    // 목표 포즈 설정
    geometry_msgs::msg::PoseStamped p;
    p.header.frame_id = params.object_reference_frame;
    p.pose = vectorToPose(params.place_pose);
    p.pose.position.z += 0.5 * params.object_dimensions[0] + params.place_surface_offset;
    stage->setPose(p);
    stage->setMonitoredStage(pick_stage_ptr);  // 성공적인 픽 솔루션에 연결
    

[GeneratePlacePose API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1GeneratePlacePose.html>).

### GenerateRandomPose[](<generating_stages.md#generaterandompose> "이 링크로 이동")

`GenerateRandomPose` 스테이지는 `GeneratePose`에서 파생된 모니터링 생성기입니다.

이 스테이지는 RandomNumberDistribution (참조: <https://en.cppreference.com/w/cpp/numeric/random>) 샘플러를 PoseDimension (X/Y/Z/ROLL/PITCH/YAW)에 대해 구성하여 포즈를 무작위로 만듭니다.

사용자가 설정해야 할 속성[](<generating_stages.md#id3> "이 테이블로 이동") 속성 이름 | 속성을 설정하는 함수 | 설명  
---|---|---  
max_solution | void setMaxSolution(size_t max_solution) | 랜덤 샘플링이 활성화된 경우 생성된 솔루션 수의 제한.  
  
## FixedCartesianPose[](<generating_stages.md#fixedcartesianpose> "이 링크로 이동")

`FixedCartesianPose`는 고정된 카르테시안 포즈를 생성합니다. 이 스테이지는 샘플링을 수행하지 않습니다. 이 스테이지는 의도된 미래 상태에서 계획할 때 유용하며, 동시에 계획과 실행을 가능하게 합니다.
