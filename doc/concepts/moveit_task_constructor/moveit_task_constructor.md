---
source: https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/moveit_task_constructor.html
---

# MoveIt Task Constructor[](<moveit_task_constructor.md#moveit-task-constructor> "이 heading 링크")

## MoveIt Task Constructor란 무엇인가요?[](<moveit_task_constructor.md#what-is-moveit-task-constructor> "이 heading 링크")

MoveIt Task Constructor(MTC) 프레임워크는 복잡한 계획 작업을 여러 상호 의존적인 서브태스크로 분해하는 데 도움을 줍니다.

MTC는 서브태스크를 해결하기 위해 MoveIt을 사용합니다. 서브태스크의 정보는 InterfaceState 객체를 통해 전달됩니다.

![../../../_images/mtc_task.png](../../../_images/mtc_task.png)

## MTC 단계[](<moveit_task_constructor.md#mtc-stages> "이 heading 링크")

MTC 단계는 작업 실행 파이프라인의 구성 요소 또는 단계를 의미합니다.

단계는 임의의 순서로 배치할 수 있으며, 계층 구조는 개별 단계 유형에 의해서만 제한됩니다.

단계를 배치할 수 있는 순서는 결과가 전달되는 방향에 따라 제한됩니다.

결과 흐름과 관련된 세 가지 가능한 단계 유형이 있습니다:

  * 생성기

  * 전파자

  * 커넥터




### 생성기 단계[](<moveit_task_constructor.md#generator-stage> "이 heading 링크")

![../../../_images/generating_stage.png](../../../_images/generating_stage.png)

생성기 단계는 인접한 단계로부터 입력을 받지 않습니다. 그들은 결과를 계산하고 앞으로와 뒤로 양 방향으로 전달합니다.

MTC 작업의 실행은 생성기 단계에서 시작됩니다.

가장 중요한 생성기 단계는 `CurrentState`로, 현재 로봇 상태를 계획 파이프라인의 시작점으로 가져옵니다.

모니터링 생성기는 다른 단계(인접하지 않은 단계)의 솔루션을 모니터링하여 그 솔루션을 계획에 사용하는 단계입니다.

모니터링 생성기의 예 - `GeneratePose` 단계. 이 단계는 보통 `CurrentState` 또는 `ModifyPlanningScene` 단계를 모니터링합니다. `CurrentState`의 솔루션을 모니터링함으로써 `GeneratePose` 단계는 객체 또는 프레임을 둘러싼 자세를 생성해야 하는 위치를 찾을 수 있습니다.

