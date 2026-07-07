---
source: https://moveit.picknik.ai/main/doc/examples/hybrid_planning/hybrid_planning_tutorial.html
---

# Hybrid Planning[](<hybrid_planning_tutorial.md#hybrid-planning> "Link to this heading")

이 섹션에서는 MoveIt 2의 _Hybrid Planning_ 기능을 사용하는 방법을 배우게 됩니다.

Hybrid Planning을 사용하면 MoveIt 2에서 로봇 움직임의 온라인 (재)계획 및 실행을 수행하고 로봇의 움직임 계획 파이프라인에 더 많은 계획 논리를 추가할 수 있습니다.

[![../../../_images/replanning_demo.gif](../../../_images/replanning_demo.gif) ](<../../../_images/replanning_demo.gif>)

## Hybrid Planning이란?[](<hybrid_planning_tutorial.md#what-is-hybrid-planning> "Link to this heading")

Hybrid Planning은 느린 전역 모션 플래너와 빠른 지역 모션 플래너를 조합하여 동적인 환경에서 온라인으로 다양한 작업을 해결할 수 있도록 합니다. 전역 모션 플래너는 일반적으로 초기 모션 플랜을 오프라인에서 만들고 전역 솔루션이 무효화되면 이를 재계획하는 데 사용됩니다. 지역 플래너는 전역 솔루션을 지역 제약 조건에 맞게 조정하고 환경 변화에 즉시 반응합니다. 아키텍처에 대한 보다 자세한 설명은 [Hybrid Planning Concepts Page](<../../concepts/hybrid_planning/hybrid_planning.md>)에서 확인할 수 있습니다.

MoveIt 2에서 _Hybrid Planning_을 가능하게 하는 아키텍처는 다음과 같이 볼 수 있습니다:

[![../../../_images/hybrid_planning_architecture1.png](../../../_images/hybrid_planning_architecture1.png) ](<../../../_images/hybrid_planning_architecture1.png>)

_Hybrid Planning Manager_은 _Hybrid Planning 요청_을 위한 API를 제공하고, 고수준 계획 논리를 구현하며, 두 플래너와 그들의 상호작용을 조율합니다. 전역 계획 요청은 _Global Planner Component_에서 응답하며, 주어진 계획 문제를 해결하고 솔루션을 게시합니다. _Local Planner Component_는 들어오는 전역 경로 업데이트를 처리하고 각 반복마다 지역 계획 문제를 해결합니다. 이 아키텍처를 사용하는 주요 장점은 다음과 같습니다:

  * 전역 및 지역 제한된 모션 계획 문제를 별도로 처리할 수 있습니다.
  * 로컬 플래너를 사용하여 온라인 모션 계획이 가능합니다.
  * 동적 또는 알 수 없는 환경에서 반응형 재계획이 가능합니다.




## 시작하기[](<hybrid_planning_tutorial.md#getting-started> "Link to this heading")

아직 하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

하이브리드 계획 데모를 시작하려면 다음과 같이 실행하면 됩니다:
    
    
    ros2 launch moveit_hybrid_planning hybrid_planning_demo.launch.py
    

위 예시 GIF와 유사한 동작을 볼 수 있지만 재계획은 포함되지 않습니다.

아키텍처와 상호작용하려면 _Hybrid Planning Manager_에서 제공하는 액션 서버로 _Hybrid Planning 요청_을 전송하기만 하면 됩니다.

이 동작을 변경하여 아키텍처가 무효화된 경로를 재계획하도록 하려면, [데모 구성](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/test/config/hybrid_planning_manager.yaml>)에서 `planner_logic_plugin`의 플러그인 이름을 `"moveit_hybrid_planning/ReplanInvalidatedTrajectory"`로 교체하고 패키지를 다시 빌드하면 됩니다:
    
    
    colcon build --packages-select moveit2_tutorials
    

위에 설명한 대로 launch 명령을 다시 실행하면 아키텍처가 무효화된 경로를 재계획하는 것을 확인할 수 있습니다.

