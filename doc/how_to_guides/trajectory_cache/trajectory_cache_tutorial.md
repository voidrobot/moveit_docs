---
source: https://moveit.picknik.ai/main/doc/how_to_guides/trajectory_cache/trajectory_cache_tutorial.html
---

# 퍼지-매칭 트래젝토리 캐시 - 빠른 시작 가이드[](<trajectory_cache_tutorial.md#fuzzy-matching-trajectory-cache-quickstart-guide> "이Heading에 대한 링크")

퍼지-매칭 트래젝토리 캐시를 사용하면 `MotionPlanRequest` 및 `GetCartesianPath` 요청과 트래젝토리를 기준으로 퍼지 매칭하여 조작기 트래젝토리를 삽입하고 가져올 수 있습니다.

캐시는 임의의 관절 수를 가진 조작기 및 다수의 move 그룹에서 작동합니다. 또한, 캐시는 가져온 트래젝토리의 가지치기와 순위 매기기를 지원하며, 사용자 정의 기능 키잉, 캐시 삽입, 캐시 가지치기 및 캐시 정렬 로직을 주입하기 위한 확장 포인트도 제공합니다.

트래젝토리 캐시가 작동하는 모습을 보여주는 소개 영상입니다.

자세한 내용은 [패키지 README](<https://github.com/moveit/moveit2/blob/main/moveit_ros/trajectory_cache/README.md>)를 참조하거나, [ROSCon 2024 강연](<https://vimeo.com/1024968990>) 및 [슬라이드](<https://roscon.ros.org/2024/talks/A_Fuzzy-Matching_Trajectory_Cache_for_MoveIt_2.pdf>)를 확인해 보세요!

경고

캐시는 충돌 감지 및 기타 특정 제약 조건(예: 다자유도 관절, 계획 장면, 제약 영역, 가시성 제약 조건)을 지원하지 않습니다!

캐시는 충돌 및 이들 제약 조건을 무시한 채 트래젝토리를 삽입하고 가져옵니다. 계획 장면이 캐시 조회 사이에 크게 변할 것으로 예상된다면, 가져온 계획에 대한 충돌 검증을 반드시 수행해야 합니다.

## 빠른 사용 예시[](<trajectory_cache_tutorial.md#quick-example-usage> "이Heading에 대한 링크")

**PRE-REQUISITE** : `warehouse_plugin` ROS 매개변수를 설치한 [warehouse_ros](<https://github.com/moveit/warehouse_ros>) 플러그인으로 설정해야 하며, 이는 캐시에 사용할 데이터베이스 백엔드를 결정합니다.
    
    
    auto cache = std::make_shared<TrajectoryCache>(node);
    cache->init(/*db_host=*/":memory:", /*db_port=*/0, /*exact_match_precision=*/1e-6);
    
    auto default_features = TrajectoryCache::getDefaultFeatures(start_tolerance, goal_tolerance);
    std::string TrajectoryCache::getDefaultSortFeature();  // 계획 실행 시간 기준으로 정렬
    
    move_group.setPoseTarget(...);
    moveit_msgs::msg::MotionPlanRequest motion_plan_req_msg;
    move_group.constructMotionPlanRequest(motion_plan_request_msg);
    
    auto fetched_trajectory =  // 계획 대신 캐시 가져오기 사용!
        cache->fetchBestMatchingTrajectory(*move_group_interface, robot_name, motion_plan_req_msg,
                                          /*features=*/default_features,
                                          /*sort_by=*/TrajectoryCache::getDefaultSortFeature(),
                                          /*ascending=*/true);
    
    if (fetched_trajectory)    // 훌륭! 캐시 히트가 발생하여 트래젝토리를 실행할 수 있습니다.
    {
      move_group.execute(*fetched_trajectory);
    }
    else                       // 아니라면, 계획하고 캐시에 저장하여 나중에 사용!
    {
      moveit::planning_interface::MoveGroupInterface::Plan plan;
      if (move_group.plan(plan) == moveit::core::MoveItErrorCode::SUCCESS)
      {
        cache->insertTrajectory(
            *interface, robot_name, std::move(plan_req_msg), std::move(plan),
            /*cache_insert_policy=*/BestSeenExecutionTimePolicy(),
            /*prune_worse_trajectories=*/true, /*additional_features=*/{});
      }
    }
    

위의 예시와 동일한 카르테시안 변형 메서드도 존재합니다.

자세한 내용은 [moveit_ros::trajectory_cache::TrajectoryCache](<../../../api/html/classmoveit__ros_1_1trajectory__cache_1_1TrajectoryCache.html>)의 포괄적인 API 문서를 참조하세요.

## 왜 캐시가 필요한가?[](<trajectory_cache_tutorial.md#why-a-cache> "이Heading에 대한 링크")

트래젝토리 캐시는 다음과 같은 장점을 제공합니다:

  * 계획 시간 단축

  * 확률적 계획기와 함께 사용할 때 일관되고 예측 가능한 동작 허용

    * 효과적으로 움직임을 "고정"할 수 있음




이를 설명하기 위해, MoveIt의 계획기는 일반적으로 두 가지 주요 범주로 구분됩니다: 확률적/확률 기반 계획기와 최적화 기반 계획기입니다. 확률 기반 계획기는 빠르지만 일반적으로 비결정적이며, 최적화 기반 계획기는 보통 느리지만 결정적입니다.

이 문제를 해결하는 한 가지 방법은 사전 계획을 수립하고 로봇 트래젝토리를 수동으로 선택 및 레이블링하여 트래젝토리 데이터베이스에 "고정한" 다음 이름으로 재생하는 것입니다. 이렇게 하면 재계획에 시간을 들일 필요가 없으며, 움직임이 일정하고 반복 가능하도록 보장할 수 있습니다. 그러나 이 접근 방식은 유연성이 떨어지고 재사용하기 어렵습니다.

트래젝토리 캐시는 사용자가 성공적인 계획을 "고정"하여 저장할 수 있도록 함으로써 이 방식을 개선합니다. **또한** 계획 요청 자체를 키로 사용하여 보다 일반적이고 직관적인 방식으로 이러한 계획을 조회할 수 있게 합니다. 이렇게 함으로써 캐시는 계획 호출을 대체할 수 있습니다.

또한, 이 트래젝토리 캐시의 특정 속성은 다음과 같은 추가적인 독특한 이점을 제공합니다:

  1. 퍼지 매칭을 통해 "고정된" 계획은 훨씬 더 쉽게 조회하고 재사용할 수 있으며, 동시에 캐시 히트 확률도 증가시킵니다.

  2. 트래젝토리 순위 매기기 기능을 사용할 경우, 충분한 실행 횟수를 가진 확률적 계획기와 함께 사용하면 캐시가 점점 더 최적인 계획으로 수렴하게 됩니다.




마지막으로, 캐시는 가지치기를 활용하여 가져오기 시간을 최적화하고, 키 요청의 기능을 "정규화"하여 캐시 히트 확률을 높이는 방법도 모색합니다.

캐시의 작동 방식 및 캐시 항목을 키로 사용하는 특정 기능에 대한 자세한 내용은 [패키지 README](<https://github.com/moveit/moveit2/blob/main/moveit_ros/trajectory_cache/README.md>) 및 [moveit_ros::trajectory_cache::TrajectoryCache](<../../../api/html/classmoveit__ros_1_1trajectory__cache_1_1TrajectoryCache.html>)와 관련된 클래스의 포괄적인 API 문서를 참조하세요.

## 작동 원리[](<trajectory_cache_tutorial.md#working-principle> "이Heading에 대한 링크")

계획 요청의 기능(예: 시작, 목표 및 제약 조건)이 캐시의 항목과 "충분히 가까우면", 캐시된 트래젝토리를 해당 요청에 재사용할 수 있어 계획 단계를 건너뛸 수 있습니다.

캐시는 계획 요청과 계획 응답에서 이러한 기능을 추출하여 캐시 데이터베이스에 저장합니다. 새로운 계획 요청을 사용하여 일치하는 계획을 가져오려고 시도할 때, 캐시는 유사한 요청을 키로 하는 기존 캐시 항목과 퍼지 매칭을 시도합니다. "충분히 가까움"에 해당하는 모든 일치 항목은 계획 재사용을 위한 유효한 캐시 히트로 반환되며, 여기서 "충분히 가까움"의 정의는 추출 중인 기능의 유형에 따라 달라집니다.

캐시의 작동 방식 및 캐시 항목을 키로 사용하는 특정 기능에 대한 자세한 내용은 [패키지 README](<https://github.com/moveit/moveit2/blob/main/moveit_ros/trajectory_cache/README.md>) 및 [moveit_ros::trajectory_cache::TrajectoryCache](<../../../api/html/classmoveit__ros_1_1trajectory__cache_1_1TrajectoryCache.html>)와 관련된 클래스의 포괄적인 API 문서를 참조하세요.

## 데모[](<trajectory_cache_tutorial.md#demo> "이Heading에 대한 링크")

트래젝토리 캐시 데모입니다.

(영상은 4배속으로 재생됩니다.)

이 데모는 `rviz_visual_tools` 대화 상자를 사용하여 진행할 수 있는 4단계로 구성되어 있으며, 함께 캐시의 기능을 강조하여 보여줍니다.

  1. 계획 및 캐시 저장 (가지치기 없음)

  2. 계획 및 캐시 저장 (가지치기 포함)

  3. 캐시에서 가져오기 및 실행 (가지치기를 포함하면서 계획 및 캐시 저장 계속)

  4. 캐시에서 가져오기 및 실행, 다만 큰 시작 허용 오차를 사용


또한, [데모 소스 코드 자체](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/trajectory_cache/src/trajectory_cache_demo.cpp>)에는 주석과 튜토리얼 설명이 풍부하게 포함되어 있어 코드를 inspection하고 더 깊이 파고들고자 하는 분들에게 유용할 것입니다.

### 사전 조건[](<trajectory_cache_tutorial.md#pre-requisites> "이Heading에 대한 링크")

[moveit2_tutorials](<https://github.com/moveit/moveit2_tutorials>) 패키지를 빌드하고 워크스페이스를 소스하여 데모를 실행할 수 있도록 준비해야 합니다.

### 데모 실행 방법[](<trajectory_cache_tutorial.md#running-the-demo> "이Heading에 대한 링크")

한 터미널에서 move 그룹을 시작합니다:
    
    
    ros2 launch moveit2_tutorials trajectory_cache_move_group.launch.py
    

또 다른 터미널에서 데모를 시작합니다:
    
    
    ros2 launch moveit2_tutorials trajectory_cache_demo.launch.py
    

비디오와 유사한 화면을 볼 수 있으며, 다만 무작위로 생성된 목표 자세가 다를 뿐입니다.

rviz 창에서 `next`를 클릭하여 데모를 진행하세요.

참고

가끔 무작위로 생성된 데모 목표 자세가 도달 불가능하거나(`move_group`이 제대로 초기화되지 않는 경우) 데모가 첫 번째 단계에서 계획 호출 실패 또는 기타 문제로 인해 중단될 수 있습니다.

이 경우에는 데모를 다시 시작하여 새로운 무작위 목표 자세를 생성하고 문제를 해결하세요.

### 데모 구성 방법[](<trajectory_cache_tutorial.md#configuring-the-demo> "이Heading에 대한 링크")

또한, 데모의 런치 파일에는 런치 인수가 노출되어 있어 데모의 다양한 측면을 변경할 수 있습니다. 구성 가능한 모든 런치 인수의 목록은 [데모의 런치 파일](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/how_to_guides/trajectory_cache/launch/trajectory_cache_demo.launch.py>)에서 확인할 수 있습니다.

예를 들어, 메모리 대신 디스크 경로에 캐시를 저장하고 로드하도록 지정할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials trajectory_cache_demo.launch.py cache_db_host:="<some_directory>/trajectory_cache_demo.db
    

그러고 나면, 디스크 경로를 지정했으며 데모가 기본적으로 SQLite를 사용하므로, [SQLite 데이터베이스 브라우저](<https://sqlitebrowser.org/>)를 사용하여 캐시 데이터베이스 파일을 검사할 수 있습니다.

### 1\. 캐시 без 가지치기[](<trajectory_cache_tutorial.md#cachenopruning> "이Heading에 대한 링크")

데모의 첫 번째 단계에서는 가지치기 없이 단일 시작점에서 여러 목표 자세로의 트래젝토리 캐시 삽입 및 가져오기 기능을 보여줍니다.

좌측 상단의 텍스트에는 데모 단계 이름과 캐시의 현재 상태에 대한 유용한 정보가 표시됩니다.

[![../../../_images/demo_CacheNoPruning_title_and_statistics.png](../../../_images/demo_CacheNoPruning_title_and_statistics.png) ](<../../../_images/demo_CacheNoPruning_title_and_statistics.png>)

이 단계에서는 현재 목표에 대해 계획기를 여러 번 실행하고 매번 캐시 삽입을 시도합니다. 또한 특정 목표에 대해 일치하는 모든 계획을 가져와 시각화하고, 가장 잘 일치하는 계획도 시각화합니다.

시각화를 해석하는 방법은 다음과 같습니다:

  * **반투명한 어두운 회색** 트래젝토리 선은 현재 목표에 대한 **계획된 트래젝토리**입니다.

  * **흰색** 트래젝토리 선은 **캐시에 저장된 트래젝토리**입니다.

  * **노란색** 트래젝토리 선은 시작 조건 및 계획 요청과 일치하는 **캐시된 트래젝토리**입니다.

  * **녹색** 트래젝토리 선은 주어진 시작 조건 및 계획 요청에 대한 실행 시간 기준으로 가장 잘 일치하는 **캐시된 트래젝토리**입니다.


[![../../../_images/demo_CacheNoPruning_cache_visualization.png](../../../_images/demo_CacheNoPruning_cache_visualization.png) ](<../../../_images/demo_CacheNoPruning_cache_visualization.png>)

참고

시각화는 주어진 목표에 대해 "일치하는" 트래젝토리를 가져올 수 있고, 또한 가져온 계획 중에서 어떤 것이 "최적"인지 순위를 매겨 결정할 수 있음을 보여줍니다.

참고

시각화에서 녹색 트래젝토리(최적 트래젝토리)가 다른 후보 계획들에 비해 훨씬 더 최적임을 알 수 있을 것입니다.

또한 대부분의 경우 가져오기 시간이 계획 시간보다 짧으며, 이 경우에도 장애물이 없음에도 불구하고 캐시가 계획 프로세스 시간을 절약하고 있음을 보여줍니다.

기본 캐시 삽입 정책은 현재까지 가장 좋은 실행 시간을 가진 계획만 캐시에 삽입합니다. 따라서 계획된 모든 트래젝토리가 캐시에 삽입되는 것은 아닙니다.

캐시에 저장된 더 나은 계획을 저장함으로써 캐시된 계획의 수가 시간이 지남에 따라 안정화되는 것을 확인할 수 있습니다.

데모 단계를しばらく 실행하여 캐시를 채운 다음, `rviz_visual_tools` 대화 상자에서 `next`를 클릭하여 데모를 다음 단계로 진행하세요. 여기서 최적이 아닌 캐시 항목을 가지치기할 예정입니다.

### 2\. 가지치기가 포함된 캐시[](<trajectory_cache_tutorial.md#cachewithpruning> "이Heading에 대한 링크")

데모의 두 번째 단계에서는 가지치기가 포함된 단일 시작점에서 여러 목표 자세로의 트래젝토리 캐시 삽입 및 가져오기 기능을 보여줍니다.

캐시 가지치기는 캐시 데이터베이스 저장 공간을 절약하고 캐시 가져오기 효율성을 높이기 위해 캐시 내 트래젝토리 수를 줄이는 데 권장됩니다.

[![../../../_images/demo_CacheWithPruning_title_and_statistics.png](../../../_images/demo_CacheWithPruning_title_and_statistics.png) ](<../../../_images/demo_CacheWithPruning_title_and_statistics.png>)

또한 `delete_worse_trajectories` 매개변수가 `true`로 설정되는 것을 확인할 수 있습니다.

[![../../../_images/demo_CacheWithPruning_delete_worse_trajectories.png](../../../_images/demo_CacheWithPruning_delete_worse_trajectories.png) ](<../../../_images/demo_CacheWithPruning_delete_worse_trajectories.png>)

계획이 계속 진행됨에 따라 캐시 항목이 점진적으로 가지치기되어 결국 각 목표당 하나의 "최적" 트래젝토리로 수렴하는 것을 볼 수 있습니다.

[![../../../_images/demo_CacheWithPruning_cache_visualization.png](../../../_images/demo_CacheWithPruning_cache_visualization.png) ](<../../../_images/demo_CacheWithPruning_cache_visualization.png>)

캐시가 수렴하는 데 여러 번의 계획 실행이 필요한 이유는 현재 계획 실행에서 얻은 계획만 삽입을 시도하기 때문이며, 캐시는 기본적으로 실행 시간을 기준으로 현재 삽입 후보보다 나쁜 정확히 일치하는 캐시 항목만 가지치기하기 때문입니다. 따라서 어떤 계획이 가지치기되려면 해당 계획이 기존 항목보다 더 좋아야 합니다.

참고

즉시 모든 나쁜 계획을 가지치기하고 싶다면, 최적의 계획을 가져온 다음それを 다시 삽입하여 가지치기를 유도할 수 있습니다.

`rviz_visual_tools` 대화 상자에서 `next`를 클릭하여 데모를 다음 단계로 진행하세요. 여기서 실행이 시작됩니다.

### 3\. 캐시를 사용한 실행[](<trajectory_cache_tutorial.md#executewithcache> "이Heading에 대한 링크")

데모의 세 번째 단계에서는 실행이 시작됩니다.

이제 캐시 계획 및 저장에 카르테시안 계획도 포함됩니다. 시간이 지남에 따라 캐시된 계획의 수가 증가할 것으로 예상되며, 카르테시안 계획도 포함됩니다.

[![../../../_images/demo_CacheAndExecute_title_and_statistics.png](../../../_images/demo_CacheAndExecute_title_and_statistics.png) ](<../../../_images/demo_CacheAndExecute_title_and_statistics.png>)

실행된 트래젝토리가 항상 녹색 트래젝토리로 표시된 가장 잘 일치하는 트래젝토리에 고정되어 있음을 확인할 수 있습니다.

[![../../../_images/demo_CacheAndExecute_best_trajectory.png](../../../_images/demo_CacheAndExecute_best_trajectory.png) ](<../../../_images/demo_CacheAndExecute_best_trajectory.png>)

또한, 일치 가능한 트래젝토리 세트(흰색으로 표시됨)가 더 제한된 집합임을 알 수 있습니다. 이는 캐시가 분할 가능하고, 그들을 키로 하는 제약 조건에 의해 일치하지 않는 항목을 필터링할 수 있음을 보여줍니다.

시각화를 해석하는 방법은 이전과 동일하며 다음과 같습니다:

  * **새로 추가** : **회색** 트래젝토리 선은 캐시에 있는 **일치하지 않는 트래젝토리**입니다.


[![../../../_images/demo_CacheAndExecute_matchable_plans.png](../../../_images/demo_CacheAndExecute_matchable_plans.png) ](<../../../_images/demo_CacheAndExecute_matchable_plans.png>)

`rviz_visual_tools` 대화 상자에서 `next`를 클릭하여 데모를 다음 단계로 진행하세요. 여기서 캐시의 퍼지 매칭 기능과 높은 시작 허용 오차의 영향을 보여줄 것입니다.

### 4\. 높은 시작 허용 오차[](<trajectory_cache_tutorial.md#highstarttolerance> "이Heading에 대한 링크")

데모의 마지막 단계에서는 비권장되는 높은 시작 허용 오차를 설정하여 캐시의 퍼지 매칭 기능을 보여줍니다.

[![../../../_images/demo_HighStartTolerance_title_and_statistics.png](../../../_images/demo_HighStartTolerance_title_and_statistics.png) ](<../../../_images/demo_HighStartTolerance_title_and_statistics.png>)

시작 허용 오차를 0.025에서 2로 증가시켰으며, 이는 시작 로봇 관절 상태당 2 라디안 및 시작 제약 조건당 2 단위까지의 편차를 허용하여 목표에 대한 엄격한 허용 오차를 유지하면서 트래젝토리가 일치하도록 함을 의미합니다.

[![../../../_images/demo_HighStartTolerance_tolerance.png](../../../_images/demo_HighStartTolerance_tolerance.png) ](<../../../_images/demo_HighStartTolerance_tolerance.png>)

시각화를 해석하는 방법은 이전과 동일하며 다음과 같습니다:

  * **새로 추가** : **빨간색** 선은 로봇 상태와 매칭된 트래젝토리 간의 **차이**입니다.


[![../../../_images/demo_HighStartTolerance_diff_to_trajectory.png](../../../_images/demo_HighStartTolerance_diff_to_trajectory.png) ](<../../../_images/demo_HighStartTolerance_diff_to_trajectory.png>)

이제 로봇은 특정 시작 상태에서 현재 상태보다 더 멀리 있는 시작 상태를 가진 매칭된 트래젝토리를 사용하며, 이 차이는 두꺼운 빨간색 선으로 시각화됩니다.

이는 해당 매칭된 트래젝토리가 실행 시간이 더 짧아 "최적"으로 판단되었기 때문이며, 이제 더 높은 시작 허용 오차로 인해 매칭이 가능해졌기 때문입니다. 이로 인해 캐시가 퍼지 매칭을 처리할 수 있음을 보여주지만, 이 경우 시작 허용 오차가 비권장적으로 높아 로봇이 트래젝토리의 시작 부분으로 격렬하게 "스냅"하게 될 수 있음을 나타냅니다.

## 모범 사례[](<trajectory_cache_tutorial.md#best-practices> "이Heading에 대한 링크")

이 하우투 가이드를 마치며, 캐시를 가장 효과적으로 사용하는 방법에 대한 몇 가지 제안을 드리고자 합니다.

**충돌 감지**

캐시가 아직 충돌 감지를 지원하지 않으므로:

  * 계획 장면과 장애물이 정적인 상태를 유지하도록 하거나,

  * 가져온 계획을 별도로 충돌 검증합니다.

  * 보너스: `TrajectoryCache::Options::num_additional_trajectories_to_preserve_when_deleting_worse` 옵션을 사용하여 가지치기 후 여러 개의 트래젝토리를 보존함으로써 장애물을 피할 수 있을 만큼 다양한 타당한 트래젝토리를 저장하고, 최악부터 최선까지 순서대로 각 트래젝토리를 검증하여 충돌을 피할 수 있습니다.




**캐시 히트 증가**

  * 로봇을 알려진 정적 자세(예: 홈 자세)로 이동시킨 후 캐시에서 가져오기를 수행합니다.

  * 반복적이고 비동적인 동작이 likely한 상황에서 캐시를 사용합니다.

  * 시작 허용 오차를 느슨하게 하고 목표 허용 오차를 엄격하게 유지합니다.




## 추가 자료[](<trajectory_cache_tutorial.md#further-reading> "이Heading에 대한 링크")

### 맞춤형 동작[](<trajectory_cache_tutorial.md#customizable-behavior> "이Heading에 대한 링크")

사용자 정의 기능을 키로 사용하도록 캐시를 확장하고, 캐시 삽입, 정렬 및 가지치기 로직을 변경하는 것도 가능합니다. 이를 위해서는 기능 및 캐시 삽입 정책 인터페이스를 구현한 후, 적절한 캐시 메서드에 주입하면 됩니다.

예를 들어, 캐시 키로 사용할 자체 기능 추출기를 작성하고 다음과 같은 기능을 기반으로 캐시 항목의 삽입 또는 가지치기 시점을 결정할 수 있습니다:

  * 최소 저지 시간

  * 경로 길이

  * 이 패키지에서 지원하지 않는 기타 모든 기능!


참조:

  * [FeaturesInterface<FeatureSourceT](<https://github.com/moveit/moveit2/blob/main/moveit_ros/trajectory_cache/include/moveit/trajectory_cache/features/features_interface.hpp>)

  * [CacheInsertPolicyInterface](<https://github.com/moveit/moveit2/blob/main/moveit_ros/trajectory_cache/include/moveit/trajectory_cache/cache_insert_policies/cache_insert_policy_interface.hpp>)



