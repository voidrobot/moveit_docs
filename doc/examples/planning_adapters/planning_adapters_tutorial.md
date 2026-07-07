---
source: https://moveit.picknik.ai/main/doc/examples/planning_adapters/planning_adapters_tutorial.html
---

# Planning Adapter 튜토리얼[](<planning_adapters_tutorial.md#planning-adapter-tutorials> "이동하기")

Planing Request Adapters는 MoveIt에서 모션 플래너의 궤적을 수정(전처리 및/또는 후처리)하는 개념입니다. MoveIt에 포함된 기존 계획 어댑터의 예로는 AddTimeParameterization, ValidateWorkspaceBounds, FixStartBounds, CheckStartStateCollision, CHOMPOptimizerAdapter 등이 있습니다. ! Planning Adapter 개념을 사용하면 여러 모션 계획 알고리즘을 파이프라인에 결합하여 견고한 모션 계획을 생성할 수 있습니다. 예를 들어, OMPL이 생성한 초기 계획을 CHOMP가 최적화하여 OMPL이나 CHOMP만 단독으로 사용했을 때보다 더 나은 모션 계획을 만들 수 있습니다. 마찬가지로, Planning Adapter 개념을 사용하면 로봇이 작동하는 환경에 따라 다른 모션 플래너를 혼합하여 사용할 수 있습니다. 이 섹션에서는 다양한 모션 플래너를 혼합하여 사용하는 단계별 튜토리얼을 제공하고, 어떤 상황에서 특정 모션 플래너를 사용해야 하는지에 대한 통찰력도 제공합니다.

## 시작하기[](<planning_adapters_tutorial.md#getting-started> "이동하기")

아직 하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

또한 [Visualization with MoveIt RViz Plugin](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)의 단계를 완료했는지 확인해야 합니다.

## 필수 조건[](<planning_adapters_tutorial.md#prerequisites> "이동하기")

>   1. 최신 버전의 MoveIt이 설치되어 있어야 합니다. ROS Melodic에서는 MoveIt을 소스에서 빌드해야 합니다. CHOMP와 STOMP는 공식 릴리스에 포함되어 있지 않기 때문에 소스에서 빌드하는 것이 필요하며, 따라서 바이너리 패키지에 포함되어 있지 않습니다. 아래에서 이 과정을 단계별로 안내합니다.
> 
>   2. 로봇에 Planning Adapters를 사용하려면 이미 로봇용 MoveIt 구성 패키지가 있어야 합니다. 예를 들어, Panda 로봇을 사용 중이라면おそらく `panda_moveit_config`라고 불릴 것입니다. 이는 일반적으로 [MoveIt Setup Assistant](<../setup_assistant/setup_assistant_tutorial.md>)를 사용하여 빌드됩니다.
> 
> 


## 소스에서 MoveIt 설치하기[](<planning_adapters_tutorial.md#installing-moveit-from-source> "이동하기")

작업 공간에 패키지를 추가하거나 제거할 때마다 작업 공간을 정리하고 새로 누락된 의존성을 설치하기 위한 명령을 다시 실행해야 합니다. 시스템 전체에 설치된 MoveIt의 참조를 제거하려면 작업 공간을 정리하세요:
    
    
    cd ~/ws_moveit/src
    catkin clean
    