프로젝트에 하이브리드 계획 아키텍처를 포함하려면 launch 파일에 _Hybrid Planning_ 컴포넌트 노드와 필요한 매개변수를 추가해야 합니다:
    
    
    # Generate launch description with multiple components
    container = ComposableNodeContainer(
        name="hybrid_planning_container",
        namespace="/",
        package="rclcpp_components",
        executable="component_container",
        composable_node_descriptions=[
            ComposableNode(
                package="moveit_hybrid_planning",
                plugin="moveit::hybrid_planning::GlobalPlannerComponent",
                name="global_planner",
                parameters=[
                    global_planner_param,
                    robot_description,
                    robot_description_semantic,
                    kinematics_yaml,
                    ompl_planning_pipeline_config,
                ],
            ),
            ComposableNode(
                package="moveit_hybrid_planning",
                plugin="moveit::hybrid_planning::LocalPlannerComponent",
                name="local_planner",
                parameters=[
                    local_planner_param,
                    robot_description,
                    robot_description_semantic,
                    kinematics_yaml,
                ],
            ),
            ComposableNode(
                package="moveit_hybrid_planning",
                plugin="moveit::hybrid_planning::HybridPlanningManager",
                name="hybrid_planning_manager",
                parameters=[hybrid_planning_manager_param],
            ),
        ],
        output="screen",
    )
    

## 하이브리드 계획 아키텍처 맞춤 설정[](<hybrid_planning_tutorial.md#customizing-the-hybrid-planning-architecture> "Link to this heading")

MoveIt 2의 나머지 부분과 마찬가지로 _Hybrid Planning Architecture_은 높은 사용자 정의 가능성을 제공하면서도 기존 솔루션을 쉽게 재사용할 수 있도록 설계되었습니다. 아키텍처의 각 구성 요소는 ROS 2 노드이며, 다른 노드에서 요구하는 API를 제공하는 한 완전히 사용자 정의된 ROS 2 노드로 대체할 수 있습니다. 각 구성 요소의 런타임 동작은 플러그인으로 정의됩니다. 이 섹션에서는 자체 플러그인을 구현하여 _Hybrid Planning Architecture_을 맞춤 설정하는 방법에 중점을 둡니다.

### 전역 및 지역 모션 계획[](<hybrid_planning_tutorial.md#global-and-local-motion-planning> "Link to this heading")

전역 모션 계획 솔루션을 얻으려면 _Global Planning Action Server_를 통해 _Global Planner Component_를 활성화해야 합니다. _MotionPlanRequest_를 수신하면 구성 요소가 _Global Planner Plugin_을 사용하여 모션 플랜을 계산하고 다른 구성 요소에 솔루션을 게시합니다. 구성 요소 내의 데이터 흐름은 아래 그림에서 확인할 수 있습니다:

[![../../../_images/global_planner_dataflow.png](../../../_images/global_planner_dataflow.png) ](<../../../_images/global_planner_dataflow.png>)

_Global Planner Plugin_은 전역 계획 알고리즘을 구현하고 맞춤 설정하는 데 사용할 수 있습니다. 자체 플래너를 구현하려면 단순히 [GlobalPlannerInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/global_planner/global_planner_component/include/moveit/global_planner/global_planner_interface.hpp>)에서 상속받으면 됩니다:
    
    
    class MySmartPlanner : public GlobalPlannerInterface
    {
    public:
      // Constructor and Destructor - Don't forget to define it!
      MySmartPlanner() = default;
      ~MySmartPlanner() = default;
    
      // This function is called when your plugin is loaded
      bool initialize(const rclcpp::Node::SharedPtr& node) override;
    
      // Defines how the planner solves the motion planning problem
      moveit_msgs::msg::MotionPlanResponse
      plan(const std::shared_ptr<rclcpp_action::ServerGoalHandle<moveit_msgs::action::GlobalPlanner>> global_goal_handle) override;
    
      // This is called when global planning is aborted or finished
      bool reset() override;
    };
    

_Global Planner_의 예시 구현은 [여기](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/global_planner/global_planner_plugins/>)에서 찾을 수 있습니다.

_Local Planner Component_의 동작은 더 복잡합니다. 데이터 흐름은 아래에서 확인할 수 있습니다:

[![../../../_images/local_planner_dataflow.png](../../../_images/local_planner_dataflow.png) ](<../../../_images/local_planner_dataflow.png>)

