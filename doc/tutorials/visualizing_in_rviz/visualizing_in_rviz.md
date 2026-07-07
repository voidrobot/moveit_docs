---
source: https://moveit.picknik.ai/main/doc/tutorials/visualizing_in_rviz/visualizing_in_rviz.html
---

# RViz에서 시각화하기[](<visualizing_in_rviz.md#visualizing-in-rviz> "이 제목으로 링크")

이 튜토리얼에서는 RViz에서 시각화를 렌더링하여 MoveIt 애플리케이션이 무엇을 하는지 더 쉽게 이해할 수 있는 도구를 소개합니다.

## 필수 조건[](<visualizing_in_rviz.md#prerequisites> "이 제목으로 링크")

이미 수행하지 않았다면, [첫 번째 프로젝트](<../your_first_project/your_first_project.md>)의 단계를 완료했는지 확인하세요. 이 프로젝트는 이전 튜토리얼에서 중단된 `hello_moveit` 프로젝트로 시작하는 것을 가정합니다.

## 단계[](<visualizing_in_rviz.md#steps> "이 제목으로 링크")

### 1 의존성 moveit_visual_tools 추가하기[](<visualizing_in_rviz.md#add-the-dependency-moveit-visual-tools> "이 제목으로 링크")

`hello_moveit` 프로젝트의 `package.xml`에서 다른 `<depend>` 문 뒤에 이 줄을 추가하세요:
    
    
    <depend>moveit_visual_tools</depend>
    

그런 다음 `CMakeLists.txt`에서 `find_package` 문 섹션에 이 줄을 추가하세요:
    
    
    find_package(moveit_visual_tools REQUIRED)
    

파일 더 아래에서 `ament_target_dependencies` 매크로 호출을 확장하여 이 종속성을 포함하도록 수정하세요:
    
    
    ament_target_dependencies(
      hello_moveit
      "moveit_ros_planning_interface"
      "moveit_visual_tools"
      "rclcpp"
    )
    

의존성을 올바르게 추가했는지 확인하려면 소스 파일 `hello_moveit.cpp`에 필요한 인클루드를 추가하세요:
    
    
    #include <moveit_visual_tools/moveit_visual_tools.h>
    

이 모든 것이 정상적으로 작동하는지 테스트하려면 워크스페이스 디렉터리에서 터미널을 엽니다(ROS 설치를 opt에서 소스했는지 기억하세요)하고 colcon으로 빌드하세요:
    
    
    cd ~/ws_moveit
    colcon build --mixin debug
    

### 2 ROS 실행자 생성하고 스레드에서 노드 스핀하기[](<visualizing_in_rviz.md#create-a-ros-executor-and-spin-the-node-on-a-thread> "이 제목으로 링크")

MoveItVisualTools을 초기화하기 전에 ROS 노드에서 스핀이 실행 중인 실행자가 필요합니다. 이는 MoveItVisualTools이 ROS 서비스 및 토픽과 상호작용하는 방식 때문입니다. 먼저 상단에 스레딩 라이브러리를 인클루드에 추가하세요.
    
    
    #include <thread>  // <---- 이 줄을 상단의 인클루드 세트에 추가하세요
    

로거를 생성하고 이름을 지정함으로써 프로그램 로그를 정리할 수 있습니다.

> 
>     // ROS 로거 생성
>     auto const logger = rclcpp::get_logger("hello_moveit");
>     

다음으로, MoveIt MoveGroup 인터페이스를 생성하기 전에 실행자를 추가하세요.
    
    
      // MoveItVisualTools이 ROS와 상호작용할 수 있도록 SingleThreadedExecutor 스핀업
      rclcpp::executors::SingleThreadedExecutor executor;
      executor.add_node(node);
      auto spinner = std::thread([&executor]() { executor.spin(); });
    
      // MoveIt MoveGroup 인터페이스 생성
    
    ...
    

