---
source: https://moveit.picknik.ai/main/doc/how_to_guides/parallel_planning/parallel_planning_tutorial.html
---

# MoveItCpp를 사용한 병렬로 여러 계획 파이프라인 실행[](<parallel_planning_tutorial.md#running-multiple-planning-pipelines-in-parallel-with-moveitcpp> "이 제목으로 링크")

MoveItCpp은 다음을 허용하는 API를 제공합니다:

  1. 다른 플래너를 사용한 여러 계획 파이프라인의 병렬 실행

  2. 아직 해결책을 찾지 못한 파이프라인을 종료하는 사용자 정의 중지 조건 정의

  3. 가장 적절한 솔루션을 선택하는 사용자 정의 함수 정의


다중 파이프라인을 사용하는 것은 다음과 같은 이유로 여러 가지 이점이 있습니다:

  * 가장 좋은 솔루션을 제공하는 플래너를 사전에 알지 못함

  * 선호하는 플래너가 실패할 가능성이 있으며, 백업 솔루션이 필요할 수 있음


MoveItCpp에 대한 일반적인 소개는 [MoveItCpp 튜토리얼](<../../examples/moveit_cpp/moveitcpp_tutorial.md>)에서 확인할 수 있습니다.

## 병렬 계획 인터페이스[](<parallel_planning_tutorial.md#parallel-planning-interface> "이 제목으로 링크")

MoveItCpp을 사용한 병렬 계획은 단일 파이프라인 계획과 유사하지만, 계획 구성 요소의 `plan(...)` 함수에 다른 구현을 사용한다는 점이 다릅니다:
    
    
    MotionPlanResponse PlanningComponent::plan(
      const MultiPipelinePlanRequestParameters& parameters,
      SolutionCallbackFunction solution_selection_callback,
      StoppingCriterionFunction stopping_criterion_callback)
    

이 함수는 시작 상태에서 목표 상태로 이동하는 궤적을 계획하며, 주어진 제약 조건을 만족해야 합니다. `parameters`에 의해 제공된 구성에 따라 여러 스레드가 시작되고, 각 스레드는 서로 다른 계획 파이프라인으로 계획 문제를 해결하려고 시도합니다. 해결책이 없을 수도 있다는 점을 명심하세요. 모든 파이프라인이 종료된 후에는 `solution_selection_callback`이 호출되어 어떤 솔루션을 `MotionPlanResponse`로 반환할지 결정합니다. 기본적으로 모든 파이프라인은 `MultiPipelinePlanRequestParameters`의 `planning_time` 필드에 정의된 시간 예산을 사용하지만, `stopping_criterion_callback`을 사용해 병렬 계산을 더 일찍 종료할 수도 있습니다. 이 함수는 병렬 계획 과정에서 파이프라인이 솔루션을 생성할 때마다 호출되며, 중지 조건이 충족되면 아직 해결책을 찾지 못한 파이프라인을 종료합니다.

## 예시[](<parallel_planning_tutorial.md#example> "이 제목으로 링크")

다음 데모는 MoveItCpp의 병렬 계획 인터페이스를 구성하고 사용하는 방법을 보여줍니다. 먼저 데모를 실행하세요:
    
    
    ros2 launch moveit2_tutorials parallel_planning_example.launch.py
    

복잡한 주방 장면이 로드되고 두 개의 계획 문제가 해결됩니다. 첫 번째 문제는 끝 효과기를 지면 방향으로 작은 움직임으로 이동하는 것으로, 세 플래너 모두 해결할 수 있지만 계획 시간에 큰 차이가 있을 수 있습니다. 두 번째 문제는 훨씬 더 어렵고, 대부분 `RRTConnect` 플래너만 성공할 가능성이 높습니다. 이 데모는 잘 구성된 병렬 계획 설정이 다양하며 다양한 움직임 계획 문제에 활용될 수 있음을 보여줍니다.

## 병렬 계획을 사용하기 위해 필요한 코드[](<parallel_planning_tutorial.md#what-code-is-necessary-to-use-parallel-planning> "이 제목으로 링크")

먼저 `moveit_cpp`를 초기화하고 계획 문제를 해결할 계획 구성 요소를 초기화해야 합니다. 그 다음, 시작 상태와 목표 제약 조건을 설정해야 합니다:
    
    
    planning_component_->setGoal(*goal_state);
    planning_component_->setStartStateToCurrentState();
    

또한 `MultiPipelinePlanRequestParameters`를 설정해야 합니다:
    
    
    moveit_cpp::PlanningComponent::MultiPipelinePlanRequestParameters multi_pipeline_plan_request{
      node_, { "ompl_rrtc", "pilz_lin", "chomp" }
    };
    

