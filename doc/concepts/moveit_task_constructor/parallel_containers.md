---
source: https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/parallel_containers.html
---

# Parallel Containers[](<parallel_containers.md#parallel-containers> "Link to this heading")

Parallel containers combine a set of stages to allow planning alternate solutions.

Three stages provided by MTC to use within a parallel container:

  * `Alternatives`

  * `Fallback`

  * `Merger`




## Alternatives[](<parallel_containers.md#alternatives> "Link to this heading")

![../../../_images/alternatives.png](../../../_images/alternatives.png)

Alternatives 컨테이너는 병렬로 실행할 단계를 추가할 수 있습니다.

자식 단계의 모든 솔루션이 마지막에 수집되어 비용에 따라 정렬됩니다.

예시 - 여러 비용 항목을 사용한 궤적 계획.
    
    
    auto pipeline{ std::make_shared<solvers::PipelinePlanner>(node) };
    
    auto alternatives{ std::make_unique<Alternatives>("connect") };
    {
        auto connect{ std::make_unique<stages::Connect>(
             "path length", stages::Connect::GroupPlannerVector{ { "panda_arm", pipeline } }) };
        connect->setCostTerm(std::make_unique<cost::PathLength>());
        alternatives->add(std::move(connect));
    }
    {
        auto connect{ std::make_unique<stages::Connect>(
             "trajectory duration", stages::Connect::GroupPlannerVector{ { "panda_arm", pipeline } }) };
        connect->setCostTerm(std::make_unique<cost::TrajectoryDuration>());
        alternatives->add(std::move(connect));
    }
    t.add(std::move(alternatives));
    

## Fallbacks[](<parallel_containers.md#fallbacks> "Link to this heading")

![../../../_images/fallbacks.png](../../../_images/fallbacks.png)

Fallback 컨테이너는 자식 단계를 순서대로 실행하여 하나라도 성공을 반환하거나 모든 단계가 실패를 반환할 때까지 실행합니다.

예시 - 성공적인 솔루션을 얻을 때까지 다른 솔버를 하나씩 시도하여 계획하기.
    
    
    auto cartesian = std::make_shared<solvers::CartesianPath>();
    auto ptp = std::make_shared<solvers::PipelinePlanner>(node, "pilz_industrial_motion_planner", "PTP")
    auto rrtconnect = std::make_shared<solvers::PipelinePlanner>(node, "ompl", "RRTConnectkConfigDefault")
    
    // fallbacks to reach target_state
    auto fallbacks = std::make_unique<Fallbacks>("move to other side");
    
    auto add_to_fallbacks{ [&](auto& solver, auto& name) {
         auto move_to = std::make_unique<stages::MoveTo>(name, solver);
         move_to->setGroup("panda_arm");
         move_to->setGoal(target_state);
         fallbacks->add(std::move(move_to));
     } };
    add_to_fallbacks(cartesian, "Cartesian path");
    add_to_fallbacks(ptp, "PTP path");
    add_to_fallbacks(rrtconnect, "RRT path");
    

## Merger[](<parallel_containers.md#merger> "Link to this heading")

![../../../_images/merger.png](../../../_images/merger.png)

Merger 컨테이너의 단계는 서로 다른 문제를 결합하여, 즉, 서로 다른 계획 그룹에 대해 병렬로 계획을 수립합니다.

자식 단계의 모든 솔루션이 단일 솔루션으로 병렬 실행을 위해 병합됩니다.

예시 - 팔을 위치로 이동하면서 그리퍼를 열기
    
    
    auto cartesian_planner = std::make_shared<solvers::CartesianPath>();
    const auto joint_interpolation_planner = std::make_shared<moveit::task_constructor::solvers::JointInterpolationPlanner>();
    
    auto merger = std::make_unique<Merger>("move arm and close gripper");
    
    auto move_relative = std::make_unique<moveit::task_constructor::stages::MoveRelative>("Approach", cartesian_planner);
     merger->add(std::move(move_relative));
    
    auto move_to =
       std::make_unique<moveit::task_constructor::stages::MoveTo>("close gripper", joint_interpolation_planner);
    
    merger->add(std::move(move_to))
    
