---
source: https://moveit.picknik.ai/main/doc/tutorials/your_first_project/your_first_project.html
---

# 첫 번째 C++ MoveIt 프로젝트[](<your_first_project.md#your-first-c-moveit-project> "이 제목으로 링크")

이 튜토리얼에서는 MoveIt을 사용한 첫 번째 C++ 애플리케이션 작성 방법을 단계별로 안내합니다.

경고: MoveIt의 대부분의 기능은 전체 Move Group 기능을 위해 추가 파라미터가 필요하기 때문에 제대로 작동하지 않습니다. 완전한 설정을 위해서는 [Move Group C++ 인터페이스 튜토리얼](<../../examples/move_group_interface/move_group_interface_tutorial.md>)을 계속 진행하세요.

## 사전 요구 사항[](<your_first_project.md#prerequisites> "이 제목으로 링크")

아직 진행하지 않았다면 [시작하기](<../getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

이 튜토리얼은 ROS 2의 기초를 이해하고 있다고 가정합니다. 이를 준비하기 위해 [공식 ROS 2 튜토리얼](<https://docs.ros.org/en/rolling/Tutorials.html>)을 “간단한 퍼블리셔와 서브스크라이버 작성 (C++)”까지 완료하세요.

## 단계[](<your_first_project.md#steps> "이 제목으로 링크")

### 1 패키지 생성[](<your_first_project.md#create-a-package> "이 제목으로 링크")

터미널을 열고 [ROS 2 설치 소스](<https://docs.ros.org/en/rolling/Tutorials/Configuring-ROS2-Environment.html>)를 설정하여 `ros2` 명령이 작동하도록 하세요.

[시작하기 튜토리얼](<../getting_started/getting_started.md>)에서 생성한 `ws_moveit` 디렉터리로 이동하세요.

소스 코드를 배치하는 `src` 디렉터리로 이동하세요.

ROS 2 명령줄 도구를 사용하여 새 패키지를 생성합니다:
    
    
    ros2 pkg create \
     --build-type ament_cmake \
     --dependencies moveit_ros_planning_interface rclcpp \
     --node-name hello_moveit hello_moveit
    

이 명령을 실행하면 새로운 디렉터리에 일부 파일이 생성되었다는 내용이 출력됩니다.

`moveit_ros_planning_interface`와 `rclcpp`를 의존성으로 추가했음을 참고하세요. 이는 `package.xml`과 `CMakeLists.txt` 파일에 필요한 변경을 가하여 이 두 패키지에 의존할 수 있게 합니다.

편집기에서 `ws_moveit/src/hello_moveit/src/hello_moveit.cpp`에 생성된 새 소스 파일을 엽니다.

### 2 ROS 노드 및 실행기 생성[](<your_first_project.md#create-a-ros-node-and-executor> "이 제목으로 링크")

다음 코드 블록은 일정량의 보일러플레이트 코드이지만, ROS 2 튜토리얼에서 보아온 형태와 유사할 것입니다.
    
    
    #include <memory>
    
    #include <rclcpp/rclcpp.hpp>
    #include <moveit/move_group_interface/move_group_interface.hpp>
    
    int main(int argc, char * argv[])
    {
      // Initialize ROS and create the Node
      rclcpp::init(argc, argv);
      auto const node = std::make_shared<rclcpp::Node>(
        "hello_moveit",
        rclcpp::NodeOptions().automatically_declare_parameters_from_overrides(true)
      );
    
      // Create a ROS logger
      auto const logger = rclcpp::get_logger("hello_moveit");
    
      // Next step goes here
    
      // Shutdown ROS
      rclcpp::shutdown();
      return 0;
    }
    

#### 2.1 빌드 및 실행[](<your_first_project.md#build-and-run> "이 제목으로 링크")

프로그램을 빌드하고 실행하여 다음 단계로 넘어가기 전에 모든 것이 올바르게 작동하는지 확인하겠습니다.

워크스페이스 디렉터리 `ws_moveit`로 다시 이동하고 다음 명령을 실행하세요:
    
    
    colcon build --mixin debug
    

빌드가 성공하면, **새 터미널을 열고** 해당 터미널에서 워크스페이스 환경 스크립트를 소싱하여 프로그램을 실행할 수 있도록 하세요.
    
    
    cd ~/ws_moveit
    source install/setup.bash
    

프로그램을 실행하고 출력 결과를 확인하세요.
    
    
    ros2 run hello_moveit hello_moveit
    

프로그램이 오류 없이 실행되고 종료되어야 합니다.

#### 2.2 코드 검토[](<your_first_project.md#examine-the-code> "이 제목으로 링크")

상단에 포함된 헤더는 표준 C++ 헤더와 나중에 사용할 ROS 및 MoveIt 헤더입니다.

그 다음에는 rclcpp를 초기화하는 일반적인 호출이 있고, 그에続いて 노드를 생성합니다.
    
    
    auto const node = std::make_shared<rclcpp::Node>(
      "hello_moveit",
      rclcpp::NodeOptions().automatically_declare_parameters_from_overrides(true)
    );
    

첫 번째 인수는 ROS가 고유한 노드 이름을 지정하는 데 사용할 문자열입니다. 두 번째 인수는 ROS 파라미터를 사용하는 방식 때문에 MoveIt에 필요합니다.

다음으로, 로그 출력을 정리하고 구성 가능한 상태로 유지하기 위해 [ROS 로거](<https://docs.ros.org/en/humble/Tutorials/Demos/Logging-and-logger-configuration.html>) “hello_moveit”를 생성합니다.
    
    
    // Create a ROS logger
    auto const logger = rclcpp::get_logger("hello_moveit");
    

마지막으로, ROS를 종료하는 코드가 있습니다.
    
    
    // Shutdown ROS
    rclcpp::shutdown();
    return 0;
    

### 3 MoveGroupInterface를 사용한 계획 및 실행[](<your_first_project.md#plan-and-execute-using-movegroupinterface> "이 제목으로 링크")

“Next step goes here” 주석 대신 이 코드를 추가하세요:
    
    
    // Create the MoveIt MoveGroup Interface
    using moveit::planning_interface::MoveGroupInterface;
    auto move_group_interface = MoveGroupInterface(node, "manipulator");
    
    // Set a target Pose
    auto const target_pose = []{
      geometry_msgs::msg::Pose msg;
      msg.orientation.w = 1.0;
      msg.position.x = 0.28;
      msg.position.y = -0.2;
      msg.position.z = 0.5;
      return msg;
    }();
    move_group_interface.setPoseTarget(target_pose);
    
    // Create a plan to that target pose
    auto const [success, plan] = [&move_group_interface]{
      moveit::planning_interface::MoveGroupInterface::Plan msg;
      auto const ok = static_cast<bool>(move_group_interface.plan(msg));
      return std::make_pair(ok, msg);
    }();
    
    // Execute the plan
    if(success) {
      move_group_interface.execute(plan);
    } else {
      RCLCPP_ERROR(logger, "Planning failed!");
    }
    

#### 3.1 빌드 및 실행[](<your_first_project.md#id1> "이 제목으로 링크")

전에 했던 것처럼 코드를 실행하기 전에 먼저 빌드해야 합니다.

워크스페이스 디렉터리 `ws_moveit`에서 다음 명령을 실행하세요:
    
    
    colcon build --mixin debug
    

빌드가 성공하면, 이전 튜토리얼의 데모 런치 파일을 재사용하여 별도의 터미널에서 RViz와 MoveGroup 노드를 시작해야 합니다. 워크스페이스를 소싱한 후 다음 명령을 실행하세요:
    
    
    ros2 launch moveit2_tutorials demo.launch.py
    

그런 다음 RViz의 `Displays` 창에서 `MotionPlanning/Planning Request` 항목으로 이동하여 `Query Goal State` 체크박스의 선택을 해제하세요.

[![../../../_images/rviz_1.png](../../../_images/rviz_1.png) ](<../../../_images/rviz_1.png>)

세 번째 터미널에서 워크스페이스를 소싱하고 프로그램을 실행하세요.
    
    
    ros2 run hello_moveit hello_moveit
    

이 명령은 RViz의 로봇을 움직여 다음과 같은 자세로 이동하게 할 것입니다:

[![../../../_images/rviz_2.png](../../../_images/rviz_2.png) ](<../../../_images/rviz_2.png>)

참고: 데모 런치 파일을 먼저 실행하지 않고 `hello_moveit` 노드를 직접 실행하면, 10초 동안 기다린 후 다음과 같은 오류를 출력하고 종료됩니다.
    
    
    [ERROR] [1644181704.350825487] [hello_moveit]: Could not find parameter robot_description and did not receive robot_description via std_msgs::msg::String subscription within 10.000000 seconds.
    

这是因为 `demo.launch.py` 런치가 시작하는 `MoveGroup` 노드가 로봇 설명을 제공하기 때문입니다. `MoveGroupInterface`가 생성될 때, 로봇 설명을 발행하는 토픽을 찾는 노드를 찾게 됩니다. 10초 이내에それを 찾을 수 없는 경우, 이 오류를 출력하고 프로그램을 종료합니다.

#### 3.2 코드 검토[](<your_first_project.md#id2> "이 제목으로 링크")

먼저 `MoveGroupInterface`를 생성합니다. 이 객체는 `move_group`와 상호작용하여 경로를 계획하고 실행하는 데 사용됩니다. 이 프로그램에서 생성하는 유일한 가변 객체라는 점에 유의하세요. 또 하나 주의할 점은 여기서 생성하는 `MoveGroupInterface` 객체의 두 번째 인수인 `"manipulator"`입니다. 이것은 우리가 이 `MoveGroupInterface`로 조작할 로봇 설명에 정의된 관절 그룹입니다.
    
    
    using moveit::planning_interface::MoveGroupInterface;
    auto move_group_interface = MoveGroupInterface(node, "manipulator");
    

그런 다음 대상 포즈를 설정하고 계획을 수립합니다. 여기서 주의할 점은 대상 포즈만 설정한다는 것입니다(`setPoseTarget`을 통해). 시작 포즈는 기본적으로 조인트 상태 퍼블리셔가 게시하는 위치이며, 이는 `MoveGroupInterface::setStartState*` 계열 함수를 사용하여 변경할 수 있지만(이 튜토리얼에서는 하지 않음) 그렇습니다.

다음 섹션에서 한 가지 더 주목할 점은 `target_pose` 메시지 유형을 구성하고 계획을 세울 때 람다를 사용한다는 점입니다. 이는 더 선언적인 스타일로 코드를 작성할 수 있게 하는 현대적인 C++ 코드베이스에서 흔히 볼 수 있는 패턴입니다. 이 패턴에 대한 자세한 정보는 튜토리얼 끝 부분의 링크를 참고하세요.
    
    
    // Set a target Pose
    auto const target_pose = []{
      geometry_msgs::msg::Pose msg;
      msg.orientation.w = 1.0;
      msg.position.x = 0.28;
      msg.position.y = -0.2;
      msg.position.z = 0.5;
      return msg;
    }();
    move_group_interface.setPoseTarget(target_pose);
    
    // Create a plan to that target pose
    auto const [success, plan] = [&move_group_interface]{
      moveit::planning_interface::MoveGroupInterface::Plan msg;
      auto const ok = static_cast<bool>(move_group_interface.plan(msg));
      return std::make_pair(ok, msg);
    }();
    

마지막으로, 계획이 성공하면 계획을 실행하고, 그렇지 않으면 오류를 기록합니다:
    
    
    // Execute the plan
    if(success) {
      move_group_interface.execute(plan);
    } else {
      RCLCPP_ERROR(logger, "Planning failed!");
    }
    

## 요약[](<your_first_project.md#summary> "이 제목으로 링크")

  * ROS 2 패키지를 생성하고 MoveIt을 사용한 첫 번째 프로그램을 작성했습니다.

  * MoveGroupInterface를 사용하여 움직임을 계획하고 실행하는 방법을 배웠습니다.

  * [이 튜토리얼의 끝에 있는 전체 hello_moveit.cpp 소스 코드 사본](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/your_first_project/kinova_hello_moveit.cpp>).




## 추가 참고 자료[](<your_first_project.md#further-reading> "이 제목으로 링크")

  * 람다를 사용하여 객체를 상수로 초기화할 수 있었습니다. 이 기법은 IIFE( 즉시 호출 함수 표현)라고 알려져 있습니다. [C++ Stories에서 이 패턴에 대해 자세히 읽어보세요](<https://www.cppstories.com/2016/11/iife-for-complex-initialization/>).

  * 가능한 모든 것을 const로 선언했습니다. [const를 사용하는 것이 유용한 이유에 대해 자세히 읽어보세요](<https://www.cppstories.com/2016/12/please-declare-your-variables-as-const/>).




## 다음 단계[](<your_first_project.md#next-step> "이 제목으로 링크")

다음 튜토리얼 [RViz에서의 시각화](<../visualizing_in_rviz/visualizing_in_rviz.md>)에서는 여기서 빌드한 프로그램을 확장하여 RViz에서 시각적 마커를 만들어 MoveIt이 수행하는 작업을 더 쉽게 이해할 수 있도록 할 것입니다.
