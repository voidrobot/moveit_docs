---
source: https://moveit.picknik.ai/main/doc/tutorials/planning_around_objects/planning_around_objects.html
---

# 객체 주변 계획 수립하기[](<planning_around_objects.md#planning-around-objects> "이 heading으로 링크")  
  
이 튜토리얼에서는 계획 장면에 객체를 삽입하고 그 주변에서 계획 수립하는 방법을 배우게 됩니다.

## 사전 조건[](<planning_around_objects.md#prerequisites> "이 heading으로 링크")

아직 수행하지 않았다면, [RViz에서 시각화하기](../visualizing_in_rviz/visualizing_in_rviz.md)의 단계를 완료했는지 확인하세요. 이 프로젝트는 이전 튜토리얼이 끝난 상태에서 `hello_moveit` 프로젝트로 시작한다고 가정합니다. 튜토리얼만 실행하고 싶다면, [Docker 가이드](../../../../how_to_guides/how_to_setup_docker_containers_in_ubuntu.md)를 따라 완성된 튜토리얼이 포함된 컨테이너를 시작할 수 있습니다.

## 단계[](<planning_around_objects.md#steps> "이 heading으로 링크")

### 1 계획 장면 인터페이스 포함 추가하기[](<planning_around_objects.md#add-include-for-planning-scene-interface> "이 heading으로 링크")

소스 파일의 상단에 다음을 포함 목록에 추가합니다:
    
    
    #include <moveit/planning_scene_interface/planning_scene_interface.hpp>
    

### 2 대상 자세 변경하기[](<planning_around_objects.md#change-the-target-pose> "이 heading으로 링크")

먼저, 로봇이 다른 위치로 계획 수립하도록 목표 자세를 다음 변경 사항으로 업데이트합니다:
    
    
    // 업데이트된 값으로 목표 자세 설정 !!!
    auto const target_pose = [] {
      geometry_msgs::msg::Pose msg;
      msg.orientation.y = 0.8;
      msg.orientation.w = 0.6;
      msg.position.x = 0.1;
      msg.position.y = 0.4;
      msg.position.z = 0.4;
      return msg;
    }();
    move_group_interface.setPoseTarget(target_pose);
    

### 3 충돌 객체 생성하기[](<planning_around_objects.md#create-a-collision-object> "이 heading으로 링크")

다음 코드 블록에서 충돌 객체를 생성합니다. 먼저 이 객체가 로봇의 좌표 프레임에 배치된다는 점에 주목하세요. 만약 우리가 장면에서 장애물의 위치를 보고하는 인식 시스템이 있었다면, 이 시스템이 구축할 메시지는 이런 형태일 것입니다. 다만 이는 예시일 뿐이므로, 우리는 이를 수동으로 생성하고 있습니다. 이 코드 블록의 끝에서 주목할 점은 이 메시지에 대한 작업을 `ADD`로 설정한다는 것입니다.これによりオブジェクトが衝突シーンに追加されます。前のステップで目標姿勢を設定したコードブロックと、計画を作成するコードブロックの間にこのコードブロックを配置してください。
    
    
    // 로봇이 피해야 할 충돌 객체 생성
    auto const collision_object = [frame_id =
                                     move_group_interface.getPlanningFrame()] {
      moveit_msgs::msg::CollisionObject collision_object;
      collision_object.header.frame_id = frame_id;
      collision_object.id = "box1";
      shape_msgs::msg::SolidPrimitive primitive;
    
      // 미터 단위로 박스의 크기 정의
      primitive.type = primitive.BOX;
      primitive.dimensions.resize(3);
      primitive.dimensions[primitive.BOX_X] = 0.5;
      primitive.dimensions[primitive.BOX_Y] = 0.1;
      primitive.dimensions[primitive.BOX_Z] = 0.5;
    
      // 박스의 postura 정의 (frame_id 기준)
      geometry_msgs::msg::Pose box_pose;
      box_pose.orientation.w = 1.0;  // 쿼터니언의 x, y, z 구성 요소를 생략할 수 있음 (초기값이 0이므로)
      box_pose.position.x = 0.2;
      box_pose.position.y = 0.2;
      box_pose.position.z = 0.25;
    
      collision_object.primitives.push_back(primitive);
      collision_object.primitive_poses.push_back(box_pose);
      collision_object.operation = collision_object.ADD;
    
      return collision_object;
    }();
    

### 4 계획 장면에 객체 추가하기[](<planning_around_objects.md#add-the-object-to-the-planning-scene> "이 heading으로 링크")

마지막으로, 이 객체를 충돌 장면에 추가해야 합니다. 이를 위해 `PlanningSceneInterface` 객체를 사용합니다. 이 객체는 ROS 인터페이스를 통해 `MoveGroup`에 계획 장면의 변경을 전달합니다. 이 코드 블록은 충돌 객체를 생성한 코드 블록 바로 뒤에 와야 합니다.
    
    
    // 충돌 객체를 장면에 추가
    moveit::planning_interface::PlanningSceneInterface planning_scene_interface;
    planning_scene_interface.applyCollisionObject(collision_object);
    

### 5 프로그램 실행 및 변화 관찰하기[](<planning_around_objects.md#run-the-program-and-observe-the-change> "이 heading으로 링크")

지난 튜토리얼과 마찬가지로, `demo.launch.py` 스크립트를 사용하여 RViz를 시작하고 우리 프로그램을 실행합니다. Docker 튜토리얼 컨테이너를 사용하는 경우, 다음 명령을 지정하여 RvizVisualToolsGui 패널이 già 추가된 다른 RViz 구성을 사용할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials demo.launch.py rviz_config:=kinova_hello_moveit.rviz
    

![../../../_images/planning_around_object.png](../../../_images/planning_around_object.png)

## 요약[](<planning_around_objects.md#summary> "이 heading으로 링크")

  * 당신은 MoveIt을 사용해 작성한 프로그램을 확장하여 장면 내의 객체 주변에서 계획 수립하도록 했습니다.

  * [여기에서 전체 hello_moveit.cpp 소스 복사본 보기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/tutorials/planning_around_objects/hello_moveit.cpp>).




## 추가 학습 자료[](<planning_around_objects.md#further-reading> "이 heading으로 링크")

  * [충돌 및 제약 조건 검사를 위한 계획 장면 사용 예시](../../../../examples/planning_scene/planning_scene_tutorial.md).

  * [계획 장면 ROS API 사용 예시](../../../../examples/planning_scene_ros_api/planning_scene_ros_api_tutorial.md>).

  * [충돌 객체 시각화 예시](../../../../examples/visualizing_collisions/visualizing_collisions_tutorial.md>).

  * [객체를 사용한 계획 수립에 하위 프레임 사용 예시](../../../../examples/subframes/subframes_tutorial.md>).




## 다음 단계[](<planning_around_objects.md#next-step> "이 heading으로 링크")

다음 튜토리얼 [MoveIt Task Constructor를 사용한 Pick and Place](../pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.md)에서, 더 어려운 움직임 계획을 해결하기 위해 설계된 상위 계층 도구를 소개합니다. 이 다음 튜토리얼에서는 객체를 집고 placing하는 프로그램을 만들게 됩니다.
