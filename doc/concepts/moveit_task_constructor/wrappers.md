---
source: https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/wrappers.html
---

# Wrappers[](<wrappers.md#wrappers> "Link to this heading")

Wrappers는 다른 스테이지를 캡슐화하여 결과를 수정하거나 필터링합니다.

MTC는 다음의 wrapper 스테이지를 제공합니다:

  * `ComputeIK`

  * `PredicateFilter`

  * `PassThrough`




## ComputeIK[](<wrappers.md#computeik> "Link to this heading")

`ComputeIK`은 `Generate Pose` 스테이지에 의해 Cartesian 공간에서 생성된 자세의 역기구학을 계산하기 위한 pose 생성자 스테이지의 wrapper입니다.

사용자가 설정해야 하는 속성[](<wrappers.md#id2> "Link to this table") 속성 이름 | 속성을 설정하는 함수 | 설명  
---|---|---  
eef | void setEndEffector(std::string eef) | 엔드 이펙터 그룹 이름  
group | void setGroup(std::string group) | 활성 그룹 이름. 제공되지 않을 경우 eef에서 유도됩니다.  
max_ik_solutions | void setMaxIKSolutions(uint32_t n) | 기본값은 1입니다.  
ignore_collisions | void setIgnoreCollisions(bool flag) | 기본값은 false입니다.  
min_solution_distance | void setMinSolutionDistance(double distance) | 동일한 대상에 대한 별도 IK 솔루션 사이의 최소 거리. 기본값은 0.1입니다.  
  
[ComputeIK API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1ComputeIK.html>).

코드 예시
    
    
    auto stage = std::make_unique<moveit::task_constructor::stages::GenerateVacuumGraspPose>("generate pose");
    auto wrapper = std::make_unique<moveit::task_constructor::stages::ComputeIK>("pose IK", std::move(stage));
    wrapper->setTimeout(0.05);
    wrapper->setIKFrame("tool_frame");
    wrapper->properties().configureInitFrom(moveit::task_constructor::Stage::PARENT, { "eef", "group" }); // 부모 스테이지에서 속성 값 유도
    wrapper->properties().configureInitFrom(moveit::task_constructor::Stage::INTERFACE, { "target_pose" }); // 자식 스테이지에서 속성 값 유도
    
    // 사용자는 grasp 솔루션이 생성될 때 콜백 함수를 추가할 수 있습니다.
    // 여기서 publishGraspSolution이라는 사용자 정의 함수를 추가하여 특정 토픽에 grasp 솔루션을 게시할 수 있습니다.
    wrapper->addSolutionCallback(
        [this](const moveit::task_constructor::SolutionBase& solution) { return publishGraspSolution(solution); });
    

## PredicateFilter[](<wrappers.md#predicatefilter> "Link to this heading")

`PredicateFilter`는 사용자 정의 기준으로 생성된 솔루션을 필터링하는 스테이지 wrapper입니다.

사용자가 설정해야 하는 속성[](<wrappers.md#id3> "Link to this table") 속성 이름 | 속성을 설정하는 함수 | 설명  
---|---|---  
predicate | void setPredicate(std::function<bool(const SolutionBase, std::string)> predicate) | 솔루션을 필터링하는 조건자  
ignore_filter | void setIgnoreFilter(bool ignore) | 조건자를 무시하고 모든 솔루션을 전달  
  
[PredicateFilter API 문서](<https://moveit.github.io/moveit_task_constructor/_static/classmoveit_1_1task__constructor_1_1stages_1_1PredicateFilter.html>).

코드 예시
    
    
    auto current_state = std::make_unique<moveit::task_constructor::stages::CurrentState>(kStageNameCurrentState);
    
    // Predicate 필터를 사용하여 계획 장면에서 어떤 링크도 충돌 상태이면 MTC 작업을 실패시킵니다.
    auto applicability_filter =
        std::make_unique<moveit::task_constructor::stages::PredicateFilter>("current state", std::move(current_state));
    
    applicability_filter->setPredicate([this](const moveit::task_constructor::SolutionBase& s, std::string& comment) {
      if (s.start()->scene()->isStateColliding())
      {
        // 충돌 중인 링크들을 가져옵니다
        std::vector<std::string> colliding_links;
        s.start()->scene()->getCollidingLinks(colliding_links);
    
        // 결과를 게시합니다
        publishLinkCollisions(colliding_links);
    
        comment = "링크가 충돌 상태입니다";
        return false;
      }
      return true;
    });
    

## PassThrough[](<wrappers.md#passthrough> "Link to this heading")

`PassThrough`는 솔루션을 전달하는 일반 wrapper입니다. 이 wrapper는 Stage::setCostTerm을 통해 맞춤형 `CostTransform`을 설정하여 원래 값을 잃지 않으면서 솔루션의 비용을 변경하는 데 유용합니다.