마지막으로, 종료하기 전에 스레드를 반드시 참여시켜야 합니다.
    
    
    // ROS 종료
    rclcpp::shutdown();  // <--- 이 호출로 스레드 내의 스핀 함수가 반환됩니다
    spinner.join();  // <--- 종료하기 전에 스레드 참여
    return 0;
    

이러한 변경 후, 구문 오류가 없는지 확인하기 위해 워크스페이스를 다시 빌드하세요.

### 3 MoveItVisualTools 생성 및 초기화하기[](<visualizing_in_rviz.md#create-and-initialize-moveitvisualtools> "이 제목으로 링크")

다음으로, MoveGroupInterface를 구성한 후에 MoveItVisualTools을 구성하고 초기화하세요.
    
    
    // MoveIt MoveGroup 인터페이스 생성
    using moveit::planning_interface::MoveGroupInterface;
    auto move_group_interface = MoveGroupInterface(node, "manipulator");
    
    // MoveItVisualTools 구성 및 초기화
    auto moveit_visual_tools = moveit_visual_tools::MoveItVisualTools{
        node, "base_link", rviz_visual_tools::RVIZ_MARKER_TOPIC,
        move_group_interface.getRobotModel()};
    moveit_visual_tools.deleteAllMarkers();
    moveit_visual_tools.loadRemoteControl();
    

생성자에 다음을 전달합니다: ROS 노드, 로봇의 베이스 링크, 사용할 마커 토픽(나중에 자세히 설명), 그리고 로봇 모델(move_group_interface에서 얻음). 다음으로, 모든 마커를 삭제하는 호출을 수행합니다. 이는 이전 실행에서 남은 렌더링된 상태를 RViz에서 지웁니다. 마지막으로, 원격 제어를 로드합니다. 원격 제어는 정말 간단한 플러그인으로, RViz에서 버튼을 통해 프로그램과 상호작용할 수 있게 해줍니다.

### 4 시각화를 위한 클로저 작성하기[](<visualizing_in_rviz.md#write-closures-for-visualizations> "이 제목으로 링크")

구성과 초기화를 마친 후, 지금 우리는 프로그램의 나중 부분에서 RViz에서 시각화를 렌더링하는 데 도움이 되는 클로저(현재 범위의 변수에 접근할 수 있는 함수 객체)를 생성합니다.
    
    
    // 시각화를 위한 클로저 생성
    auto const draw_title = [&moveit_visual_tools](auto text) {
      auto const text_pose = [] {
        auto msg = Eigen::Isometry3d::Identity();
        msg.translation().z() = 1.0;  // 베이스 링크 위 1m에 텍스트 배치
        return msg;
      }();
      moveit_visual_tools.publishText(text_pose, text, rviz_visual_tools::WHITE,
                                      rviz_visual_tools::XLARGE);
    };
    auto const prompt = [&moveit_visual_tools](auto text) {
      moveit_visual_tools.prompt(text);
    };
    auto const draw_trajectory_tool_path =
        [&moveit_visual_tools,
         jmg = move_group_interface.getRobotModel()->getJointModelGroup(
             "manipulator")](auto const trajectory) {
          moveit_visual_tools.publishTrajectoryLine(trajectory, jmg);
        };
    

세 개의 클로저 각각은 `moveit_visual_tools`를 참조로 캡처하고, 마지막 클로저는 계획 중인 조인트 모델 그룹 객체에 대한 포인터를 캡처합니다. 각각은 RViz에서 무언가를 변경하는 `moveit_visual_tools`의 함수를 호출합니다.

  * 첫 번째인 `draw_title`은 로봇의 베이스 위 1미터에 텍스트를 추가합니다. 이는 프로그램의 고수준 상태를 보여주는 유용한 방법입니다.

  * 두 번째는 `prompt` 함수를 호출합니다. 이 함수는 사용자가 RViz에서 `다음` 버튼을 누를 때까지 프로그램을 차단합니다. 이는 디버깅 중에 프로그램을 단계별로 진행하는 데 유용합니다.

  * 마지막 하나는 계획된 궤적의 툴 경로를 그립니다. 이는 툴의 관점에서 계획된 궤적을 이해하는 데 종종 도움이 됩니다.