지역 플래너는 _Local Planning Action Server_를 통해 시작 및 중지됩니다. 구성 요소가 시작되면 다음과 같은 작업을 각 반복마다 수행합니다:

  1. 현재 상태를 기반으로 _getLocalTrajectory()_를 호출하여 지역 계획 문제를 가져옵니다.

  2. 원하는 지역 경로와 선택적 추가 제약 조건으로 정의된 지역 계획 문제를 _Local Solver Plugin_을 사용하여 해결합니다.

  3. 지역 솔루션을 _JointTrajectory_ 또는 _Float64MultiArray_ 메시지로 게시합니다.




_Global Solution Subscriber_를 통해 _Local Planner Component_는 전역 경로 업데이트를 받고 이를 참조 경로에 통합하여 처리합니다. 이 참조 경로를 기반으로 지역 플래너는 시작되면 지역 계획 문제를 식별하고 해결합니다. 전역 경로 업데이트가 처리되어 참조 경로에 통합되는 방식은 _Trajectory Operator_의 `addTrajectorySegment()` 함수에서 정의됩니다.

_Local Planner Component_의 동작은 _Trajectory Operator Plugin_과 지역 _Solver Plugin_을 통해 맞춤 설정할 수 있습니다:

_경로 연산자 플러그인_은 참조 경로를 처리합니다. 자체 연산자를 만들려면 [TrajectoryOperatorInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/local_planner/local_planner_component/include/moveit/local_planner/trajectory_operator_interface.hpp>)에서 상속받는 플러그인 클래스를 만들면 됩니다:
    
    
    class MyAwesomeOperator : public TrajectoryOperatorInterface
    {
    public:
      // Constructor and Destructor - Don't forget to define it!
      MyAwesomeOperator() = default;
      ~MyAwesomeOperator() = default;
    
      // This function is called when your plugin is loaded
      bool initialize(const rclcpp::Node::SharedPtr& node, const moveit::core::RobotModelConstPtr& robot_model,
                      const std::string& group_name) override;
      moveit_msgs::action::LocalPlanner::Feedback
    
      // Process global trajectory updates
      moveit_msgs::action::LocalPlanner::Feedback
      addTrajectorySegment(const robot_trajectory::RobotTrajectory& new_trajectory) override;
    
      // Sample the local planning problem from the reference trajectory
      moveit_msgs::action::LocalPlanner::Feedback
      getLocalTrajectory(const moveit::core::RobotState& current_state,
                         robot_trajectory::RobotTrajectory& local_trajectory) override;
    
      // Optional but can be useful for the algorithm you're using
      double getTrajectoryProgress(const moveit::core::RobotState& current_state) override;
    
      // This is called when local planning is aborted or re-invoked
      bool reset() override;
    };
    

_경로 연산자_의 예시 구현은 [여기](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/local_planner/trajectory_operator_plugins/>)에서 찾을 수 있습니다.

_지역 솔버 플러그인_은 각 반복마다 지역 계획 문제를 해결하는 알고리즘을 구현합니다. 자체 솔루션을 구현하려면 [LocalConstraintSolverInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/local_planner/local_planner_component/include/moveit/local_planner/local_constraint_solver_interface.hpp>)에서 상속받으면 됩니다:
    
    
    class MyAwesomeSolver : public LocalConstraintSolverInterface
    {
    public:
      // Constructor and Destructor - Don't forget to define it!
      MyAwesomeSolver() = default;
      ~MyAwesomeSolver() = default;
    
      // This function is called when your plugin is loaded
      bool initialize(const rclcpp::Node::SharedPtr& node,
                      const planning_scene_monitor::PlanningSceneMonitorPtr& planning_scene_monitor,
                      const std::string& group_name) override;
    
      // This is called when the local planning is aborted or re-invoked
      bool reset() override;
    
      // Within this function the local planning problem is solved.
      // Conversation into the configured msg type is handled by the local planner component
      moveit_msgs::action::LocalPlanner::Feedback
      solve(const robot_trajectory::RobotTrajectory& local_trajectory,
            const std::shared_ptr<const moveit_msgs::action::LocalPlanner::Goal> local_goal,
            trajectory_msgs::msg::JointTrajectory& local_solution) override;
    };
    

_Local Constraint Solver_의 예시 구현은 [여기](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/local_planner/local_constraint_solver_plugins/>)에서 찾을 수 있습니다.

두 플러그인 모두 초기화 시 ROS 2 노드에 대한 공유 포인터를 받으며, 이를 사용하여 예를 들어 추가 센서 소스를 구독하는 등의 추가 사용자 정의 ROS 2 통신 인터페이스를 생성할 수 있습니다.

