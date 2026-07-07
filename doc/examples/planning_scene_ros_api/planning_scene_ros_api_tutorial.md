---
source: https://moveit.picknik.ai/main/doc/examples/planning_scene_ros_api/planning_scene_ros_api_tutorial.html
---

# Planning Scene ROS API[](<planning_scene_ros_api_tutorial.md#planning-scene-ros-api> "Link to this heading")

이 튜토리얼에서는 계획 장면 차이를 사용하여 두 가지 작업을 수행하는 방법을 살펴봅니다.

>   * 세계에 객체 추가 및 제거
> 
>   * 로봇에 객체 연결 및 분리
> 
> 


## 시작하기[](<planning_scene_ros_api_tutorial.md#getting-started> "Link to this heading")

아직 수행하지 않았다면, [시작하기](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 코드 실행[](<planning_scene_ros_api_tutorial.md#running-the-code> "Link to this heading")

두 개의 셸을 엽니다. 첫 번째 셸에서 RViz를 실행하고 모든 것이 로드될 때까지 기다립니다:
    
    
    ros2 launch moveit2_tutorials move_group.launch.py
    

두 번째 셸에서 이 데모의 실행 파일을 실행합니다:
    
    
    ros2 launch moveit2_tutorials planning_scene_ros_api_tutorial.launch.py
    

잠시 후, RViz 창이 나타나고 [RViz 시각화 튜토리얼](<../../tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md#rviz-visual-tools>)의 이 단계와 비슷하게 보일 것입니다. 각 데모 단계를 진행하려면 화면 하단의 **RvizVisualToolsGui** 패널에서 **Next** 버튼을 누르거나, 화면 상단의 **Tools** 패널에서 **Key Tool**을 선택한 다음 RViz에 포커스를 맞춘 상태에서 키보드에서 **0**을 누르면 됩니다.

## 예상 출력[](<planning_scene_ros_api_tutorial.md#expected-output> "Link to this heading")

RViz에서 다음을 확인할 수 있어야 합니다:
    

  * 계획 장면에서 객체가 나타납니다.

  * 객체가 로봇에 부착됩니다.

  * 객체가 로봇에서 분리됩니다.

  * 객체가 계획 장면에서 제거됩니다.




## 전체 코드[](<planning_scene_ros_api_tutorial.md#the-entire-code> "Link to this heading")

전체 코드는 [MoveIt GitHub 프로젝트에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/planning_scene_ros_api>)에서 확인할 수 있습니다.

### 시각화[](<planning_scene_ros_api_tutorial.md#visualization> "Link to this heading")

MoveItVisualTools 패키지는 RViz에서 객체, 로봇 및 경로를 시각화하고 스크립트의 단계별 내부 검토와 같은 디버깅 도구를 제공하는 다양한 기능을 제공합니다.
    
    
    rviz_visual_tools::RvizVisualTools visual_tools("panda_link0", "planning_scene_ros_api_tutorial", node);
    visual_tools.loadRemoteControl();
    visual_tools.deleteAllMarkers();
    

### ROS API[](<planning_scene_ros_api_tutorial.md#ros-api> "Link to this heading")

계획 장면 게시자에 대한 ROS API는 “차이”를 사용하는 토픽 인터페이스를 통해 제공됩니다. 계획 장면 차이는 현재 계획 장면(move_group 노드가 유지)과 사용자가 원하는 새 계획 장면 사이의 차이입니다.

### 필수 토픽 광고[](<planning_scene_ros_api_tutorial.md#advertise-the-required-topic> "Link to this heading")

출시자(퍼블리셔)를 생성하고 구독자를 기다립니다. 이 토픽은 실행 파일에서 재매핑해야 할 수 있음을 유의하세요.
    
    
    rclcpp::Publisher<moveit_msgs::msg::PlanningScene>::SharedPtr planning_scene_diff_publisher =
        node->create_publisher<moveit_msgs::msg::PlanningScene>("planning_scene", 1);
    while (planning_scene_diff_publisher->get_subscription_count() < 1)
    {
      rclcpp::sleep_for(std::chrono::milliseconds(500));
    }
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 연결된 객체 메시지 정의[](<planning_scene_ros_api_tutorial.md#define-the-attached-object-message> "Link to this heading")

이 메시지를 사용하여 세계에서 객체를 추가하거나 제거하고 로봇에 객체를 연결할 것입니다.
    
    
    moveit_msgs::msg::AttachedCollisionObject attached_object;
    attached_object.link_name = "panda_hand";
    /* 헤더에는 유효한 TF 프레임이 포함되어야 함*/
    attached_object.object.header.frame_id = "panda_hand";
    /* 객체의 ID */
    attached_object.object.id = "box";
    
    /* 기본 자세 */
    geometry_msgs::msg::Pose pose;
    pose.position.z = 0.11;
    pose.orientation.w = 1.0;
    
    /* 부착할 박스 정의 */
    shape_msgs::msg::SolidPrimitive primitive;
    primitive.type = primitive.BOX;
    primitive.dimensions.resize(3);
    primitive.dimensions[0] = 0.075;
    primitive.dimensions[1] = 0.075;
    primitive.dimensions[2] = 0.075;
    
    attached_object.object.primitives.push_back(primitive);
    attached_object.object.primitive_poses.push_back(pose);
    

로봇에 객체를 연결하려면 해당 작업을 ADD 작업으로 지정해야 함을 유의하세요.
    
    
    attached_object.object.operation = attached_object.object.ADD;
    

객체를 로봇 손에 연결하여 객체를 집는 시뮬레이션을 하려면, 충돌 검사기가 객체와 로봇 손 사이의 충돌을 무시하도록 해야 합니다.
    
    
    attached_object.touch_links = std::vector<std::string>{ "panda_hand", "panda_leftfinger", "panda_rightfinger" };
    

### 환경에 객체 추가[](<planning_scene_ros_api_tutorial.md#add-an-object-into-the-environment> "Link to this heading")

"world" 부분의 계획 장면에서 충돌 객체 집합에 객체를 추가하여 환경에 객체를 추가합니다. 여기서 attached_object 메시지의 "object" 필드만 사용함을 유의하세요.
    
    
    RCLCPP_INFO(LOGGER, "Adding the object into the world at the location of the hand.");
    moveit_msgs::msg::PlanningScene planning_scene;
    planning_scene.world.collision_objects.push_back(attached_object.object);
    planning_scene.is_diff = true;
    planning_scene_diff_publisher->publish(planning_scene);
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 간격: 동기식 vs 비동기식 업데이트[](<planning_scene_ros_api_tutorial.md#interlude-synchronous-vs-asynchronous-updates> "Link to this heading")

차이를 사용하여 move_group 노드와 상호작용하는 두 가지 별도의 메커니즘이 있습니다:

  * rosservice 호출을 통해 차이를 전송하고 차이가 적용될 때까지 차단(동기식 업데이트)

  * 토픽을 통해 차이를 전송하고 차이가 아직 적용되지 않았을 수도 있음에도 계속 진행(비동기식 업데이트)




이 튜토리얼의 대부분은 시각화 목적으로 긴 슬립을 삽입하여 비동기식 업데이트를 사용하지만(장기간 슬립으로 인해 비동기식 업데이트가 문제가 되지 않음), 다음 서비스 클라이언트로 planning_scene_diff_publisher를 대체하는 것이 완전히 타당할 것입니다:
    
    
    rclcpp::Client<moveit_msgs::srv::ApplyPlanningScene>::SharedPtr planning_scene_diff_client =
        node->create_client<moveit_msgs::srv::ApplyPlanningScene>("apply_planning_scene");
    planning_scene_diff_client->wait_for_service();
    

그리고 서비스 호출을 통해 계획 장면으로 차이를 전송합니다:
    
    
    auto request = std::make_shared<moveit_msgs::srv::ApplyPlanningScene::Request>();
    request->scene = planning_scene;
    std::shared_future<std::shared_ptr<moveit_msgs::srv::ApplyPlanningScene_Response>> response_future;
    response_future = planning_scene_diff_client->async_send_request(request).future.share();
    

서비스 응답을 기다립니다
    
    
    std::chrono::seconds wait_time(1);
    std::future_status fs = response_future.wait_for(wait_time);
    if (fs == std::future_status::timeout)
    {
      RCLCPP_ERROR(LOGGER, "Service timed out.");
    }
    else
    {
      std::shared_ptr<moveit_msgs::srv::ApplyPlanningScene_Response> planning_response;
      planning_response = response_future.get();
      if (planning_response->success)
      {
        RCLCPP_INFO(LOGGER, "Service successfully added object.");
      }
      else
      {
        RCLCPP_ERROR(LOGGER, "Service failed to add object.");
      }
    }
    

차이가 적용될 때까지 기다리지 않고 계속 진행되지 않음을 유의하세요.

### 로봇에 객체 연결[](<planning_scene_ros_api_tutorial.md#attach-an-object-to-the-robot> "Link to this heading")

로봇이 환경에서 객체를 집을 때, 로봇 모델을 다루는 어떤 구성 요소도 연결된 객체를 고려해야 하므로(예: 충돌 검사) 객체를 로봇에 "연결"해야 합니다.

객체 연결에는 두 가지 작업이 필요합니다
    

  * 환경에서 원래 객체 제거

  * 로봇에 객체 연결



    
    
    /* 먼저, REMOVE 객체 메시지 정의*/
    moveit_msgs::msg::CollisionObject remove_object;
    remove_object.id = "box";
    remove_object.header.frame_id = "panda_hand";
    remove_object.operation = remove_object.REMOVE;
    

첨부된 객체나 충돌 객체가 없도록 diff 메시지의 해당 필드를 먼저 비우는 방법을 확인하세요.
    
    
    /* REMOVE + ATTACH 작업 수행 */
    RCLCPP_INFO(LOGGER, "Attaching the object to the hand and removing it from the world.");
    planning_scene.world.collision_objects.clear();
    planning_scene.world.collision_objects.push_back(remove_object);
    planning_scene.robot_state.attached_collision_objects.push_back(attached_object);
    planning_scene.robot_state.is_diff = true;
    planning_scene_diff_publisher->publish(planning_scene);
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 로봇에서 객체 분리[](<planning_scene_ros_api_tutorial.md#detach-an-object-from-the-robot> "Link to this heading")

로봇에서 객체를 분리하려면 두 가지 작업이 필요합니다
    

  * 로봇에서 객체 분리

  * 환경에 객체 재도입



    
    
    /* 먼저, DETACH 객체 메시지 정의*/
    moveit_msgs::msg::AttachedCollisionObject detach_object;
    detach_object.object.id = "box";
    detach_object.link_name = "panda_hand";
    detach_object.object.operation = attached_object.object.REMOVE;
    

첨부된 객체나 충돌 객체가 없도록 diff 메시지의 해당 필드를 먼저 비우는 방법을 확인하세요.
    
    
    /* DETACH + ADD 작업 수행 */
    RCLCPP_INFO(LOGGER, "Detaching the object from the robot and returning it to the world.");
    planning_scene.robot_state.attached_collision_objects.clear();
    planning_scene.robot_state.attached_collision_objects.push_back(detach_object);
    planning_scene.robot_state.is_diff = true;
    planning_scene.world.collision_objects.clear();
    planning_scene.world.collision_objects.push_back(attached_object.object);
    planning_scene.is_diff = true;
    planning_scene_diff_publisher->publish(planning_scene);
    visual_tools.prompt("Press 'next' in the RvizVisualToolsGui window to continue the demo");
    

### 충돌 세계에서 객체 제거[](<planning_scene_ros_api_tutorial.md#remove-the-object-from-the-collision-world> "Link to this heading")

충돌 세계에서 객체를 제거하는 것은 이전에 정의한 remove 객체 메시지를 사용하는 것만 필요합니다. 또한, 첨부된 객체나 충돌 객체가 없도록 diff 메시지의 해당 필드를 먼저 비우는 방법도 유의하세요.
    
    
    RCLCPP_INFO(LOGGER, "Removing the object from the world.");
    planning_scene.robot_state.attached_collision_objects.clear();
    planning_scene.world.collision_objects.clear();
    planning_scene.world.collision_objects.push_back(remove_object);
    planning_scene_diff_publisher->publish(planning_scene);
    
