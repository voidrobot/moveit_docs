---
source: https://moveit.picknik.ai/main/doc/how_to_guides/benchmarking/benchmarking_tutorial.html
---

# 플래닝 파이프라인 벤치마킹 방법[](<benchmarking_tutorial.md#how-to-benchmark-your-planning-pipeline> "이 제목으로 링크")

## 시작하기[](<benchmarking_tutorial.md#getting-started> "이 제목으로 링크")

아직 완료하지 않았다면, [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 반드시 수행하세요.

[벤치마킹 패키지](<https://github.com/moveit/moveit2/blob/main/moveit_ros/benchmarks>)는 MoveIt 플래닝 파이프라인을 벤치마킹하고 OMPL 플래너 아레나를 사용하여 통계를 집계하고 그래프로 표시하는 방법을 제공합니다. 아래 예시는 벤치마킹을 실행하는 방법을 보여줍니다.

## 예시[](<benchmarking_tutorial.md#example> "이 제목으로 링크")

예시를 실행하려면 `git lfs install`를 실행하여 git lfs를 설치하고, 워크스페이스에 [`moveit_benchmark_resources <https://github.com/moveit/moveit_benchmark_resources.git`_](<benchmarking_tutorial.md#id1>)를 클론해야 합니다.

다음 명령으로 벤치마킹을 시작합니다:
    
    
    ros2 launch moveit2_tutorials run_benchmarks.launch.py
    

`benchmarks.yaml`의 설정에 따라 완료까지 시간이 걸릴 수 있습니다. 벤치마킹 결과는 `/tmp/moveit_benchmarks/`에 저장됩니다. 벤치마킹 데이터를 분석하려면 로그 파일을 데이터베이스로 변환해야 합니다. 이는 moveit_ros_benchmarks 패키지에서 제공하는 스크립트를 사용하여 수행할 수 있습니다:
    
    
    ros2 run moveit_ros_benchmarks moveit_benchmark_statistics.py LOG_FILE_1 ... LOG_FILE_N
    

이 명령은 포함된 모든 벤치마킹 로그 파일의 데이터를 담은 데이터베이스를 생성합니다. 더 간단한 방법은 특정 저장소의 모든 로그 파일로부터 데이터베이스를 생성하는 것입니다. 예를 들어, 인수 `/tmp/moveit_benchmarks/*`를 사용하면 해당 디렉터리의 모든 로그 파일을 하나의 데이터베이스로 수집할 수 있습니다. 이 데이터베이스는 위의 명령을 실행한 위치에 `benchmark.db`라는 파일 이름으로 생성됩니다.

데이터베이스는 [plannerarena.org](<http://plannerarena.org>)에 파일을 업로드하여 결과를 대화형으로 시각화할 수 있습니다.

[![../../../_images/planners_benchmark.png](../../../_images/planners_benchmark.png) ](<../../../_images/planners_benchmark.png>)

## ROS 2 매개변수를 통한 벤치마킹 구성[](<benchmarking_tutorial.md#ros-2-parameters-to-configure-a-benchmark> "이 제목으로 링크")

벤치마킹은 ROS 2 매개변수 세트로 구성됩니다. 이러한 매개변수에 대한 자세한 내용은 [BenchmarkOptions.hpp](<https://github.com/moveit/moveit2/blob/main/moveit_ros/benchmarks/include/moveit/benchmarks/BenchmarkOptions.hpp>) 파일을 참조하세요.

## BenchmarkExecutor 클래스[](<benchmarking_tutorial.md#the-benchmarkexecutor-class> "이 제목으로 링크")

이 클래스는 제공된 `BenchmarkOptions` 인스턴스의 매개변수를 준수하는 `MotionPlanRequests` 세트를 생성하고, 지정된 모든 플래너에 대해这些请求을 실행합니다. `BenchmarkOptions`에서 쿼리, `goal_constraints`, 및 `trajectory_constraints`는 별도의 쿼리로 처리됩니다. `start_states` 세트가 지정된 경우, 각 쿼리, `goal_constraint`, 및 `trajectory_constraint`은 각 시작 상태에 대해 시도됩니다(쿼리의 기존 시작 상태는 무시됨). 마찬가지로, (선택적) 경로 제약 조건 세트는 시작 쿼리와 시작 `goal_constraint` 쌍과 조합적으로 결합됩니다(쿼리의 기존 `path_constraint`은 무시됨). 작업 공간이 지정된 경우, 기존 작업 공간 매개변수를 재정의합니다.

벤치마킹 파이프라인은 `MoveGroup`을 사용하지 않습니다. 대신, 지정된 모든 `PlanningRequestAdapters`를 포함하여 플래닝 파이프라인을 직접 초기화하고 실행합니다. 이는 특히 스무딩 어댑터의 효과를 벤치마킹할 때 유용합니다.

`BenchmarkExecutor` 클래스를 상속받아 하나 이상의 가상 함수를 오버라이드함으로써 벤치마크 실행을 커스터마이징할 수 있습니다. 예를 들어, `initializeBenchmarks()` 또는 `loadBenchmarkQueryData()` 함수를 오버라이드하여 벤치마크 쿼리를 직접 지정하고 ROS 창고를 사용하지 않고 커스텀 플래닝 씬을 제공할 수 있습니다.

또한, 파생 클래스에서 커스터마이징을 쉽게 하기 위한 다음과 같은 함수 세트가 존재합니다:

  * `preRunEvent`: 각 `solve` 호출 바로 전에 호출됨

  * `postRunEvent`: 각 `solve` 호출 바로 직후에 호출됨

  * `plannerSwitchEvent`: 벤치마킹 중 플래너가 변경될 때 호출됨

  * `querySwitchEvent`: 새로운 벤치마크 문제가 실행되기 바로 전에 호출됨




참고: 여기서 벤치마크는 특정 `PlanningScene`, 시작 상태, 목표 제약 조건 / `trajectory_constraints`, 및 (선택 사항인) `path_constraints`의 구체적인 인스턴스를 의미합니다. 실행은 특정 플래너가 벤치마크를 풀기 위한 한 번의 시도를 의미합니다.