### 계획 논리 및 반응형 동작[](<hybrid_planning_tutorial.md#planning-logic-and-reactive-behavior> "Link to this heading")

전역 및 지역 모션 플래너를 결합하는 기능 외에도 이 아키텍처는 로봇이 온라인으로 이벤트에 반응할 수 있도록 합니다. _Planning Logic Plugin_을 사용하여 이 동작을 사용자 정의할 수 있습니다. 다음 그림에서 _Hybrid Planner Logic_의 간단한 예를 볼 수 있습니다:

[![../../../_images/logical_flow.png](../../../_images/logical_flow.png) ](<../../../_images/logical_flow.png>)

이벤트는 _Hybrid Planning Manager_ 내에서 콜백 함수를 트리거하는 신호입니다. ROS 2 액션 피드백, 액션 결과 및 토픽이 이벤트 채널로 사용됩니다. 중요한 점은 플래너 노드에서 _Hybrid Planning Manager_로의 액션 피드백은 피드백을 반환하는 데 사용되지 않고, 액션이 활성 상태인 동안 발생하는 이벤트에 대한 반응을 트리거하는 데 사용된다는 것입니다. 예를 들어 온라인 지역 계획 중 예기치 않은 충돌 객체가 발생하는 경우, _Local Planner Component_는 액션 피드백 채널을 통해 "충돌 객체 앞" 이벤트 메시지를 _Hybrid Planning Manager_로 보냅니다. 이때 현재 지역 계획 동작을 중단할지 아니면 단지 참조 경로를 업데이트할지는 _Hybrid Planning Manager_의 _Planner Logic Plugin_이 결정합니다.

_Hybrid Planning Manager_의 이벤트 채널에 대한 콜백 함수는 다음과 같이 보입니다:
    
    
    // Local planner action feedback callback
    local_goal_options.feedback_callback =
        [this](rclcpp_action::ClientGoalHandle<moveit_msgs::action::LocalPlanner>::SharedPtr /*unused*/,
               const std::shared_ptr<const moveit_msgs::action::LocalPlanner::Feedback> local_planner_feedback) {
    
          // Call the planner plugin's react function with a given event string
          ReactionResult reaction_result = planner_logic_instance_->react(local_planner_feedback->feedback);
    
          // If the reaction is not successful, the whole hybrid planning action is aborted
          if (reaction_result.error_code.val != moveit_msgs::msg::MoveItErrorCodes::SUCCESS)
          {
            auto result = std::make_shared<moveit_msgs::action::HybridPlanning::Result>();
            result->error_code.val = reaction_result.error_code.val;
            result->error_message = reaction_result.error_message;
            hybrid_planning_goal_handle_->abort(result);
            RCLCPP_ERROR(LOGGER, "Hybrid Planning Manager failed to react to  '%s'", reaction_result.event.c_str());
          }
        };
    

자체 _Planner Logic Plugin_을 생성하려면 [PlannerLogicInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/hybrid_planning_manager/hybrid_planning_manager_component/include/moveit/hybrid_planning_manager/planner_logic_interface.hpp>)에서 상속받아야 합니다:
    
    
    class MyCunningLogic : public PlannerLogicInterface
    {
    public:
      // Brief constructor and destructor
      MyCunningLogic() = default;
      ~MyCunningLogic() = default;
    
      // The plugin needs a shared pointer to the hybrid planning manager to access its member functions like planGlobalTrajectory()
      bool initialize(const std::shared_ptr<moveit_hybrid_planning::HybridPlanningManager>& hybrid_planning_manager) override;
    
      // This function can be used to implement reaction to some default Hybrid Planning events
      ReactionResult react(const BasicHybridPlanningEvent& event) override;
    
      // Here are reactions to custom events encoded as string implemented
      ReactionResult react(const std::string& event) override;
    };
    

`react()` 함수의 가능한 구현은 [예시 논리 플러그인](<https://github.com/moveit/moveit2/blob/main/moveit_ros/hybrid_planning/hybrid_planning_manager/hybrid_planning_manager_component/include/moveit/hybrid_planning_manager/planner_logic_interface.hpp>)에서 볼 수 있듯이 이벤트를 행동에 매핑하는 switch-case 문을 포함할 수 있습니다.