람다를 이렇게 만드는 이유는 단순히 코드의 나중에 오는 부분을 더 읽고 이해하기 쉽게 만들기 위해서입니다. 소프트웨어를 작성할 때 기능에 이름을 붙여 재사용과 독립적인 테스트가 쉬운 named 함수로 나누는 것이 종종 도움이 됩니다. 다음 섹션에서 우리가 만든 이러한 함수를 어떻게 사용하는지 볼 수 있습니다.

### 5 프로그램 단계 시각화하기[](<visualizing_in_rviz.md#visualize-the-steps-of-your-program> "이 제목으로 링크")

이제 프로그램 중간 부분의 코드를 보강하겠습니다. 계획 및 실행을 위한 코드를 업데이트하여 이러한 새로운 기능을 포함시키세요:
    
    
    // 목표 포즈 설정
    auto const target_pose = [] {
      geometry_msgs::msg::Pose msg;
      msg.orientation.w = 1.0;
      msg.position.x = 0.28;
      msg.position.y = -0.2;
      msg.position.z = 0.5;
      return msg;
    }();
    move_group_interface.setPoseTarget(target_pose);
    
    // 목표 포즈에 대한 계획 생성
    prompt("Press 'Next' in the RvizVisualToolsGui window to plan");
    draw_title("Planning");
    moveit_visual_tools.trigger();
    auto const [success, plan] = [&move_group_interface] {
      moveit::planning_interface::MoveGroupInterface::Plan msg;
      auto const ok = static_cast<bool>(move_group_interface.plan(msg));
      return std::make_pair(ok, msg);
    }();
    
    // 계획 실행
    if (success) {
      draw_trajectory_tool_path(plan.trajectory);
      moveit_visual_tools.trigger();
      prompt("Press 'Next' in the RvizVisualToolsGui window to execute");
      draw_title("Executing");
      moveit_visual_tools.trigger();
      move_group_interface.execute(plan);
    } else {
      draw_title("Planning Failed!");
      moveit_visual_tools.trigger();
      RCLCPP_ERROR(logger, "Planning failed!");
    }
    

알아차리실 사항은 각 RViz에서 렌더링된 내용을 변경한 후에 `moveit_visual_tools`의 `trigger` 메서드를 호출해야 한다는 점입니다. 이는 마커 토픽의 대역폭을 줄이기 위해 RViz로 전송되는 메시지가 배치되어 배치되고 `trigger`를 호출할 때 전송되기 때문입니다.

마지막으로, 코드 추가가 올바른지 확인하기 위해 프로젝트를 다시 빌드하세요.
    
    
    cd ~/ws_moveit
    source /opt/ros/rolling/setup.bash
    colcon build --mixin debug
    

### 6 RViz에서 시각화 활성화하기[](<visualizing_in_rviz.md#enable-visualizations-in-rviz> "이 제목으로 링크")

새 터미널을 열고 워크스페이스를 소스한 다음 RViz를 여는 데모 런치 파일을 시작하세요.
    
    
    cd ~/ws_moveit
    source install/setup.bash
    ros2 launch moveit2_tutorials demo.launch.py
    

“Displays” 탭에서 “MotionPlanning”의 체크를 해제하여 숨깁니다. 다음 부분에서는 “MotionPlanning” 플러그인을 사용하지 않을 것입니다.

![../../../_images/uncheck_motion_planning.png](../../../_images/uncheck_motion_planning.png) ![../../../_images/unchecked_motion_planning.png](../../../_images/unchecked_motion_planning.png)

프로그램에 추가한 프롬프트와 상호작용하는 버튼을 추가하려면 “Panels/Add New Panel” 메뉴를 통해 다이얼로그를 엽니다.

