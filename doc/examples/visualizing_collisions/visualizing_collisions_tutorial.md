---
source: https://moveit.picknik.ai/main/doc/examples/visualizing_collisions/visualizing_collisions_tutorial.html
---

# 충돌 시각화[](<visualizing_collisions_tutorial.md#visualizing-collisions> "이 제목으로 링크")

[![../../../_images/collisions.png](../../../_images/collisions.png) ](<../../../_images/collisions.png>)

이 섹션에서는 RViz에서 로봇의 팔을 이동하고 상호작용하면서 로봇 자체와 로봇, 세계 사이의 충돌 접촉 지점을 시각화할 수 있는 C++ 예제 코드를 안내합니다.

## 시작하기[](<visualizing_collisions_tutorial.md#getting-started> "이 제목으로 링크")

아직 하지 않았다면 [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 코드 실행[](<visualizing_collisions_tutorial.md#running-the-code> "이 제목으로 링크")

moveit_tutorials에서 직접 코드를 실행하기 위해 실행 파일 실행:
    
    
    roslaunch moveit_tutorials visualizing_collisions_tutorial.launch
    

이제 2개의 상호작용 마커가 있는 팬더 로봇을 볼 수 있으며, 이 마커를 마우스로 드래그할 수 있습니다.

[![../../../_images/visualizing_collisions_tutorial_screen.png](../../../_images/visualizing_collisions_tutorial_screen.png) ](<../../../_images/visualizing_collisions_tutorial_screen.png>)

## 클래스[](<visualizing_collisions_tutorial.md#classes> "이 제목으로 링크")

이 튜토리얼의 코드는 주로 `InteractiveRobot` 클래스에 있으며, 아래에서 이 클래스를 안내할 예정입니다. `InteractiveRobot` 클래스는 `RobotModel`, `RobotState`, 그리고 '세계'에 대한 정보(이 경우 '세계'는 단일 노란색 큐브)를 유지합니다.

`InteractiveRobot` 클래스는 상호작용 마커를 유지하는 `IMarker` 클래스를 사용합니다. 이 튜토리얼에서는 `IMarker` 클래스의 구현([imarker.cpp](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/interactivity/src/imarker.cpp>))을 다루지 않지만, 대부분의 코드는 [basic_controls](<http://wiki.ros.org/rviz/Tutorials/Interactive%20Markers:%20Getting%20Started#basic_controls>) 튜토리얼에서 복사되었으며, 인터랙티브 마커에 대해 더 알고 싶다면そこで詳しく読むことができます.

## 상호작용[](<visualizing_collisions_tutorial.md#interacting> "이 제목으로 링크")

RViz에서 빨간색/녹색/파란색 인터랙티브 마커 화살표 두 세트를 볼 수 있습니다. 이 마커를 마우스로 드래그하여 움직입니다. 오른쪽 팔을 움직여 왼쪽 팔과 접촉하도록 하세요. 접촉 지점을 표시하는 자홍색 구슬이 보일 것입니다. 자홍색 구슬이 보이지 않는다면 위에 설명한 대로 `interactive_robot_marray` 주제의 MarkerArray 표시를 추가했는지 확인하세요. 또한 로봇이 투명하고 구슬이 보이도록 RobotAlpha를 0.3(또는 1보다 작은 다른 값)으로 설정했는지 확인하세요. 오른쪽 팔을 움직여 노란색 큐브와 접촉하도록 하세요(노란색 큐브도 움직일 수 있습니다). 접촉 지점을 표시하는 자홍색 구슬이 보일 것입니다.

## 관련 코드[](<visualizing_collisions_tutorial.md#relevant-code> "이 제목으로 링크")

전체 코드는 moveit_tutorials GitHub 프로젝트에서 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/visualizing_collisions>)에서 확인할 수 있습니다. 사용된 라이브러리는 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/interactivity>)에서 찾을 수 있습니다. 이 데모의 작동 방식을 이해하는 데 필요한 많은 정보는 충돌 접촉에 초점을 맞추기 위해 이 튜토리얼에서 생략되었습니다. 이 데모를 완전히 이해하려면 소스 코드를 읽어보는 것이 강력히 권장됩니다.

### 계획 장면 및 마커 초기화[](<visualizing_collisions_tutorial.md#initializing-the-planning-scene-and-markers> "이 제목으로 링크")

이 튜토리얼에서는 로봇 모델과 큐브, 인터랙티브 마커를 결합한 래퍼인 [InteractiveRobot](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/interactivity/src/interactive_robot.cpp>) 객체를 사용합니다. 또한 충돌 검사를 위해 PlanningScene을 생성합니다. 아직 [플anning 장면 튜토리얼](<../planning_scene/planning_scene_tutorial.md>)을 보지 않았다면 먼저 이를 완료하세요.
    
    
    InteractiveRobot robot;
    g_planning_scene = new planning_scene::PlanningScene(robot.robotModel());
    

PlanningScene에 기하학적 도형 추가
    
    
    Eigen::Isometry3d world_cube_pose;
    double world_cube_size;
    robot.getWorldGeometry(world_cube_pose, world_cube_size);
    g_world_cube_shape.reset(new shapes::Box(world_cube_size, world_cube_size, world_cube_size));
    g_planning_scene->getWorldNonConst()->addToObject("world_cube", g_world_cube_shape, world_cube_pose);
    

### 충돌 요청[](<visualizing_collisions_tutorial.md#collision-requests> "이 제목으로 링크")

판다 로봇에 대한 충돌 요청을 생성합니다.
    
    
    collision_detection::CollisionRequest c_req;
    collision_detection::CollisionResult c_res;
    c_req.group_name = robot.getGroupName();
    c_req.contacts = true;
    c_req.max_contacts = 100;
    c_req.max_contacts_per_pair = 5;
    c_req.verbose = false;
    

### 충돌 확인[](<visualizing_collisions_tutorial.md#checking-for-collisions> "이 제목으로 링크")

로봇自身과 세계 사이의 충돌을 확인합니다.
    
    
    g_planning_scene->checkCollision(c_req, c_res, *robot.robotState());
    

### 충돌 접촉 지점 시각화[](<visualizing_collisions_tutorial.md#displaying-collision-contact-points> "이 제목으로 링크")

충돌이 발생하면 접촉 지점을 가져와 마커로 표시합니다. **getCollisionMarkersFromContacts()** 헬퍼 함수는 충돌 접촉 지점을 MarkerArray 메시지에 추가합니다. 접촉 지점을 표시하는 것 외의 다른 용도로 사용하려면 **c_res.contacts**를 반복하여 접촉 지점의 std::map을 확인할 수 있습니다. [collision_tools.cpp](<https://github.com/moveit/moveit/blob/noetic-devel/moveit_core/collision_detection/src/collision_tools.cpp>)의 getCollisionMarkersFromContacts() 구현을 참조하세요.
    
    
    if (c_res.collision)
    {
      ROS_INFO("COLLIDING contact_point_count=%d", (int)c_res.contact_count);
      if (c_res.contact_count > 0)
      {
        std_msgs::ColorRGBA color;
        color.r = 1.0;
        color.g = 0.0;
        color.b = 1.0;
        color.a = 0.5;
        visualization_msgs::MarkerArray markers;
    
        /* Get the contact points and display them as markers */
        collision_detection::getCollisionMarkersFromContacts(markers, "panda_link0", c_res.contacts, color,
                                                             ros::Duration(),  // remain until deleted
                                                             0.01);            // radius
        publishMarkers(markers);
      }
    }
    

## 실행 파일[](<visualizing_collisions_tutorial.md#launch-file> "이 제목으로 링크")

전체 실행 파일은 GitHub에서 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/visualizing_collisions>)에 있습니다. 이 튜토리얼의 모든 코드는 moveit_tutorials 패키지에서 컴파일하고 실행할 수 있습니다.