이 클래스의 생성자는 노드의 파라미터 네임스페이스인 `"ompl_rrtc"`, `"pilz_lin"`, 그리고 `"chomp"`에 제공된 구성에 따라 여러 `PlanningRequestParameter` 클래스 멤버를 초기화합니다. 이를 제공하려면 `moveit_cpp.yaml` 파일을 확장할 수 있습니다:
    
    
      # OMPL - RRTConnect를 사용하는 첫 번째 병렬 파이프라인의 PlanRequestParameters
      ompl_rrtc:
        plan_request_params:
          planning_attempts: 1
          planning_pipeline: ompl
          planner_id: "RRTConnectkConfigDefault"
          max_velocity_scaling_factor: 1.0
          max_acceleration_scaling_factor: 1.0
          planning_time: 0.5
    
      # Pilz와 LIN 플래너를 사용하는 두 번째 병렬 파이프라인의 PlanRequestParameters
      pilz_lin:
        plan_request_params:
          planning_attempts: 1
          planning_pipeline: pilz_industrial_motion_planner
          planner_id: "LIN"
          max_velocity_scaling_factor: 1.0
          max_acceleration_scaling_factor: 1.0
          planning_time: 0.8
    
      # CHOMP를 플래너로 사용하는 세 번째 병렬 파이프라인의 PlanRequestParameters
      chomp:
        plan_request_params:
          planning_attempts: 1
          planning_pipeline: chomp
          max_velocity_scaling_factor: 1.0
          max_acceleration_scaling_factor: 1.0
          planning_time: 1.5
    
    # 두 번째 OMPL 파이프라인인 'ompl_rrt_star'를 사용하는 또 다른 OMPL 플래너
    ompl_rrt_star:
      plan_request_params:
        planning_attempts: 1
        planning_pipeline: ompl_rrt_star # 다른 OMPL 파이프라인 이름!
        planner_id: "PRMkConfigDefault"
        max_velocity_scaling_factor: 1.0
        max_acceleration_scaling_factor: 1.0
        planning_time: 1.5
    

선택 사항으로 사용자 정의 중지 조건 및/또는 솔루션 선택 함수를 정의할 수 있습니다. 이들을 `plan(...)`에 인자로 전달하지 않으면, 모든 파이프라인이 전체 시간 예산을 사용한 후 가장 짧은 경로가 선택됩니다.

이 예시에서는 기본 중지 조건과 가장 짧은 솔루션을 선택하는 솔루션 선택 기준을 사용합니다:
    
    
    planning_interface::MotionPlanResponse getShortestSolution(const std::vector<planning_interface::MotionPlanResponse>& solutions)
    {
      // 최소 경로를 가진 궤적 찾기
      auto const shortest_solution = std::min_element(solutions.begin(), solutions.end(),
        [](const planning_interface::MotionPlanResponse& solution_a,
           const planning_interface::MotionPlanResponse& solution_b) {
          // 두 솔루션이 모두 성공했을 경우, 어떤 경로가 더 짧은지 확인
          if (solution_a && solution_b)
          {
            return robot_trajectory::pathLength(*solution_a.trajectory_) <
                   robot_trajectory::pathLength(*solution_b.trajectory_);
          }
          // 오직 솔루션 a만 성공했을 경우, a 반환
          else if (solution_a)
          {
            return true;
          }
          // 그렇지 않은 경우, 솔루션 b 반환 (성공했든 하지 않았든)
          return false;
        });
      return *shortest_solution;
    }
    

다음은 `RRTConnect`가 솔루션을 찾은 즉시 다른 계획 파이프라인을 종료하는 사용자 정의 중지 조건의 예시입니다:
    
    
    // RRTConnect가 솔루션을 찾은 즉시 병렬 계획 중지
    bool stoppingCriterion(
        moveit_cpp::PlanningComponent::PlanSolutions const& plan_solutions,
        moveit_cpp::PlanningComponent::MultiPipelinePlanRequestParameters const& plan_request_parameters)
    {
      // 스레드 안전한 저장소에서 현재까지 찾은 솔루션 읽기
      auto const& solutions = plan_solutions.getSolutions();
    
      // RRTConnect를 사용하는 파이프라인이 솔루션을 찾으면 병렬 계획 중지
      for (auto const& solution : solutions)
      {
          if (solution.planner_id_ == "RRTConnectkConfigDefault")
          {
            // 다른 파이프라인 중지를 위해 true 반환
            return true;
          }
      }
      // 병렬 계획을 계속해야 하는 경우 false 반환
      return false;
    }
    

`MultiPipelinePlanRequestParameters`와 선택적으로 `SolutionCallbackFunction` 및/또는 `StoppingCriterionFunction`을 정의한 후, `plan(...)`을 호출합니다:
    
    
    auto plan_solution = planning_component_->plan(multi_pipeline_plan_request, &getShortestSolution);
    

## 팁[](<parallel_planning_tutorial.md#tips> "이 제목으로 링크")

  * 동일한 파이프라인(예: Pilz 플래너의 PTP 및 LIN)의 다양한 플래너를 병렬로 사용하려는 경우, 동일한 파이프라인을 여러 병렬 계획 요청에 사용하는 대신 MoveItCpp에서 여러 계획 파이프라인을 초기화하는 것이 좋습니다. 이 예시에서는 두 개의 OMPL 파이프라인이 로드되었습니다.