![../../../_images/panel_menu.png](../../../_images/panel_menu.png)

그런 다음 `RvizVisualToolsGui`를 선택하고 확인을 클릭합니다. 이렇게 하면 왼쪽 하단에 프로그램을 진행하는 데 사용할 `다음` 버튼이 있는 새 패널이 생성됩니다.

![../../../_images/add_rviz_tools_gui.png](../../../_images/add_rviz_tools_gui.png) ![../../../_images/next_button.png](../../../_images/next_button.png)

마지막으로, 추가한 시각화를 렌더링하는 `Marker Array`를 추가해야 합니다. “Displays” 패널의 “Add” 버튼을 클릭하세요.

![../../../_images/add_button.png](../../../_images/add_button.png)

`Marker Array`를 선택하고 `확인`을 클릭하세요.

![../../../_images/marker_array.png](../../../_images/marker_array.png)

Displays 패널의 아이템 목록 하단으로 스크롤하여 새로 추가된 Marker Array가 사용하는 토픽을 `/rviz_visual_tools`로 편집하세요.

![../../../_images/marker_array_topic.png](../../../_images/marker_array_topic.png)

이제 시각화가 추가된 새 프로그램을 실행할 준비가 되었습니다.

### 7 프로그램 실행하기[](<visualizing_in_rviz.md#run-the-program> "이 제목으로 링크")

새 터미널에서 워크스페이스로 이동하고 워크스페이스를 소스한 다음 `hello_moveit`을 실행하세요:
    
    
    cd ~/ws_moveit
    source install/setup.bash
    ros2 run hello_moveit hello_moveit
    

다음과 같은 로그와 함께 프로그램이 중지된 것을 볼 수 있습니다:
    
    
    [INFO] [1652822889.492940200] [hello_moveit.remote_control]: Waiting to continue: Press 'Next' in the RvizVisualToolsGui window to plan
    

RViz에서 `다음` 버튼을 클릭하고 애플리케이션이 진행되는 것을 확인하세요.

![../../../_images/planning.png](../../../_images/planning.png)

다음 버튼을 클릭한 후, 애플리케이션이 계획을 세우고 로봇 위에 제목을 추가하며 도구 경로를 나타내는 선을 그린 것을 볼 수 있습니다. 계속하려면 `다음` 버튼을 다시 눌러 로봇이 계획을 실행하는 것을 확인하세요.

![../../../_images/executing.png](../../../_images/executing.png)

## 요약[](<visualizing_in_rviz.md#summary> "이 제목으로 링크")

MoveIt으로 작성한 프로그램을 확장하여 RViz의 Gui와 상호작용하도록 하여, 버튼으로 프로그램을 단계별로 진행하고, 로봇 위에 텍스트를 렌더링하며, 계획한 도구 경로를 표시할 수 있게 되었습니다.

## 추가 읽기[](<visualizing_in_rviz.md#further-reading> "이 제목으로 링크")

  * MoveItVisualTools에는 로봇 운동을 시각화하는 데 유용한 많은 다른 기능이 있습니다. [여기에서 자세히 읽어볼 수 있습니다](<https://github.com/moveit/moveit_visual_tools/tree/ros2>).

  * [MoveItCpp 튜토리얼](<../../examples/moveit_cpp/moveitcpp_tutorial.md>)에서도 `MoveItVisualTools` 사용 예제를 더 찾아볼 수 있습니다.

  * [여기에서 전체 hello_moveit.cpp 소스의 사본을 확인할 수 있습니다](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/visualizing_in_rviz/hello_moveit.cpp>).




## 다음 단계[](<visualizing_in_rviz.md#next-step> "이 제목으로 링크")

다음 튜토리얼 [객체 주위 계획하기](<../planning_around_objects/planning_around_objects.md>)에서는 여기서 구축한 프로그램을 확장하여 충돌 환경을 추가하고 이러한 변경 사항으로 로봇이 계획하는 모습을 볼 수 있습니다.