이제 MoveIt 홈페이지의 지침에 따라 [소스에서 MoveIt Melodic 설치하기](<http://moveit.ros.org/install/source/>)를 따르세요. 이미 Catkin 작업 공간을 가지고 있어야 하므로 **Prerequisites** 섹션은 건너뛸 수 있습니다.

설정 파일을 다시 소스하세요:
    
    
    source ~/ws_moveit/devel/setup.bash
    

## 모션 플래너와 함께 Planning Request Adapter 사용하기[](<planning_adapters_tutorial.md#use-a-planning-request-adapter-with-your-motion-planner> "이동하기")

이 섹션에서는 사용자가 다양한 모션 플래너를 혼합하여 사용하는 다양한 방법을 제공합니다. 이 튜토리얼의 주요 초점은 OMPL, CHOMP 및 STOMP에 맞춰져 있습니다. 이들만이 현재 MoveIt에서 지원하는 플래너이기 때문입니다.

### OMPL을 CHOMP의 전처리기로 실행하기[](<planning_adapters_tutorial.md#running-ompl-as-a-pre-processor-for-chomp> "이동하기")

여기서는 다른 계획 알고리즘으로 얻은 계획을 최적화하는 후처리 기법으로 CHOMP를 사용하는 방법을 보여줍니다. 이러한 방식의 직관은 다음과 같습니다: 일부 랜덤화된 계획 알고리즘이 CHOMP에 대한 초기 추정치를 생성하고, CHOMP는 이 추정치를 받아 궤적을 추가로 최적화합니다. 이를 달성하려면 다음 단계를 따르세요:

  1. 로봇의 `<robot_moveit_config>/launch` 폴더에서 `ompl_planning_pipeline.launch` 파일을 엽니다. Panda 로봇의 경우 이 [파일](<https://github.com/moveit/panda_moveit_config/blob/melodic-devel/launch/ompl_planning_pipeline.launch.xml>)입니다. 이 런치 파일을 편집하여 `<arg name="planning_adapters">`가 언급된 줄을 찾아 다음 값으로 변경하세요:
         
         <arg name="planning_adapters"
              value="default_planning_request_adapters/AddTimeParameterization
                     default_planning_request_adapters/ValidateWorkspaceBounds
                     default_planning_request_adapters/CheckStartStateBounds
                     default_planning_request_adapters/CheckStartStateCollision
                     chomp/OptimizerAdapter" />
         

  2. `planning_adapters`의 값은 언급된 어댑터가 호출되는 순서를 나타냅니다. 여기서 순서가 중요합니다. CHOMP 어댑터 내부에서는 CHOMP 최적화 솔버를 호출하기 전에 OMPL이 호출되므로, CHOMP는 OMPL이 계산한 초기 경로를 시작점으로 사용하여 이를 추가로 최적화합니다.

  3. `<rosparam command="load" file="$(find panda_moveit_config)/config/ompl_planning.yaml"/>`가 언급된 줄을 찾고, 이 줄 다음에 다음을 추가하세요:
         
         <rosparam command="load" file="$(find panda_moveit_config)/config/chomp_planning.yaml"/>
         

  4. 이러한 추가로 인해 CHOMP 최적화 어댑터가 추가되고 해당 CHOMP 플래너의 파라미터가 로드됩니다. 자신의 로봇에これを 적용하려면 `panda_moveit_config`을 `<my_robot>_moveit_config`로 바꾸세요.

  5. 로봇의 `<robot_moveit_config>/launch` 폴더에 있는 `move_group.launch` 파일에서 기본 플래너가 `ompl`인지 확인하세요.

  6. 로봇의 `<robot_moveit_config>/config` 폴더에 있는 `chomp_planning.yaml` 파일에 다음 줄을 추가하세요:
         
         trajectory_initialization_method: "fillTrajectory"
         

  7. 런치 파일에 필요한 변경 사항을 모두 마친 후 터미널을 열고 다음을 실행하세요:
         
         roslaunch panda_moveit_config demo.launch pipeline:=chomp
         




これにより RVizが起動し、コンテキストタブのモーションプランニングパネルでOMPLを選択します。CHOMPで行ったのと同じ方法でエンドエフェクターを動かして、希望の開始状態と目標状態を設定します。最後に[Plan]ボタンをクリックしてプランニングを開始します。プランナーはまずOMPLを実行し、その後OMPLの出力に対してCHOMPを実行して、最適化されたパスを生成します。

### STOMP의 후처리기로 CHOMP 실행하기[](<planning_adapters_tutorial.md#running-chomp-as-a-post-processor-for-stomp> "이동하기")

이제 STOMP로 얻은 계획을 최적화하는 후처리 기법으로 CHOMP를 사용하는 방법을 보여줍니다. 이러한 방식의 직관은 다음과 같습니다: STOMP가 CHOMP에 대한 초기 경로를 생성하고, CHOMP는 이 경로를 받아 궤적을 추가로 최적화합니다. 이를 달성하려면 다음 단계를 따르세요:

  1. 로봇의 `<robot_moveit_config>/launch` 폴더에서 `stomp_planning_pipeline.launch` 파일을 엽니다. Panda 로봇의 경우 이 [파일](<https://github.com/moveit/panda_moveit_config/blob/melodic-devel/launch/stomp_planning_pipeline.launch.xml>)입니다. 이 런치 파일을 편집하여 `<arg name="planning_adapters">`가 언급된 줄을 찾아 다음 값으로 변경하세요:
         
         <arg name="planning_adapters" value="default_planning_request_adapters/AddTimeParameterization
                        default_planning_request_adapters/ValidateWorkspaceBounds
                        default_planning_request_adapters/CheckStartStateBounds
                        default_planning_request_adapters/CheckStartStateCollision
                        chomp/OptimizerAdapter" />
         

  2. `planning_adapters`의 값은 언급된 어댑터가 호출되는 순서를 나타냅니다. 여기서 순서가 중요합니다. CHOMP 어댑터 내부에서는 CHOMP 최적화 솔버를 호출하기 전에 STOMP가 호출되므로, CHOMP는 STOMP가 계산한 초기 경로를 시작점으로 사용하여 이를 추가로 최적화합니다.

  3. `<rosparam command="load" file="$(find panda_moveit_config)/config/stomp_planning.yaml"/>`가 언급된 줄을 찾고, 이 줄 다음에 다음을 추가하세요:
         
         <rosparam command="load" file="$(find panda_moveit_config)/config/chomp_planning.yaml"/>
         

  4. 이러한 추가로 인해 CHOMP 최적화 어댑터가 추가되고 해당 CHOMP 플래너의 파라미터가 로드됩니다. 자신의 로봇에これを 적용하려면 `panda_moveit_config`을 `<my_robot>_moveit_config`로 바꾸세요.

  5. 로봇의 `<robot_moveit_config>/launch` 폴더에 있는 `move_group.launch` 파일에서 기본 플래너가 `stomp`인지 확인하세요.

  6. 로봇의 `<robot_moveit_config>/config` 폴더에 있는 `chomp_planning.yaml` 파일에 다음 줄을 추가하세요:
         
         trajectory_initialization_method: "fillTrajectory"
         

  7. 런치 파일에 필요한 변경 사항을 모두 마친 후 터미널을 열고 다음을 실행하세요:
         
         roslaunch panda_moveit_config demo.launch
         




これにより RVizが起動し、コンテキストタブのモーションプランニングパネルでSTOMPを選択します。エンドエフェクターを動かして、希望の開始状態と目標状態を設定します。最後に[Plan]ボタンをクリックしてプランニングを開始します。プランナーはまずSTOMPを実行し、その後STOMPの出力に対してCHOMPを実行して、最適化されたパスを生成します。

### OMPL을 STOMP의 전처리기로 실행하기[](<planning_adapters_tutorial.md#running-ompl-as-a-pre-processor-for-stomp> "이동하기")

참고: STOMP 스무딩 어댑터는 현재 개발 중입니다.

여기서는 다른 계획 알고리즘으로 얻은 계획을 매끄럽게 하는 후처리 기법으로 STOMP를 사용하는 방법을 보여줍니다. 이러한 방식의 직관은 다음과 같습니다: 일부 랜덤화된 계획 알고리즘이 STOMP에 대한 초기 경로를 생성하고, STOMP는 이 경로를 받아 경로를 추가로 매끄럽게 합니다. 이를 달성하려면 다음 단계를 따르세요:

  1. 로봇의 `<robot_moveit_config>/launch` 폴더에서 `ompl_planning_pipeline.launch` 파일을 엽니다. Panda 로봇의 경우 이 [파일](<https://github.com/moveit/panda_moveit_config/blob/melodic-devel/launch/ompl_planning_pipeline.launch.xml>)입니다. 이 런치 파일을 편집하여 `<arg name="planning_adapters">`가 언급된 줄을 찾아 다음 값으로 변경하세요:
         
         <arg name="planning_adapters" value="default_planning_request_adapters/AddTimeParameterization
                        default_planning_request_adapters/ValidateWorkspaceBounds
                        default_planning_request_adapters/CheckStartStateBounds
                        default_planning_request_adapters/CheckStartStateCollision
                        stomp_moveit/StompSmoothingAdapter" />
         

  2. `planning_adapters`의 값은 언급된 어댑터가 호출되는 순서를 나타냅니다. 여기서 순서가 중요합니다. STOMP 어댑터 내부에서는 STOMP 스무딩 솔버를 호출하기 전에 OMPL이 호출되므로, STOMP는 OMPL이 계산한 초기 경로를 시작점으로 사용하여 이를 추가로 매끄럽게 합니다.

  3. `<rosparam command="load" file="$(find panda_moveit_config)/config/ompl_planning.yaml"/>`가 언급된 줄을 찾고, 이 줄 다음에 다음을 추가하세요:
         
         <rosparam command="load" file="$(find panda_moveit_config)/config/stomp_planning.yaml"/>
         

  4. 이러한 추가로 인해 STOMP 스무딩 어댑터가 추가되고 해당 STOMP 플래너의 파라미터가 로드됩니다. 자신의 로봇에これを 적용하려면 `panda_moveit_config`을 `<my_robot>_moveit_config`로 바꾸세요.

  5. 로봇의 `<robot_moveit_config>/launch` 폴더에 있는 `move_group.launch` 파일에서 기본 플래너가 `ompl`인지 확인하세요.

  6. 로봇의 `<robot_moveit_config>/config` 폴더에 있는 `stomp_planning.yaml` 파일에서 다음 줄을 찾아 바꾸세요:
         
         initialization_method: 1 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST]
         

> 다음 줄로 바꾸세요:
>     
>     
>     initialization_method: 4 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST, 4 : FILL_TRACJECTORY]
>     

  7. 런치 파일에 필요한 변경 사항을 모두 마친 후 터미널을 열고 다음을 실행하세요:
         
         roslaunch panda_moveit_config demo.launch
         




これにより RVizが起動し、コンテキストタブのモーションプランニングパネルでOMPLを選択します。エンドエフェクターを動かして、希望の開始状態と目標状態を設定します。最後に[Plan]ボタンをクリックしてプランニングを開始します。プランナーはまずOMPLを実行し、その後OMPLの出力に対してSTOMPを実行して、なめらかなパスを生成します。

### CHOMP의 후처리기로 STOMP 실행하기[](<planning_adapters_tutorial.md#running-stomp-as-a-post-processor-for-chomp> "이동하기")

참고: STOMP 스무딩 어댑터는 현재 개발 중입니다.

여기서는 CHOMP로 얻은 계획을 매끄럽게 하는 후처리 기법으로 STOMP를 사용하는 방법을 보여줍니다. 이를 달성하려면 다음 단계를 따르세요:

  1. 로봇의 `<robot_moveit_config>/launch` 폴더에서 `chomp_planning_pipeline.launch` 파일을 엽니다. Panda 로봇의 경우 이 [파일](<https://github.com/moveit/panda_moveit_config/blob/melodic-devel/launch/chomp_planning_pipeline.launch.xml>)입니다. 이 런치 파일을 편집하여 `<arg name="planning_plugins">`가 언급된 줄을 찾고, 그 아래에 다음 줄을 추가하세요:
         
         <arg name="planning_adapters" value="stomp_moveit/StompSmoothingAdapter" />
         <param name="request_adapters" value="$(arg planning_adapters)" />
         

  2. `planning_adapters`의 값은 언급된 어댑터가 호출되는 순서를 나타냅니다. 여기서 순서가 중요합니다. STOMP 어댑터 내부에서는 STOMP 스무딩 솔버를 호출하기 전에 CHOMP가 호출되므로, STOMP는 CHOMP가 계산한 초기 경로를 시작점으로 사용하여 이를 추가로 매끄럽게 합니다.

  3. `<rosparam command="load" file="$(find panda_moveit_config)/config/chomp_planning.yaml"/>`가 언급된 줄을 찾고, 이 줄 다음에 다음을 추가하세요:
         
         <rosparam command="load" file="$(find panda_moveit_config)/config/stomp_planning.yaml"/>
         

  4. 이러한 추가로 인해 STOMP 스무딩 어댑터가 추가되고 해당 STOMP 플래너의 파라미터가 로드됩니다. 자신의 로봇에これを 적용하려면 `panda_moveit_config`을 `<my_robot>_moveit_config`로 바꾸세요.

  5. 로봇의 `<robot_moveit_config>/launch` 폴더에 있는 `move_group.launch` 파일에서 기본 플래너가 `ompl`인지 확인하세요.

  6. 로봇의 `<robot_moveit_config>/config` 폴더에 있는 `stomp_planning.yaml` 파일에서 다음 줄을 찾아 바꾸세요:
         
         initialization_method: 1 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST]
         

> 다음 줄로 바꾸세요:
>     
>     
>     initialization_method: 4 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST, 4 : FILL_TRACJECTORY]
>     

  7. 런치 파일에 필요한 변경 사항을 모두 마친 후 터미널을 열고 다음을 실행하세요:
         
         roslaunch panda_moveit_config demo.launch
         




これにより RVizが起動し、コンテキストタブのモーションプランニングパネルでCHOMPを選択します。エンドエフェクターを動かして、希望の開始状態と目標状態を設定します。最後に[Plan]ボタンをクリックしてプランニングを開始します。プランナーはまずCHOMPを実行し、その後CHOMPの出力に対してSTOMPを実行して、なめらかなパスを生成します.

## 다양한 모션 플래너 및 Planning Adapter가 있는 플래너에 대한 계획 통찰력[](<planning_adapters_tutorial.md#planning-insights-for-different-motion-planners-and-planners-with-planning-adapters> "이동하기")

이 섹션에서는 어떤 플래너를 언제 사용해야 하는지와 특정 파이프라인에서 특정 Planning Request Adapter를 사용하면 전체적으로 보다 견고한 경로를 생성할 수 있는지에 대한 통찰력을 제공합니다. 여기서는 OMPL, STOMP, CHOMP를 각각 따로 사용하거나 결합하여 견고하고 매끄럽고 최적화된 경로를 생성하는 방법을 고려합니다. 각 플래너에 대해 사용자가 특정 상황에서 특정 플래너를 사용할 수 있도록 직관적으로 이해할 수 있는 기본적인 통찰력을 제공합니다.

  * **CHOMP** : CHOMP는 주어진 초기 궤적을 최적화하는 최적화 알고리즘입니다. 환경에 따라 CHOMP는 초기 궤적을 충돌로부터 빠르게 빼내려고 시도합니다. 그러나 여기서 중요한 점은 장애물을 피하기 위해 `ridge_factor` 매개변수가 0.001 이상이어야 한다는 것입니다.これを行うことで、CHOMPは障害物を避けながら経路を見つけることができます。ただし、CHOMPは障害物を避けることができるにもかかわらず、しばしばジャークのある経路を生成し、滑らかな経路を提供できないことに注意してください。CHOMPにおける衝突回避は、軌道の速度の滑らかさの犠牲になることがあります。

  * **STOMP** : STOMP는 합리적인 시간 내에 매끄럽고 잘 동작하며 충돌 없는 경로를 생성합니다. 이 접근법은 초기(실행 불가능할 수도 있는) 경로 주변의 공간을 탐색하기 위해 노이즈가 있는 경로를 생성하고, 이를 결합하여 비용이 낮은 업데이트된 경로를 생성하는 데 의존합니다.

  * **OMPL**은 ompl 인터페이스 튜토리얼에서 논의한 바와 같이 샘플링 기반 / 랜덤 모션 계획 알고리즘을 위한 오픈 소스 라이브러리입니다. 샘플링 기반 알고리즘은 확률적으로 완전합니다: 해가 존재하면 결국 찾을 수 있지만, 해가 존재하지 않는다는 것을 보고할 수는 없습니다.これらのアルゴリズムは効率的であり、通常はすぐに解を見つけることができます。



これらのモーションプランナーについての詳細は、それぞれのチュートリアルページを参照してください [OMPL](<../ompl_interface/ompl_interface_tutorial.md>)、[CHOMP](<../../how_to_guides/chomp_planner/chomp_planner_tutorial.md>)、および [STOMP](<../../how_to_guides/stomp_planner/stomp_planner.md>)。

  * **OMPL을 CHOMP의 전처리기로 사용** : OMPL은 초기 움직임 계획을 생성하는 기본 플래너로 사용될 수 있으며, 이 계획은 CHOMP의 초기 추정치로 작용할 수 있습니다. CHOMP는 그런 다음 최적화된 경로를 생성할 수 있습니다. 대부분의 경우, OMPL 단독 또는 CHOMP 단독으로 생성된 경로보다 이와 같이 생성된 경로의 품질이 더 나아집니다.

  * **OMPL을 STOMP의 전처리기로 사용** : STOMP는 매끄러움 알고리즘으로 사용될 수 있으므로, 다른 모션 플래너가 생성한 계획을 매끄럽게 하는 데 사용될 수 있습니다. OMPL은 먼저 경로를 생성하고, STOMP는 그 경로를 매끄러운 버전으로 생성할 수 있습니다. 대부분의 경우, OMPL 단독 또는 STOMP 단독으로 생성된 경보다 이와 같이 생성된 경로가 더 나아집니다.

  * **STOMP를 CHOMP의 전처리기로 사용** : 이 경우, 경로는 zunächst STOMPによって生成され、その後CHOMPがこの経路を初期推定値として取り、STOMPによって滑らかにされた経路の最適化バージョンを生成することができます。

  * **CHOMP를 STOMP의 전처리기로 사용** : CHOMP는 먼저 경로를 생성하고,その後STOMPがその経路を滑らかにするために使用できます。これにより、障害物の存在下でのCHOMP単体によるジャークのある軌道を解消するのに役立ちます。



STOMP 스무딩 어댑터 작업이 완료되면 다양한 상황에서 다른 플래너가 작동하는 모습을 보여주는 동영상이 곧 여기에 게시될 예정입니다.