MTC에서 제공하는 생성기 단계에 대한 자세한 내용은 여기에서 확인할 수 있습니다 - [생성 단계](<generating_stages.md#generating-stages>).

### 전파 단계[](<moveit_task_constructor.md#propagating-stage> "이 heading 링크")

![../../../_images/propagating_stage.png](../../../_images/propagating_stage.png)

전파 단계는 인접한 단계로부터 솔루션을 받아 문제를 해결한 후, 반대 쪽의 인접 단계에 결과를 전달합니다.

구현에 따라 이 단계는 솔루션을 앞으로, 뒤로, 또는 양방향으로 전달할 수 있습니다.

전파 단계의 예 - 자세에 상대 이동. 이 단계는 물체에 접근하여 집기 위해 일반적으로 사용됩니다.

MTC에서 제공하는 전파 단계에 대한 자세한 내용은 여기에서 확인할 수 있습니다 - [전파 단계](<propagating_stages.md#propagating-stages>).

### 연결 단계[](<moveit_task_constructor.md#connecting-stage> "이 heading 링크")

![../../../_images/connecting_stage.png](../../../_images/connecting_stage.png)

연결 단계는 결과를 전달하지 않지만 인접한 단계로부터 제공된 시작 및 목표 입력을 연결하려고 시도합니다.

연결 단계는 종종 시작 및 목표 상태 사이의 실행 가능한 궤도를 찾기 위해 문제를 해결합니다.

MTC에서 제공하는 연결 단계에 대한 자세한 내용은 여기에서 확인할 수 있습니다 - [연결 단계](<connecting_stages.md#connecting-stages>).

### 래퍼[](<moveit_task_constructor.md#wrapper> "이 heading 링크")

래퍼는 다른 단계를 캡슐화하여 결과를 수정하거나 필터링합니다.

래퍼의 예 - `Generate Grasp Pose` 단계의 `Compute IK`. `Generate Grasp Pose` 단계는 데카르트 자세 솔루션을 생성합니다. `Generate Pose` 단계 주위에 `Compute IK` 단계를 래핑함으로써, `Generate Pose` 단계의 데카르트 자세 솔루션을 IK 솔루션(즉, 로봇이 해당 자세에 도달하기 위한 관절 상태 구성)으로 변환할 수 있습니다.

MTC에서 제공하는 래퍼에 대한 자세한 내용은 여기에서 확인할 수 있습니다 - [래퍼](<wrappers.md#wrappers>).

## MTC 컨테이너[](<moveit_task_constructor.md#mtc-containers> "이 heading 링크")

MTC 프레임워크는 컨테이너를 사용하여 계층적으로 단계를 구성할 수 있도록 하여 순차적 및 병렬 구성을 가능하게 합니다.

MTC 컨테이너는 단계의 실행 순서를 구성하는 데 도움이 됩니다.

프로그래밍적으로는 컨테이너 내부에 다른 컨테이너를 추가할 수 있습니다.

현재 사용 가능한 컨테이너:

  * 시리얼

  * 병렬




### 시리얼 컨테이너[](<moveit_task_constructor.md#serial-container> "이 heading 링크")

시리얼 컨테이너는 단계를 선형으로 구성하고, 끝에서 끝까지의 해결책만을 결과로 간주합니다.

기본적으로 MTC 작업은 시리얼 컨테이너로 저장됩니다.

### 병렬 컨테이너[](<moveit_task_constructor.md#parallel-container> "이 heading 링크")

병렬 컨테이너는 단계 집합을 결합하여 대체 솔루션을 계획할 수 있도록 합니다.

병렬 컨테이너에 대한 자세한 내용은 여기에서 확인할 수 있습니다 - [병렬 컨테이너](<parallel_containers.md#parallel-containers>).

## MTC 작업 초기화[](<moveit_task_constructor.md#initializing-a-mtc-task> "이 heading 링크")

최상위 계획 문제는 MTC 작업으로 지정되며, 단계로 지정된 서브문제는 MTC 작업 객체에 추가됩니다.
    
    
    auto node = std::make_shared<rclcpp::Node>();
    auto task = std::make_unique<moveit::task_constructor::Task>();
    task->loadRobotModel(node);
    // 로봇 움직임을 실행하는 데 사용되는 컨트롤러 설정. 설정되지 않은 경우, MoveIt에는 컨트롤러 발견 로직이 있습니다.
    task->setProperty("trajectory_execution_info", "joint_trajectory_controller gripper_controller");
    

## MTC 작업에 컨테이너와 단계 추가[](<moveit_task_constructor.md#adding-containers-and-stages-to-a-mtc-task> "이 heading 링크")

MTC 작업에 단계 추가
    
    
    auto current_state = std::make_unique<moveit::task_constructor::stages::CurrentState>("current_state");
    task->add(std::move(current_state));
    

컨테이너는 단계에서 파생되므로 컨테이너도 MTC 작업에 단계와 비슷하게 추가할 수 있습니다.
    
    
    auto container = std::make_unique<moveit::task_constructor::SerialContainer>("Pick Object");
    // TODO: MTC 작업에 컨테이너를 추가하기 전에 컨테이너에 단계 추가
    task->add(std::move(container));
    

## 계획 솔버 설정[](<moveit_task_constructor.md#setting-planning-solvers> "이 heading 링크")

움직임 계획이 필요한 단계는 솔버 정보가 필요합니다.

MTC에서 사용 가능한 솔버

  * `PipelinePlanner` \- MoveIt의 계획 파이프라인 사용

  * `JointInterpolation` \- 시작 및 목표 관절 상태 사이에 보간 수행. 복잡한 움직임은 지원하지 않음.

  * `CartesianPath` \- 데카르트 공간에서 직선으로 엔드 이펙터 이동




솔버 초기화 방법 예시
    
    
    const auto mtc_pipeline_planner = std::make_shared<moveit::task_constructor::solvers::PipelinePlanner>(
        node, "ompl", "RRTConnectkConfigDefault");
    const auto mtc_joint_interpolation_planner =
        std::make_shared<moveit::task_constructor::solvers::JointInterpolationPlanner>();
    const auto mtc_cartesian_planner = std::make_shared<moveit::task_constructor::solvers::CartesianPath>();
    

이러한 솔버는 `MoveTo`, `MoveRelative`, `Connect`와 같은 단계에 전달됩니다.

## 속성 설정[](<moveit_task_constructor.md#setting-properties> "이 heading 링크")

각 MTC 단계에는 구성 가능한 속성이 있습니다. 예를 들어, 계획 그룹, 타임아웃, 목표 상태 등입니다.

다양한 유형의 속성은 다음 함수를 사용하여 설정할 수 있습니다.
    
    
    void setProperty(const std::string& name, const boost::any& value);
    

자식 단계는 부모 단계의 속성을 쉽게 상속받을 수 있어 구성 오버헤드를 줄일 수 있습니다.

## 단계의 비용 계산기[](<moveit_task_constructor.md#cost-calculator-for-stages> "이 heading 링크")

CostTerm은 MTC 단계의 솔루션에 대한 비용을 계산하기 위한 기본 인터페이스입니다.

MTC에서 사용 가능한 CostTerm 구현

  * `Constant` \- 각 솔루션에 상수 비용 추가

  * `PathLength` \- 비용은 궤도 길이에 따라 달라지며, 다양한 관절에 대한 선택적 가중치가 있음

  * `TrajectoryDuration` \- 비용은 전체 궤도의 실행 시간에 따라 달라짐

  * `TrajectoryCostTerm` \- SubTrajectory 솔루션에서만 작동하는 비용 항

  * `LambdaCostTerm` \- 비용 계산을 위한 람다 표현식 전달

  * `DistanceToReference` \- 비용은 참조점까지의 가중치된 관절 공간 거리에 따라 달라짐

  * `LinkMotion` \- 비용은 링크의 데카르트 궤도 길이에 따라 달라짐

  * `Clearance` \- 비용은 충돌까지의 거리의 역수임




`LambdaCostTerm`을 사용하여 CostTerm을 설정하는 예시 코드
    
    
    stage->setCostTerm(moveit::task_constructor::LambdaCostTerm(
          [](const moveit::task_constructor::SubTrajectory& traj) { return 100 * traj.cost(); }));
    

MTC에서 제공하는 모든 단계에는 기본 비용 항이 있습니다. 솔루션으로 궤도를 생성하는 단계들은 일반적으로 경로 길이를 사용하여 비용을 계산합니다.

## MTC 작업 계획 및 실행[](<moveit_task_constructor.md#planning-and-executing-a-mtc-task> "이 heading 링크")

MTC 작업을 계획하면 `MoveItErrorCode`가 반환됩니다. 다양한 오류 유형을 확인하려면 [여기](<https://github.com/moveit/moveit_msgs/blob/ros2/msg/MoveItErrorCodes.msg>)를 참조하세요. 계획이 성공하면 계획 함수가 `moveit_msgs::msg::MoveItErrorCodes::SUCCESS`를 반환할 것으로 기대할 수 있습니다.
    
    
    auto error_code = task.plan()
    

계획 후, 첫 번째 성공적인 솔루션을 추출하여 실행 함수에 전달합니다. 이로 인해 `execute_task_solution` 액션 클라이언트가 생성됩니다. 액션 서버는 MTC에서 제공하는 `execute_task_solution_capability` 플러그인에 존재합니다. 이 플러그인은 `MoveGroupCapability`를 확장하며, MTC 솔루션으로부터 `MotionPlanRequest`를 구성하고 MoveIt의 `PlanExecution`을 사용하여 로봇을 구동합니다.
    
    
    auto result = task.execute(*task.solutions().front());
    

## 추가 정보 링크[](<moveit_task_constructor.md#links-to-additional-information> "이 heading 링크")

여기서 [튜토리얼](<../../tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.md>)을 확인하여 MTC를 사용한 픽 앤드 플레이스 파이프라인 생성 방법을 배울 수 있습니다.

아래에 나열된 링크들은 MTC에서 제공하는 단계와 컨테이너에 대한 추가 정보를 포함합니다.

  * [생성 단계](<generating_stages.md>)
  * [전파 단계](<propagating_stages.md>)
  * [연결 단계](<connecting_stages.md>)
  * [래퍼](<wrappers.md>)
  * [병렬 컨테이너](<parallel_containers.md>)
  * [MTC 작업 디버깅](<debugging_mtc_task.md>)


