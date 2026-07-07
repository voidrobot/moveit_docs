---
source: https://moveit.picknik.ai/main/doc/tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.html
---

# MoveIt Task Constructor를 이용한 Pick and Place[](<pick_and_place_with_moveit_task_constructor.md#pick-and-place-with-moveit-task-constructor> "링크")

MoveIt Task Constructor Pick and Place 예제 

이 튜토리얼에서는 [MoveIt Task Constructor](<https://github.com/moveit/moveit_task_constructor/tree/ros2/>)를 사용하여 픽 앤드 플레이스 작업을 계획하는 패키지를 만드는 과정을 안내합니다. MoveIt Task Constructor는 여러 개의 다양한 서브태스크(단계로 알려짐)로 구성된 작업을 계획할 수 있는 방법을 제공합니다. 튜토리얼만 실행하려는 경우, [Docker 가이드](<../../how_to_guides/how_to_setup_docker_containers_in_ubuntu.md>)를 따라 완성된 튜토리얼이 포함된 컨테이너를 시작할 수 있습니다.

## 1 기본 개념[](<pick_and_place_with_moveit_task_constructor.md#basic-concepts> "링크")

MTC의 근본적인 아이디어는 복잡한 움직임 계획 문제를 더 단순한 서브문제들의 집합으로 구성할 수 있다는 것입니다. 최상위 계획 문제는 **Task**로 지정되며, 모든 서브문제는 **Stages**로 지정됩니다. 단계는 개별 단계 유형에만 제한된 임의의 순서와 계층 구조로 배치될 수 있습니다. 단계가 배치될 수 있는 순서는 결과를 전달하는 방향에 의해 제한됩니다. 결과 흐름과 관련된 세 가지 유형의 단계는 생성기, 전파기, 연결기 단계입니다:

**생성기**는 이웃 단계와 독립적으로 결과를 계산하고, 양방향(뒤로 및 앞으로)으로 전달합니다. 기하학적 포즈용 IK 샘플러와 같이 접근 및 이동 동작(이웃 단계)이 해결책에 의존하는 예가 있습니다.

**전파기**는 한 이웃 단계의 결과를 받아 서브문제를 풀고, 반대쪽 이웃 단계로 결과를 전달합니다. 구현에 따라 전파 단계는 솔루션을 앞으로, 뒤로 또는 별도로 양방향으로 전달할 수 있습니다. 시작 또는 목표 상태를 기반으로 카테시안 경로를 계산하는 단계와 같은 예가 있습니다.

**연결기**는 결과를 전파하지 않고, 대신 이웃 단계들의 결과 상태 사이의 간격을 메우려고 시도합니다. 예를 들어, 한 상태에서 다른 상태로 자유 움직임 계획을 계산하는 단계가 있습니다.

순서 유형 외에도, 계층 유형이 있어 하위 단계들을 캡슐화할 수 있습니다. 하위 단계가 없는 단계는 **원시 단계**라고 하며, 상위 단계는 **컨테이너 단계**라고 합니다. 컨테이너 유형은 세 가지가 있습니다:

**래퍼**는 단일 하위 단계를 캡슐화하고 결과를 수정하거나 필터링합니다. 예를 들어, 자녀 단계의 솔루션 중에서 특정 제약을 충족하는 것만 허용하는 필터 단계는 래퍼로 구현할 수 있습니다. 또 다른 표준 사용 사례는 계획 장면에서 포즈 목표 속성으로 주석이 달린 것을 기반으로 역운동학 솔루션을 생성하는 IK 래퍼 단계입니다.

**시리얼 컨테이너**는 하위 단계들의 시퀀스를 보유하고 엔드투엔드 솔루션만 결과를로 간주합니다. 예를 들어, 일관된 단계들의 시퀀스로 구성되는 집기 동작이 있습니다.

**병렬 컨테이너**는 하위 단계들의 집합을 결합하고 대체 결과 중 최선을 전달하거나, 폴백 솔버를 실행하거나, 여러 독립적인 솔루션을 병합하는 데 사용할 수 있습니다. 예를 들어, 자유 움직임 계획에 대한 대체 플래너 실행, 오른손 또는 왼손으로 물체를 집는 폴백, 또는 팔을 움직이고 그리퍼를 동시에 열기가 있습니다.

[![../../../_images/mtc_stage_types.png](../../../_images/mtc_stage_types.png) ](<../../../_images/mtc_stage_types.png>)

단계는 단순히 움직임 계획 문제를 푸는 데만 사용되는 것이 아닙니다. 계획 장면을 수정하는 등 모든 종류의 상태 전환에도 사용될 수 있습니다. 클래스 상속을 사용하는 가능성과 결합하면, 잘 구조화된 원시 단계 세트에만 의존하여 매우 복잡한 동작을 구성할 수 있습니다.

MTC에 대한 보다 상세한 정보는 [MoveIt Task Constructor 개념 페이지](<../../concepts/moveit_task_constructor/moveit_task_constructor.md>)에서 찾을 수 있습니다.

## 2 시작하기[](<pick_and_place_with_moveit_task_constructor.md#getting-started> "링크")

아직 수행하지 않았다면, [시작하기](<../getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

콜콘 워크스페이스로 이동하여 MoveIt Task Constructor 소스를 가져오세요. 여기서 `<branch>`는 ROS 허밍을 위한 `humble`이거나, MoveIt 2 `main`과 호환되는 최신 버전을 위한 `ros2`가 될 수 있습니다.
    
    
    cd ~/ws_moveit/src
    git clone -b <branch> https://github.com/moveit/moveit_task_constructor.git
    

rosdep를 사용하여 누락된 패키지를 설치하세요:
    
    
    rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO
    

워크스페이스를 빌드하세요:
    
    
    cd ~/ws_moveit
    colcon build --mixin release
    

## 3 사용해 보기[](<pick_and_place_with_moveit_task_constructor.md#trying-it-out> "링크")

MoveIt Task Constructor 패키지에는 여러 기본 예제와 픽-플레이스 데모가 있습니다. 모든 데모에 대해 기본 환경을 실행해야 합니다:
    
    
    ros2 launch moveit_task_constructor_demo demo.launch.py
    

그 후, 개별 데모를 실행할 수 있습니다:
    
    
    ros2 launch moveit_task_constructor_demo run.launch.py exe:=cartesian
    ros2 launch moveit_task_constructor_demo run.launch.py exe:=modular
    ros2 launch moveit_task_constructor_demo run.launch.py exe:=pick_place_demo
    

우측에 **Motion Planning Tasks** 패널이 보여야 하며, 이 패널은 작업의 계층적 단계 구조를 요약합니다. 특정 단계를 선택하면 가장 오른쪽 창에 성공 및 실패한 솔루션 목록이 표시됩니다. 그 중 하나의 솔루션을 선택하면 해당 솔루션의 시각화가 시작됩니다.

[![../../../_images/mtc_show_stages1.gif](../../../_images/mtc_show_stages1.gif) ](<../../../_images/mtc_show_stages1.gif>)

## 4 MoveIt Task Constructor로 프로젝트 설정하기[](<pick_and_place_with_moveit_task_constructor.md#setting-up-a-project-with-moveit-task-constructor> "링크")

이 섹션에서는 MoveIt Task Constructor를 사용하여 간단한 작업을 구축하는 데 필요한 단계를 안내합니다.

### 4.1 새 패키지 생성[](<pick_and_place_with_moveit_task_constructor.md#create-a-new-package> "링크")

다음 명령으로 새 패키지를 생성하세요:
    
    
    ros2 pkg create \
    --build-type ament_cmake \
    --dependencies moveit_task_constructor_core rclcpp \
    --node-name mtc_node mtc_tutorial
    

이 명령은 `moveit_task_constructor_core` 및 리소스에 대한 의존성과 함께 `src/mtc_node`에 헬로 월드 예제가 있는 새 패키지와 폴더 `mtc_tutorial`을 생성합니다.

### 4.2 코드[](<pick_and_place_with_moveit_task_constructor.md#the-code> "링크")

편집기를 열고 `mtc_node.cpp`를 연 다음, 다음 코드를 붙여넣으세요.
    
    
    #include <rclcpp/rclcpp.hpp>
    #include <moveit/planning_scene/planning_scene.hpp>
    #include <moveit/planning_scene_interface/planning_scene_interface.hpp>
    #include <moveit/task_constructor/task.h>
    #include <moveit/task_constructor/solvers.h>
    #include <moveit/task_constructor/stages.h>
    #if __has_include(<tf2_geometry_msgs/tf2_geometry_msgs.hpp>)
    #include <tf2_geometry_msgs/tf2_geometry_msgs.hpp>
    #else
    #include <tf2_geometry_msgs/tf2_geometry_msgs.h>
    #endif
    #if __has_include(<tf2_eigen/tf2_eigen.hpp>)
    #include <tf2_eigen/tf2_eigen.hpp>
    #else
    #include <tf2_eigen/tf2_eigen.h>
    #endif
    
    static const rclcpp::Logger LOGGER = rclcpp::get_logger("mtc_tutorial");
    namespace mtc = moveit::task_constructor;
    
    class MTCTaskNode
    {
    public:
      MTCTaskNode(const rclcpp::NodeOptions& options);
    
      rclcpp::node_interfaces::NodeBaseInterface::SharedPtr getNodeBaseInterface();
    
      void doTask();
    
      void setupPlanningScene();
    
    private:
      // MTC 작업을 단계 시리즈로 구성합니다.
      mtc::Task createTask();
      mtc::Task task_;
      rclcpp::Node::SharedPtr node_;
    };
    
    MTCTaskNode::MTCTaskNode(const rclcpp::NodeOptions& options)
      : node_{ std::make_shared<rclcpp::Node>("mtc_node", options) }
    {
    }
    
    rclcpp::node_interfaces::NodeBaseInterface::SharedPtr MTCTaskNode::getNodeBaseInterface()
    {
      return node_->get_node_base_interface();
    }
    
    void MTCTaskNode::setupPlanningScene()
    {
      moveit_msgs::msg::CollisionObject object;
      object.id = "object";
      object.header.frame_id = "world";
      object.primitives.resize(1);
      object.primitives[0].type = shape_msgs::msg::SolidPrimitive::CYLINDER;
      object.primitives[0].dimensions = { 0.1, 0.02 };
    
      geometry_msgs::msg::Pose pose;
      pose.position.x = 0.5;
      pose.position.y = -0.25;
      pose.orientation.w = 1.0;
      object.pose = pose;
    
      moveit::planning_interface::PlanningSceneInterface psi;
      psi.applyCollisionObject(object);
    }
    
    void MTCTaskNode::doTask()
    {
      task_ = createTask();
    
      try
      {
        task_.init();
      }
      catch (mtc::InitStageException& e)
      {
        RCLCPP_ERROR_STREAM(LOGGER, e);
        return;
      }
    
      if (!task_.plan(5))
      {
        RCLCPP_ERROR_STREAM(LOGGER, "Task planning failed");
        return;
      }
      task_.introspection().publishSolution(*task_.solutions().front());
    
      auto result = task_.execute(*task_.solutions().front());
      if (result.val != moveit_msgs::msg::MoveItErrorCodes::SUCCESS)
      {
        RCLCPP_ERROR_STREAM(LOGGER, "Task execution failed");
        return;
      }
    
      return;
    }
    
    mtc::Task MTCTaskNode::createTask()
    {
      mtc::Task task;
      task.stages()->setName("demo task");
      task.loadRobotModel(node_);
    
      const auto& arm_group_name = "panda_arm";
      const auto& hand_group_name = "hand";
      const auto& hand_frame = "panda_hand";
    
      // 작업 속성 설정
      task.setProperty("group", arm_group_name);
      task.setProperty("eef", hand_group_name);
      task.setProperty("ik_frame", hand_frame);
    
    // 이 줄에 대한 경고를 비활성화합니다. 이 줄은 사용되지 않는 변수가 설정된 경우이기 때문입니다
    #pragma GCC diagnostic push
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
      mtc::Stage* current_state_ptr = nullptr;  // 현재 상태를 grasp 포즈 생성기로 전달
    #pragma GCC diagnostic pop
    
      auto stage_state_current = std::make_unique<mtc::stages::CurrentState>("current");
      current_state_ptr = stage_state_current.get();
      task.add(std::move(stage_state_current));
    
      auto sampling_planner = std::make_shared<mtc::solvers::PipelinePlanner>(node_);
      auto interpolation_planner = std::make_shared<mtc::solvers::JointInterpolationPlanner>();
    
      auto cartesian_planner = std::make_shared<mtc::solvers::CartesianPath>();
      cartesian_planner->setMaxVelocityScalingFactor(1.0);
      cartesian_planner->setMaxAccelerationScalingFactor(1.0);
      cartesian_planner->setStepSize(.01);
    
      auto stage_open_hand =
          std::make_unique<mtc::stages::MoveTo>("open hand", interpolation_planner);
      stage_open_hand->setGroup(hand_group_name);
      stage_open_hand->setGoal("open");
      task.add(std::move(stage_open_hand));
    
      return task;
    }
    
    int main(int argc, char** argv)
    {
      rclcpp::init(argc, argv);
    
      rclcpp::NodeOptions options;
      options.automatically_declare_parameters_from_overrides(true);
    
      auto mtc_task_node = std::make_shared<MTCTaskNode>(options);
      rclcpp::executors::MultiThreadedExecutor executor;
    
      auto spin_thread = std::make_unique<std::thread>([&executor, &mtc_task_node]() {
        executor.add_node(mtc_task_node->getNodeBaseInterface());
        executor.spin();
        executor.remove_node(mtc_task_node->getNodeBaseInterface());
      });
    
      mtc_task_node->setupPlanningScene();
      mtc_task_node->doTask();
    
      spin_thread->join();
      rclcpp::shutdown();
      return 0;
    }
    

### 4.3 코드 분석[](<pick_and_place_with_moveit_task_constructor.md#code-breakdown> "링크")

코드 상단에는 이 패키지가 사용하는 ROS 및 MoveIt 라이브러리가 포함됩니다.

>   * `rclcpp/rclcpp.hpp`는 핵심 ROS2 기능을 포함합니다
> 
>   * `moveit/planning_scene/planning_scene.hpp` 및 `moveit/planning_scene_interface/planning_scene_interface.hpp`는 로봇 모델 및 충돌 객체와의 인터페이스를 위한 기능을 포함합니다
> 
>   * `moveit/task_constructor/task.h`, `moveit/task_constructor/solvers.h`, 및 `moveit/task_constructor/stages.h`는 예제에서 사용되는 MoveIt Task Constructor의 다양한 구성 요소를 포함합니다
> 
>   * `tf2_geometry_msgs/tf2_geometry_msgs.hpp` 및 `tf2_eigen/tf2_eigen.hpp`는 이 초기 예제에서는 사용되지 않지만, MoveIt Task Constructor 작업에 더 많은 단계를 추가할 때 포즈 생성을 위해 사용됩니다.
> 
> 

    
    
    #include <rclcpp/rclpp.hpp>
    #include <moveit/planning_scene/planning_scene.hpp>
    #include <moveit/planning_scene_interface/planning_scene_interface.hpp>
    #include <moveit/task_constructor/task.h>
    #include <moveit/task_constructor/solvers.h>
    #include <moveit/task_constructor/stages.h>
    #if __has_include(<tf2_geometry_msgs/tf2_geometry_msgs.hpp>)
    #include <tf2_geometry_msgs/tf2_geometry_msgs.hpp>
    #else
    #include <tf2_geometry_msgs/tf2_geometry_msgs.h>
    #endif
    #if __has_include(<tf2_eigen/tf2_eigen.hpp>)
    #include <tf2_eigen/tf2_eigen.hpp>
    #else
    #include <tf2_eigen/tf2_eigen.h>
    #endif
    

다음 줄은 새 노드에 대한 로거를 가져옵니다. 또한 편의를 위해 `moveit::task_constructor`에 대한 네임스페이스 별칭을 생성합니다.
    
    
    static const rclcpp::Logger LOGGER = rclcpp::get_logger("mtc_tutorial");
    namespace mtc = moveit::task_constructor;
    

주요 MoveIt Task Constructor 기능을 포함하는 클래스를 정의하기 시작합니다. 또한 클래스 멤버 변수로 MoveIt Task Constructor 작업 객체를 선언합니다. 이는 특정 애플리케이션에 엄격히 필요한 것은 아니지만, 나중에 시각화 목적으로 작업을 저장하는 데 도움이 됩니다. 아래에서 각 함수를 개별적으로 살펴볼 것입니다.
    
    
    class MTCTaskNode
    {
    public:
      MTCTaskNode(const rclcpp::NodeOptions& options);
    
      rclcpp::node_interfaces::NodeBaseInterface::SharedPtr getNodeBaseInterface();
    
      void doTask();
    
      void setupPlanningScene();
    
    private:
      // MTC 작업을 단계 시리즈로 구성합니다.
      mtc::Task createTask();
      mtc::Task task_;
      rclcpp::Node::SharedPtr node_;
    };
    

이 줄들은 지정된 옵션으로 노드를 초기화합니다(이는 `MTCTaskNode` 클래스의 생성자입니다).
    
    
    MTCTaskNode::MTCTaskNode(const rclcpp::NodeOptions& options)
      : node_{ std::make_shared<rclcpp::Node>("mtc_node", options) }
    {
    }
    

다음 줄들은 노드 기본 인터페이스를 가져오는 getter 함수를 정의하며, 이는 이후 실행기에서 사용됩니다.
    
    
    rclcpp::node_interfaces::NodeBaseInterface::SharedPtr MTCTaskNode::getNodeBaseInterface()
    {
      return node_->get_node_base_interface();
    }
    

이 클래스 메서드는 예제에서 사용되는 계획 장면을 설정하는 데 사용됩니다. 이 메서드는 `object.primitives[0].dimensions`로 지정된 치수와 `pose.position.x` 및 `pose.position.y`로 지정된 위치의 실린더를 생성합니다. 이 숫자들을 변경하여 실린더의 크기를 조정하고 위치를 이동해 볼 수 있습니다. 실린더를 로봇의 reach 범위 밖으로 이동하면 계획이 실패합니다.
    
    
    void MTCTaskNode::setupPlanningScene()
    {
      moveit_msgs::msg::CollisionObject object;
      object.id = "object";
      object.header.frame_id = "world";
      object.primitives.resize(1);
      object.primitives[0].type = shape_msgs::msg::SolidPrimitive::CYLINDER;
      object.primitives[0].dimensions = { 0.1, 0.02 };
    
      geometry_msgs::msg::Pose pose;
      pose.position.x = 0.5;
      pose.position.y = -0.25;
      pose.orientation.w = 1.0;
      object.pose = pose;
    
      moveit::planning_interface::PlanningSceneInterface psi;
      psi.applyCollisionObject(object);
    }
    

이 함수는 MoveIt Task Constructor 작업 객체와 인터페이스합니다. 먼저 일부 속성을 설정하고 단계를 추가하여 작업을 생성합니다. 이는 `createTask` 함수 정의에서 더 자세히 논의될 것입니다. 다음으로, `task.init()`이 작업을 초기화하고 `task.plan(5)`가 5개의 성공적인 계획이 발견된 후 계획을 중단하도록 계획이 생성됩니다. 다음 줄은 RViz에서 시각화하기 위해 솔루션을 게시하며, 시각화가 필요하지 않으면 이 줄을 제거할 수 있습니다. 마지막으로, `task.execute()`가 계획을 실행합니다. 실행은 RViz 플러그인과 함께 동작 서버 인터페이스를 통해 발생합니다.
    
    
    void MTCTaskNode::doTask()
    {
      task_ = createTask();
    
      try
      {
        task_.init();
      }
      catch (mtc::InitStageException& e)
      {
        RCLCPP_ERROR_STREAM(LOGGER, e);
        return;
      }
    
      if (!task_.plan(5))
      {
        RCLCPP_ERROR_STREAM(LOGGER, "Task planning failed");
        return;
      }
      task_.introspection().publishSolution(*task_.solutions().front());
    
      auto result = task_.execute(*task_.solutions().front());
      if (result.val != moveit_msgs::msg::MoveItErrorCodes::SUCCESS)
      {
        RCLCPP_ERROR_STREAM(LOGGER, "Task execution failed");
        return;
      }
    
      return;
    }
    

위에서 언급한 바와 같이, 이 함수는 MoveIt Task Constructor 객체를 생성하고 일부 초기 속성을 설정합니다. 이 경우, 작업 이름을 "demo_task"로 설정하고, 로봇 모델을 로드하며, 유용한 프레임의 이름을 정의하고, `task.setProperty(property_name, value)`를 사용하여 이러한 프레임 이름을 작업의 속성으로 설정합니다. 다음 몇 개의 코드 블록은 이 함수 본문을 채울 것입니다.
    
    
    mtc::Task MTCTaskNode::createTask()
    {
      moveit::task_constructor::Task task;
      task.stages()->setName("demo task");
      task.loadRobotModel(node_);
    
      const auto& arm_group_name = "panda_arm";
      const auto& hand_group_name = "hand";
      const auto& hand_frame = "panda_hand";
    
      // 작업 속성 설정
      task.setProperty("group", arm_group_name);
      task.setProperty("eef", hand_group_name);
      task.setProperty("ik_frame", hand_frame);
    

이제 노드에 예제 단계를 추가합니다. 첫 번째 줄은 `current_state_ptr`를 `nullptr`로 설정하여 단계 정보를 특정 시나리오에서 재사용할 수 있는 단계에 대한 포인터를 생성합니다. 이 줄은 현재 순간에는 사용되지 않지만, 더 많은 단계를 작업에 추가할 때 사용됩니다. 다음으로, `current_state` 단계(생성기 단계)를 만들고 작업에 추가합니다 - 이 단계는 로봇을 현재 상태로 시작합니다. 이제 `CurrentState` 단계를 만들었으므로, 나중에 사용하기 위해 `current_state_ptr`에 대한 포인터를 저장합니다.
    
    
    mtc::Stage* current_state_ptr = nullptr;  // 현재 상태를 grasp 포즈 생성기로 전달
    auto stage_state_current = std::make_unique<mtc::stages::CurrentState>("current");
    current_state_ptr = stage_state_current.get();
    task.add(std::move(stage_state_current));
    

솔버는 로봇 움직임의 유형을 정의하는 데 사용됩니다. MoveIt Task Constructor에는 세 가지 솔버 옵션이 있습니다:

> **PipelinePlanner**는 MoveIt의 계획 파이프라인을 사용하며, 일반적으로 [OMPL](<https://github.com/ompl/ompl>)로 기본 설정됩니다.
>     
>     
>     auto sampling_planner = std::make_shared<mtc::solvers::PipelinePlanner>(node_);
>     
> 
> **JointInterpolation**은 시작 및 목표 관절 상태 사이에서 보간하는 간단한 플래너입니다. 빠르게 계산되지만 복잡한 움직임을 지원하지 않기 때문에 일반적으로 간단한 움직임에 사용됩니다.
>     
>     
>     auto interpolation_planner = std::make_shared<mtc::solvers::JointInterpolationPlanner>();
>     
> 
> **CartesianPath**는 카테시안 공간에서 직선으로 엔드 이펙터를 움직이는 데 사용됩니다.
>     
>     
>     auto cartesian_planner = std::make_shared<mtc::solvers::CartesianPath>();
>     

다른 솔버를 시도해 보고 로봇 움직임이 어떻게 변하는지 확인해 보세요. 첫 번째 단계에서는 카테시안 플래너를 사용할 것이며, 이 플래너는 다음과 같은 속성을 설정해야 합니다:
    
    
    auto cartesian_planner = std::make_shared<mtc::solvers::CartesianPath>();
    cartesian_planner->setMaxVelocityScalingFactor(1.0);
    cartesian_planner->setMaxAccelerationScalingFactor(1.0);
    cartesian_planner->setStepSize(.01);
    

이제 계획자를 추가했으므로, 로봇을 이동시키는 단계를 추가할 수 있습니다. 다음 줄들은 `MoveTo` 단계(전파기 단계)를 사용합니다. 손을 여는 동작은 비교적 간단한 움직임이기 때문에, 관절 보간 플래너를 사용할 수 있습니다. 이 단계는 [SRDF](<https://github.com/moveit/moveit_resources/tree/ros2/panda_moveit_config/config/panda.srdf>)에서 정의된 이름 있는 포즈인 "open hand" 포즈로 이동을 계획합니다. 작업을 반환하고 `createTask()` 함수로 마무리합니다.
    
    
      auto stage_open_hand =
          std::make_unique<mtc::stages::MoveTo>("open hand", interpolation_planner);
      stage_open_hand->setGroup(hand_group_name);
      stage_open_hand->setGoal("open");
      task.add(std::move(stage_open_hand));
    
      return task;
    }
    

마지막으로, 위의 클래스를 사용하여 노드를 만들고, 해당 클래스의 메서드를 호출하여 기본 MTC 작업을 설정하고 실행하는 `main` 함수가 있습니다. 이 예제에서는 작업이 완료된 후 실행기를 취소하지 않아 노드를 유지하고 RViz에서 솔루션을 검사할 수 있도록 합니다.
    
    
    int main(int argc, char** argv)
    {
      rclcpp::init(argc, argv);
    
      rclcpp::NodeOptions options;
      options.automatically_declare_parameters_from_overrides(true);
    
      auto mtc_task_node = std::make_shared<MTCTaskNode>(options);
      rclcpp::executors::MultiThreadedExecutor executor;
    
      auto spin_thread = std::make_unique<std::thread>([&executor, &mtc_task_node]() {
        executor.add_node(mtc_task_node->getNodeBaseInterface());
        executor.spin();
        executor.remove_node(mtc_task_node->getNodeBaseInterface());
      });
    
      mtc_task_node->setupPlanningScene();
      mtc_task_node->doTask();
    
      spin_thread->join();
      rclcpp::shutdown();
      return 0;
    }
    

## 5 데모 실행하기[](<pick_and_place_with_moveit_task_constructor.md#running-the-demo> "링크")

### 5.1 런치 파일[](<pick_and_place_with_moveit_task_constructor.md#launch-files> "링크")

`move_group`, `ros2_control`, `static_tf`, `robot_state_publisher`, 및 `rviz` 노드를 실행하여 데모를 실행할 환경을 제공하는 런치 파일이 필요합니다. 이 예제에 사용할 런치 파일은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/pick_and_place_with_moveit_task_constructor/launch/mtc_demo.launch.py>)에서 찾을 수 있습니다.

MoveIt Task Constructor 노드를 실행하기 위해, 적절한 매개변수로 `mtc_tutorial` 실행기를 시작하는 두 번째 런치 파일을 사용할 것입니다. 여기서 URDF, SRDF, 및 OMPL 매개변수를 로드하거나, MoveIt Configs Utils를 사용하여 이를 수행할 수 있습니다. 런치 파일은 이 튜토리얼 패키지에서 찾은 것과 유사해야 합니다 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/pick_and_place_with_moveit_task_constructor/launch/pick_place_demo.launch.py>) (아래의 `package` 및 `executable` 인수에 주의하세요. 이들은 위에서 연결된 런치 파일과 다릅니다):
    
    
    from launch import LaunchDescription
    from launch_ros.actions import Node
    from moveit_configs_utils import MoveItConfigsBuilder
    
    def generate_launch_description():
        moveit_config = MoveItConfigsBuilder("moveit_resources_panda").to_dict()
    
        # MTC Demo 노드
        pick_place_demo = Node(
            package="mtc_tutorial",
            executable="mtc_node",
            output="screen",
            parameters=[
                moveit_config,
            ],
        )
    
        return LaunchDescription([pick_place_demo])
    

`pick_place_demo.launch.py`라는 이름으로 런치 파일을 저장하거나, 패키지의 런치 디렉터리에 다운로드하세요. `CMakeLists.txt`를 편집하여 런치 폴더를 포함하도록 다음 줄을 추가해야 합니다:
    
    
    install(DIRECTORY launch
      DESTINATION share/${PROJECT_NAME}
      )
    

이제 콜콘 워크스페이스를 빌드하고 소스할 수 있습니다.
    
    
    cd ~/ws_moveit
    colcon build --mixin release
    source ~/ws_moveit/install/setup.bash
    

첫 번째 런치 파일을 실행하여 시작하세요. 튜토리얼에서 제공하는 것을 사용하려면:
    
    
    ros2 launch moveit2_tutorials mtc_demo.launch.py
    

RViz가 이제 로드됩니다. 자신의 런치 파일을 사용하고 RViz 구성 [예시](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/pick_and_place_with_moveit_task_constructor/launch/mtc.rviz>)를 포함하지 않았다면, 아무것도 표시되지 않을 때까지 RViz를 구성해야 합니다. 튜토리얼 패키지의 런치 파일을 사용하는 경우, RViz가 이미 구성되어 있으므로 다음 섹션의 끝으로 바로 이동할 수 있습니다.

### 5.2 RViz 구성[](<pick_and_place_with_moveit_task_constructor.md#rviz-configuration> "링크")

제공된 RViz 구성을 사용하지 않는 경우, 로봇과 MoveIt Task Constructor 솔루션을 볼 수 있도록 RViz 구성을 변경해야 합니다. 먼저 RViz를 시작합니다. 다음 단계에서는 MoveIt Task Constructor 솔루션 시각화를 위한 RViz 설정을 다룹니다.

  1. **MotionPlanning** 디스플레이가 활성화되어 있다면, 지금은 숨기기 위해 선택 해제하세요.

  2. **글로벌 옵션**에서 **고정 프레임**을 `map`에서 `panda_link0`로 변경하세요(이미 그렇게 하지 않았다면).

  3. 창 왼쪽 하단의 **추가** 버튼을 클릭하세요.

  4. `moveit_task_constructor_visualization` 아래에서 **Motion Planning Tasks**를 선택하고 확인을 클릭하세요. **Motion Planning Tasks** 디스플레이가 창 왼쪽 하단에 나타납니다.

  5. **디스플레이**에서 **Motion Planning Tasks** 아래에서 **작업 솔루션 토픽**을 `/solution`으로 변경하세요.




주요 보기에서 팬더 팔을 보고, 왼쪽 하단에 Motion Planning Tasks 디스플레이가 열려 있고 아무것도 표시되지 않는 것을 볼 수 있어야 합니다. `mtc_tutorial` 노드를 실행하면 이 패널에 MTC 작업이 표시됩니다. `mtc_demo.launch.py`를 튜토리얼에서 사용하는 경우, 여기서 다시 시작하세요.

### 5.3 데모 실행하기[](<pick_and_place_with_moveit_task_constructor.md#launching-the-demo> "링크")

`mtc_tutorial` 노드를 다음과 같이 실행하세요:
    
    
    ros2 launch mtc_tutorial pick_place_demo.launch.py
    

팔이 단일 단계로 손을 여는 작업을 수행하고, 그 앞에 녹색 실린더가 있는 것을 볼 수 있어야 합니다. 다음과 비슷한 모양이어야 합니다:

[![../../../_images/first_stages.png](../../../_images/first_stages.png) ](<../../../_images/first_stages.png>)

자신의 패키지를 만들지 않았지만 여전히これがどのように見えるかを確認したい場合は、チュートリアルからこのファイルを起動できます:
    
    
    ros2 launch moveit2_tutorials mtc_demo_minimal.launch.py
    

## 6 단계 추가하기[](<pick_and_place_with_moveit_task_constructor.md#adding-stages> "링크")

지금까지 간단한 작업을 생성하고 실행하는 과정을 안내했습니다. 이 작업은 실행되지만 큰 기능을 수행하지는 않습니다. 이제 픽 앤드 플레이스 단계를 작업에 추가하기 시작할 것입니다. 아래 이미지는 작업에 사용할 단계들의 개요를 보여줍니다.

[![../../../_images/stages.png](../../../_images/stages.png) ](<../../../_images/stages.png>)

기존 손 열기 단계 뒤에 단계를 추가하기 시작하겠습니다. `mtc_node.cpp`를 열고 다음 줄을 찾으세요:
    
    
    auto stage_open_hand =
        std::make_unique<mtc::stages::MoveTo>("open hand", interpolation_planner);
    stage_open_hand->setGroup(hand_group_name);
    stage_open_hand->setGoal("open");
    task.add(std::move(stage_open_hand));
    // 다음 줄의 코드를 여기에 추가하여 더 많은 단계를 정의하세요
    

### 6.1 픽 단계[](<pick_and_place_with_moveit_task_constructor.md#pick-stages> "링크")

물을 집을 수 있는 위치로 팔을 이동시켜야 합니다. 이는 `Connect` 단계로 수행되며, 이름에서 알 수 있듯이 이는 연결기 단계입니다. 이 단계는 이전 단계와 이후 단계의 결과 사이의 간격을 메우려고 시도합니다. 이 단계는 이름 `move_to_pick`과 계획 그룹 및 플래너를 지정하는 `GroupPlannerVector`로 초기화됩니다. 그런 다음 단계의 타임아웃을 설정하고, 단계의 속성을 설정한 후 작업을 추가합니다.
    
    
    auto stage_move_to_pick = std::make_unique<mtc::stages::Connect>(
        "move to pick",
        mtc::stages::Connect::GroupPlannerVector{ { arm_group_name, sampling_planner } });
    stage_move_to_pick->setTimeout(5.0);
    stage_move_to_pick->properties().configureInitFrom(mtc::Stage::PARENT);
    task.add(std::move(stage_move_to_pick));
    

다음으로, MoveIt Task Constructor 단계 객체에 대한 포인터를 만들고 지금은 이를 `nullptr`로 설정합니다. 나중에 이 포인터를 사용하여 단계를 저장할 것입니다.
    
    
    mtc::Stage* attach_object_stage =
        nullptr;  // 현재 상태를 place 포즈 생성기로 전달
    

이 다음 코드 블록은 `SerialContainer`를 생성합니다. 이 컨테이너는 작업을 포함할 수 있으며 여러 하위 단계를 포함할 수 있습니다. 여기에서는 픽 행동과 관련된 단계를 포함하는 시리얼 컨테이너를 생성합니다. 작업에 단계를 추가하는 대신, 관련 단계를 시리얼 컨테이너에 추가할 것입니다. `exposeTo()`를 사용하여 부모 작업의 작업 속성을 새로운 시리얼 컨테이너에 선언하고, `configureInitFrom()`를 사용하여 이를 초기화합니다. 이를 통해 포함된 단계가 이러한 속성에 접근할 수 있습니다.
    
    
    {
      auto grasp = std::make_unique<mtc::SerialContainer>("pick object");
      task.properties().exposeTo(grasp->properties(), { "eef", "group", "ik_frame" });
      grasp->properties().configureInitFrom(mtc::Stage::PARENT,
                                            { "eef", "group", "ik_frame" });
    

그 다음, 객체에 접근하는 단계를 생성합니다. 이 단계는 `MoveRelative` 단계로, 현재 위치로부터 상대적인 이동을 지정할 수 있습니다. `MoveRelative`는 전파기 단계로, 이웃 단계로부터 솔루션을 받고 다음 또는 이전 단계로 이를 전달합니다. `cartesian_planner`를 사용하면 엔드 이펙터가 직선으로 이동하는 솔루션을 찾을 수 있습니다. 속성을 설정하고 최소 및 최대 이동 거리를 설정합니다. 이제 손 프레임에서 Z 방향으로 이동 방향을 나타내는 `Vector3Stamped` 메시지를 생성합니다. 마지막으로, 이 단계를 시리얼 컨테이너에 추가합니다.
    
    
    {
      auto stage =
          std::make_unique<mtc::stages::MoveRelative>("approach object", cartesian_planner);
      stage->properties().set("marker_ns", "approach_object");
      stage->properties().set("link", hand_frame);
      stage->properties().configureInitFrom(mtc::Stage::PARENT, { "group" });
      stage->setMinMaxDistance(0.1, 0.15);
    
      // 손 앞쪽 방향 설정
      geometry_msgs::msg::Vector3Stamped vec;
      vec.header.frame_id = hand_frame;
      vec.vector.z = 1.0;
      stage->setDirection(vec);
      grasp->insert(std::move(stage));
    }
    

이제 grasp 포즈를 생성하는 단계를 생성합니다. 이는 생성기 단계이므로, 이전 및 이후 단계와 무관하게 결과를 계산합니다. 첫 번째 단계인 `CurrentState`도 생성기 단계이므로, 첫 번째 단계와 이 단계 사이를 연결하기 위해 앞서 만든 연결 단계를 사용해야 합니다. 이 코드는 단계 속성을 설정하고, grasp 전 포즈, 각도 델타, 그리고 모니터링 단계를 설정합니다. 각도 델타는 `GenerateGraspPose` 단계의 속성으로, 생성되는 포즈의 수를 결정하는 데 사용됩니다. 솔루션을 생성할 때, MoveIt Task Constructor는 물체를 다양한 방향으로 잡아보려고 시도하며, 방향 간의 차이는 각도 델타로 지정됩니다. 델타가 작을수록 grasp 방향이 서로 더 가깝게 됩니다. 현재 단계를 정의할 때, `current_state_ptr`를 설정하여 객체의 포즈와 모양에 대한 정보를 역운동학 솔버로 전달합니다. 이 단계는 이전에처럼 시리얼 컨테이너에 직접 추가되지 않을 것이며, 아직 생성된 포즈에 대한 역운동학을 수행해야 하기 때문입니다.
    
    
    {
      // grasp 포즈 샘플링
      auto stage = std::make_unique<mtc::stages::GenerateGraspPose>("generate grasp pose");
      stage->properties().configureInitFrom(mtc::Stage::PARENT);
      stage->properties().set("marker_ns", "grasp_pose");
      stage->setPreGraspPose("open");
      stage->setObject("object");
      stage->setAngleDelta(M_PI / 12);
      stage->setMonitoredStage(current_state_ptr);  // 현재 상태에 연결
    

위에서 생성된 포즈에 대한 역운동학을 계산하기 전에 먼저 프레임을 정의해야 합니다. 이는 `geometry_msgs`의 `PoseStamped` 메시지를 사용하거나, 여기서처럼 Eigen 변환 행렬과 관련된 링크의 이름을 사용하여 정의할 수 있습니다. 여기서 변환 행렬을 정의합니다.
    
    
    Eigen::Isometry3d grasp_frame_transform;
    Eigen::Quaterniond q = Eigen::AngleAxisd(M_PI / 2, Eigen::Vector3d::UnitX()) *
                          Eigen::AngleAxisd(M_PI / 2, Eigen::Vector3d::UnitY()) *
                          Eigen::AngleAxisd(M_PI / 2, Eigen::Vector3d::UnitZ());
    grasp_frame_transform.linear() = q.matrix();
    grasp_frame_transform.translation().z() = 0.1;
    

이제 `ComputeIK` 단계를 생성하고, 위에서 정의한 `generate grasp pose` 단계와 함께 `grasp pose IK`라는 이름을 부여합니다. 일부 로봇은 주어진 포즈에 대해 여러 개의 역운동학 해를 가질 수 있으므로, 최대 8개의 해를 구하도록 솔루션 수 제한을 설정합니다. 또한 최소 솔루션 거리를 설정하는데, 이는 해들이 얼마나 달라야 하는지를 나타내는 임계값입니다. 솔루션의 관절 위치가 이전 해와 너무 유사하면 해당 해는 무효로 표시됩니다. 몇 가지 추가 속성을 구성하고, `ComputeIK` 단계를 시리얼 컨테이너에 추가합니다.
    
    
      // 역운동학 계산
      auto wrapper =
          std::make_unique<mtc::stages::ComputeIK>("grasp pose IK", std::move(stage));
      wrapper->setMaxIKSolutions(8);
      wrapper->setMinSolutionDistance(1.0);
      wrapper->setIKFrame(grasp_frame_transform, hand_frame);
      wrapper->properties().configureInitFrom(mtc::Stage::PARENT, { "eef", "group" });
      wrapper->properties().configureInitFrom(mtc::Stage::INTERFACE, { "target_pose" });
      grasp->insert(std::move(wrapper));
    }
    

물을 집기 위해 손과 물체 사이의 충돌을 허용해야 합니다. 이는 `ModifyPlanningScene` 단계로 수행할 수 있습니다. `allowCollisions` 함수를 사용하면 어떤 충돌을 비활성화할지 지정할 수 있습니다. `allowCollisions`는 이름의 컨테이너와 함께 사용할 수 있으므로, 손 그룹의 충돌 기하학을 가진 모든 링크의 이름을 얻기 위해 `getLinkModelNamesWithCollisionGeometry`를 사용할 수 있습니다.
    
    
    {
      auto stage =
          std::make_unique<mtc::stages::ModifyPlanningScene>("allow collision (hand,object)");
      stage->allowCollisions("object",
                            task.getRobotModel()
                                ->getJointModelGroup(hand_group_name)
                                ->getLinkModelNamesWithCollisionGeometry(),
                            true);
      grasp->insert(std::move(stage));
    }
    

충돌이 허용되었으므로 이제 손을 닫을 수 있습니다. 이는 위에서 설명한 `open hand` 단계와 유사한 `MoveTo` 단계를 사용하며, SRDF에서 정의된 `close` 위치로 이동합니다.
    
    
    {
      auto stage = std::make_unique<mtc::stages::MoveTo>("close hand", interpolation_planner);
      stage->setGroup(hand_group_name);
      stage->setGoal("close");
      grasp->insert(std::move(stage));
    }
    

이제 `ModifyPlanningScene` 단계를 다시 사용하지만,这次는 `attachObject`를 사용하여 물체를 손에 부착합니다. 앞에서 `current_state_ptr`에 대해 했던 것처럼, 이 단계에 대한 포인터를 얻어 나중에 물체의 place 포즈를 생성할 때 사용할 수 있습니다.
    
    
    {
      auto stage = std::make_unique<mtc::stages::ModifyPlanningScene>("attach object");
      stage->attachObject("object", hand_frame);
      attach_object_stage = stage.get();
      grasp->insert(std::move(stage));
    }
    

이제 `MoveRelative` 단계를 사용하여 물체를 들어올립니다. 이는 위에서 설명한 `approach_object` 단계와 유사합니다.
    
    
    {
      auto stage =
          std::make_unique<mtc::stages::MoveRelative>("lift object", cartesian_planner);
      stage->properties().configureInitFrom(mtc::Stage::PARENT, { "group" });
      stage->setMinMaxDistance(0.1, 0.3);
      stage->setIKFrame(hand_frame);
      stage->properties().set("marker_ns", "lift_object");
    
      // 위쪽 방향 설정
      geometry_msgs::msg::Vector3Stamped vec;
      vec.header.frame_id = "world";
      vec.vector.z = 1.0;
      stage->setDirection(vec);
      grasp->insert(std::move(stage));
    }
    

이제 물체를 집기 위해 필요한 모든 단계를 갖게 되었습니다. 이제 시리얼 컨테이너(모든 하위 단계 포함)를 작업에 추가합니다. 현재 상태대로 패키지를 빌드하면 물체를 집기 위해 로봇이 계획을 세우는 것을 볼 수 있습니다.
    
    
      task.add(std::move(grasp));
    }
    

새로 생성된 단계를 테스트하려면 코드를 빌드하고 실행하세요:
    
    
    ros2 launch mtc_tutorial pick_place_demo.launch.py
    

### 6.2 place 단계[](<pick_and_place_with_moveit_task_constructor.md#place-stages> "링크")

픽을 정의하는 단계를 완료했으니, 이제 물체를 놓기 위한 단계를 정의할 차례입니다. 앞에서 마지막으로 작업한 위치에서 시작하여, 앞으로 생성기 단계를 사용하여 물체의 놓기 포즈를 생성할 것이므로, 두 단계를 연결하기 위해 `Connect` 단계를 추가합니다.
    
    
    {
      auto stage_move_to_place = std::make_unique<mtc::stages::Connect>(
          "move to place",
          mtc::stages::Connect::GroupPlannerVector{ { arm_group_name, sampling_planner },
                                                    { hand_group_name, interpolation_planner } });
      stage_move_to_place->setTimeout(5.0);
      stage_move_to_place->properties().configureInitFrom(mtc::Stage::PARENT);
      task.add(std::move(stage_move_to_place));
    }
    

또한 place 단계를 위한 시리얼 컨테이너를 생성합니다. 이는 픽 시리얼 컨테이너와 유사하게 수행됩니다. 다음 단계를 시리얼 컨테이너에 추가할 것이며, 작업 자체에는 추가하지 않습니다.
    
    
    {
      auto place = std::make_unique<mtc::SerialContainer>("place object");
      task.properties().exposeTo(place->properties(), { "eef", "group", "ik_frame" });
      place->properties().configureInitFrom(mtc::Stage::PARENT,
                                            { "eef", "group", "ik_frame" );
    

이 다음 단계는 물체를 놓기 위한 포즈를 생성하고 그 포즈에 대한 역운동학을 계산합니다. 이는 픽 시리얼 컨테이너의 `generate grasp pose` 단계와 somewhat 유사합니다. 먼저 포즈를 생성하는 단계를 만들고 작업 속성을 상속받습니다. `geometry_msgs`의 `PoseStamped` 메시지를 사용하여 물체를 놓기를 원하는 포즈를 지정합니다 - 여기서는 `"object"` 프레임에서 `y = 0.5`를 선택합니다. 다음으로, `setPose`를 사용하여 대상 포즈를 단계에 전달합니다. 그런 다음, `setMonitoredStage`를 사용하고 이전에 저장한 `attach_object` 단계의 포인터를 전달합니다. 이를 통해 단계가 물체가 어떻게 부착되어 있는지 알 수 있습니다. 그런 다음 위에서와 동일한 논리를 따르는 `ComputeIK` 단계를 생성하고, `GeneratePlacePose` 단계를 전달합니다.
    
    
    {
      // 놓기 포즈 샘플링
      auto stage = std::make_unique<mtc::stages::GeneratePlacePose>("generate place pose");
      stage->properties().configureInitFrom(mtc::Stage::PARENT);
      stage->properties().set("marker_ns", "place_pose");
      stage->setObject("object");
    
      geometry_msgs::msg::PoseStamped target_pose_msg;
      target_pose_msg.header.frame_id = "object";
      target_pose_msg.pose.position.y = 0.5;
      target_pose_msg.pose.orientation.w = 1.0;
      stage->setPose(target_pose_msg);
      stage->setMonitoredStage(attach_object_stage);  // attach_object_stage에 연결
    
      // 역운동학 계산
      auto wrapper =
          std::make_unique<mtc::stages::ComputeIK>("place pose IK", std::move(stage));
      wrapper->setMaxIKSolutions(2);
      wrapper->setMinSolutionDistance(1.0);
      wrapper->setIKFrame("object");
      wrapper->properties().configureInitFrom(mtc::Stage::PARENT, { "eef", "group" );
      wrapper->properties().configureInitFrom(mtc::Stage::INTERFACE, { "target_pose" });
      place->insert(std::move(wrapper));
    }
    

이제 물체를 놓을 준비가 되었으므로, 관절 보간 플래너를 사용하는 `MoveTo` 단계를 통해 손을 엽니다.
    
    
    {
      auto stage = std::make_unique<mtc::stages::MoveTo>("open hand", interpolation_planner);
      stage->setGroup(hand_group_name);
      stage->setGoal("open");
      place->insert(std::move(stage));
    }
    

이제 손을 물체와 충돌하도록 다시 허용할 수 있습니다. 이는 물체를 더 이상 잡아둘 필요가 없기 때문입니다. 이는 물체를 더 이상 잡아둘 필요가 없으므로, 거의同じように`allowCollisions`를 사용하지만, 마지막 인수를 `true` 대신 `false`로 설정합니다.
    
    
    {
      auto stage =
          std::make_unique<mtc::stages::ModifyPlanningScene>("forbid collision (hand,object)");
      stage->allowCollisions("object",
                            task.getRobotModel()
                                ->getJointModelGroup(hand_group_name)
                                ->getLinkModelNamesWithCollisionGeometry(),
                            false);
      place->insert(std::move(stage));
    }
    

이제 물체를 분리하기 위해 `detachObject`를 사용할 수 있습니다.
    
    
    {
      auto stage = std::make_unique<mtc::stages::ModifyPlanningScene>("detach object");
      stage->detachObject("object", hand_frame);
      place->insert(std::move(stage));
    }
    

물체로부터 후퇴하기 위해 `MoveRelative` 단계를 사용합니다. 이는 위에서 설명한 `approach object` 및 `lift object` 단계와 유사하게 수행됩니다.
    
    
    {
      auto stage = std::make_unique<mtc::stages::MoveRelative>("retreat", cartesian_planner);
      stage->properties().configureInitFrom(mtc::Stage::PARENT, { "group" });
      stage->setMinMaxDistance(0.1, 0.3);
      stage->setIKFrame(hand_frame);
      stage->properties().set("marker_ns", "retreat");
    
      // 후퇴 방향 설정
      geometry_msgs::msg::Vector3Stamped vec;
      vec.header.frame_id = "world";
      vec.vector.x = -0.5;
      stage->setDirection(vec);
      place->insert(std::move(stage));
    }
    

이제 place 시리얼 컨테이너를 완성하고 작업을 추가합니다.
    
    
      task.add(std::move(place));
    }
    

마지막 단계는 집으로 복귀하는 것입니다. 여기서는 `MoveTo` 단계를 사용하고, Panda SRDF에서 정의된 `ready` 포즈를 목표로 전달합니다.
    
    
    {
      auto stage = std::make_unique<mtc::stages::MoveTo>("return home", interpolation_planner);
      stage->properties().configureInitFrom(mtc::Stage::PARENT, { "group" });
      stage->setGoal("ready");
      task.add(std::move(stage));
    }
    

모든 단계를 다음 줄 위에 추가해야 합니다.
    
    
      // 위의 줄에 모든 단계가 작업에 추가되었습니다
    
      return task;
    }
    

축하합니다! 이제 MoveIt Task Constructor를 사용하여 픽 앤드 플레이스 작업을 정의했습니다! 시도해 보려면 코드를 빌드하고 실행하세요:
    
    
    ros2 launch mtc_tutorial pick_place_demo.launch.py
    

## 7 추가 논의[](<pick_and_place_with_moveit_task_constructor.md#further-discussion> "링크")

작업의 각 단계는 Motion Planning Tasks 창에 표시됩니다. 단계를 클릭하면 오른쪽 창에 해당 단계에 대한 추가 정보가 표시됩니다. 오른쪽 창에는 다양한 솔루션과 그에 따른 비용이 표시됩니다. 단계 유형과 로봇 구성에 따라 솔루션이 하나만 표시될 수도 있습니다.

솔루션 비용 중 하나를 클릭하면 해당 단계의 계획을 따르는 로봇의 애니메이션을 볼 수 있습니다. 창의 오른쪽 상단에 있는 "Exec" 버튼을 클릭하면 해당 movimento을 실행할 수 있습니다.

MoveIt 튜토리얼에 포함된 완전한 MoveIt Task Constructor 예를 실행하려면:
    
    
    ros2 launch moveit2_tutorials mtc_demo.launch.py
    

그리고 두 번째 터미널에서:
    
    
    ros2 launch moveit2_tutorials pick_place_demo.launch.py
    

### 7.1 터미널에 출력되는 디버깅 정보[](<pick_and_place_with_moveit_task_constructor.md#debugging-information-printed-to-the-terminal> "링크")

MTC를 실행할 때 터미널에 다음과 같은 다이어그램이 출력됩니다:
    
    
    [demo_node-1]     1  - ←   1 →   -  0 / initial_state
    [demo_node-1]     -  0 →   0 →   -  0 / move_to_home
    

이 예^은 두 개의 단계를 보여줍니다. 첫 번째 단계(“initial_state”)는 `CurrentState` 유형의 단계로, `PlanningScene`을 초기화하고 그 순간에 존재하는 충돌 객체를 캡처합니다. 이 단계에 대한 포인터를 사용하여 로봇의 상태를 검색할 수 있습니다. `CurrentState`는 `Generator`에서 상속받으므로 솔루션을 앞뒤로 모두 전달합니다. 이는 화살표가 양방향으로 표시됨을 의미합니다.

  * 첫 번째 `1`은 이전 단계로 뒤로 성공적으로 전파된 솔루션이 하나 있음을 나타냅니다.

  * 화살표 사이의 두 번째 `1`은 생성된 솔루션이 하나 있음을 나타냅니다.

  * `0`은 다음 단계로 앞으로 성공적으로 전파된 솔루션이 없음을 나타내며, 이는 다음 단계가 실패했기 때문입니다.




두 번째 단계(“move_to_home”)는 `MoveTo` 유형의 단계입니다. 이전 단계의 전파 방향을 상속받으므로 두 화살표 모두 앞으로 향합니다. `0`들은 이 단계가 완전히 실패했음을 나타냅니다. 왼쪽에서 오른쪽까지, 이 `0`들의 의미는 다음과 같습니다:

  * 이전 단계로부터 솔루션을 받지 못함

  * 솔루션을 생성하지 못함

  * 다음 단계로 솔루션을 전파하지 못함




이 경우, “move_to_home” 단계가 실패의 근본 원인임을 알 수 있습니다. 문제점은 충돌에 있는 홈 상태였습니다. 새로운 충돌이 없는 홈 위치를 정의함으로써 문제를 해결할 수 있었습니다.

### 7.2 단계[](<pick_and_place_with_moveit_task_constructor.md#stages> "링크")

작업에서 개별 단계에 대한 정보를 검색할 수 있습니다. 예를 들어, 여기서 단계의 고유 ID를 검색하는 방법을 보여줍니다:
    
    
    uint32_t const unique_stage_id = task_.stages()->findChild(stage_name)->introspectionId();
    

`CurrentState` 유형의 단계는 단순히 로봇의 현재 상태를 검색하는 것이 아닙니다. 또한 `PlanningScene` 객체를 초기화하고 그 순간에 존재하는 충돌 객체를 캡처합니다.

MTC 단계는 앞뒤로 전파될 수 있습니다. 단계가 어떤 방향으로 전파되는지는 RViz GUI의 화살표를 보고 쉽게 확인할 수 있습니다. 뒤로 전파할 때 많은 작업의 논리가 반전됩니다. 예를 들어, `ModifyPlanningScene` 단계에서 객체와의 충돌을 허용하려면 `allowCollisions(true)` 대신 `allowCollisions(false)`를 호출해야 합니다. 이에 대한 논의는 [여기서](<https://github.com/moveit/moveit_task_constructor/issues/349>) 확인할 수 있습니다.
