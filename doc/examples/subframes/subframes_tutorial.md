---
source: https://moveit.picknik.ai/main/doc/examples/subframes/subframes_tutorial.html
---

# Subframes[](<subframes_tutorial.md#subframes> "이 제목으로 링크")

서브프레임은 [CollisionObjects](<http://docs.ros.org/api/moveit_msgs/html/msg/CollisionObject.html>)에 정의된 프레임입니다. 이를 통해 장면에서 배치한 객체의 관심점을 정의할 수 있습니다. 예를 들어 병의 개구부, 스크류드라이버의 끝, 나사의 머리와 같은 지점을 지정할 수 있습니다. 서브프레임은 계획에 사용되며, 로봇 명령어를 작성하는 데에도 활용됩니다. 예를 들어 “_병을 집은 다음, 병의 개구부를 수도꼭지 아래쪽으로 이동시키기_” 또는 “_스크류드라이버를 집은 다음, 나사 머리 위에 놓기_”와 같은 명령을 수행할 수 있습니다.

로봇이 조작하는 객체에 초점을 맞춘 코드를 작성하는 것은 가독성을 높일 뿐만 아니라, 다양한 로봇 간에 더 견고하고 이식성을 높이기도 합니다. 이 튜토리얼에서는 충돌 객체에 서브프레임을 정의하고, 계획 씬에 게시하며, 이를 사용하여 동작을 계획하는 방법을 보여줍니다. 이를 통해 다음과 같은 작업을 수행할 수 있습니다:

[![../../../_images/subframes_tutorial_cylinder_demo.gif](../../../_images/subframes_tutorial_cylinder_demo.gif) ](<../../../_images/subframes_tutorial_cylinder_demo.gif>)

이 애니메이션에서 로봇은 실린더의 끝을 상자의 다양한 위치로 이동시킵니다.

## 데모 실행하기[](<subframes_tutorial.md#running-the-demo> "이 제목으로 링크")

[시작하기](<../../tutorials/getting_started/getting_started.md>)의 단계를 모두 완료한 후, 두 개의 터미널을 엽니다. 첫 번째 터미널에서 다음 명령을 실행하여 팬더를 로드하고, 모든 것이 완전히 로드될 때까지 기다립니다:
    
    
    roslaunch panda_moveit_config demo.launch
    

두 번째 터미널에서 튜토리얼을 실행합니다:
    
    
    rosrun moveit_tutorials subframes_tutorial
    

이 터미널에서는 1부터 12까지의 숫자를 입력하여 명령을 보내고, 로봇과 씬이 어떻게 반응하는지 확인할 수 있습니다.

## 코드 설명[](<subframes_tutorial.md#the-code> "이 제목으로 링크")

이 예제의 코드는 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/subframes>)에서 확인할 수 있습니다. moveit_tutorials GitHub 프로젝트에 있으며, 아래에서 자세히 설명됩니다.

코드는 계획 씬에 상자와 실린더를 생성하고, 실린더를 로봇에 부착한 후, 명령줄을 통해 동작 명령을 보낼 수 있도록 합니다. 또한 동작 명령을 보내고 객체를 게시하는 두 가지 편의 함수도 정의합니다.

### 서브프레임이 있는 두 개의 CollisionObject 정의[](<subframes_tutorial.md#defining-two-collisionobjects-with-subframes> "이 제목으로 링크")

이 헬퍼 함수는 두 개의 객체를 생성하고, 계획 씬에 게시합니다. 상자와 실린더가 그것입니다. 상자는 그리퍼 앞에 생성되고, 실린더는 그리퍼 끝에 생성됩니다. 마치 잡아 든 것처럼 말이죠.
    
    
    void spawnCollisionObjects(moveit::planning_interface::PlanningSceneInterface& planning_scene_interface)
    {
      double z_offset_box = .25;  // z-축은 그리퍼에서 멀어지는 방향을 가리킵니다
      double z_offset_cylinder = .1;
    

먼저, 일반적인 방식으로 [CollisionObject](<http://docs.ros.org/api/moveit_msgs/html/msg/CollisionObject.html>)를 정의하기 시작합니다.
    
    
    moveit_msgs::CollisionObject box;
    box.id = "box";
    box.header.frame_id = "panda_hand";
    box.primitives.resize(1);
    box.primitive_poses.resize(1);
    box.primitives[0].type = box.primitives[0].BOX;
    box.primitives[0].dimensions.resize(3);
    box.primitives[0].dimensions[0] = 0.05;
    box.primitives[0].dimensions[1] = 0.1;
    box.primitives[0].dimensions[2] = 0.02;
    box.primitive_poses[0].position.z = z_offset_box;
    

그런 다음, CollisionObject의 서브프레임을 정의합니다. 서브프레임은 객체를 구성하는 도형과 마찬가지로 `frame_id` 좌표계에서 정의됩니다. 각 서브프레임은 이름과 포즈로 구성됩니다. 이 튜토리얼에서는 서브프레임의 방향을 설정하여, 서브프레임의 z-축이 객체에서 멀어지는 방향을 가리키도록 합니다. 이는 엄격히 필요한 사항은 아니지만, 관례를 따르고 나중에 목표 포즈의 방향을 설정할 때 혼란을 피하기 위해 유용합니다.
    
    
    box.subframe_names.resize(5);
    box.subframe_poses.resize(5);
    
    box.subframe_names[0] = "bottom";
    box.subframe_poses[0].position.y = -.05;
    box.subframe_poses[0].position.z = 0.0 + z_offset_box;
    
    tf2::Quaternion orientation;
    orientation.setRPY(90.0 / 180.0 * M_PI, 0, 0);
    box.subframe_poses[0].orientation = tf2::toMsg(orientation);
    

마지막으로, 객체들을 계획 씬에 게시합니다. 이 튜토리얼에서는 상자와 실린더를 게시합니다.
    
    
      box.operation = moveit_msgs::CollisionObject::ADD;
      cylinder.operation = moveit_msgs::CollisionObject::ADD;
      planning_scene_interface.applyCollisionObjects({ box, cylinder });
    }
    

### 계획 요청 생성하기[](<subframes_tutorial.md#creating-the-planning-request> "이 제목으로 링크")

이 튜토리얼에서는 계획 요청을 생성하고 로봇을 이동시키는 작은 헬퍼 함수를 사용합니다.
    
    
    bool moveToCartPose(const geometry_msgs::PoseStamped& pose, moveit::planning_interface::MoveGroupInterface& group,
                        const std::string& end_effector_link)
    {
    

로봇에 부착된 객체의 서브프레임을 계획에 사용하려면, move_group의 엔드 이펙터를 해당 객체의 서브프레임으로 설정해야 합니다. 형식은 `object_name/subframe_name`이어야 하며, 이는 “_예시 1_” 줄에 표시되어 있습니다. 객체를 분리할 때는 엔드 이펙터 링크를 로봇 링크로 다시 설정하는 것을 잊지 마세요. 이때 서브프레임은 더 이상 로봇의 일부가 아니기 때문입니다!
    
    
    group.clearPoseTargets();
    group.setEndEffectorLink(end_effector_link);
    /*
    group.setEndEffectorLink("cylinder/tip");    // 예시 1
    group.setEndEffectorLink("panda_hand");      // 예시 2
    */
    group.setStartStateToCurrentState();
    group.setPoseTarget(pose);
    

나머지 계획 과정은 일반적인 방식과 동일합니다. 자연스럽게, `plan()`과 `execute()` 대신 `go()` 명령어도 사용할 수 있습니다.
    
    
      ROS_INFO_STREAM("Planning motion to pose:");
      ROS_INFO_STREAM(pose.pose.position.x << ", " << pose.pose.position.y << ", " << pose.pose.position.z);
      moveit::planning_interface::MoveGroupInterface::Plan myplan;
      if (group.plan(myplan) && group.execute(myplan))
        return true;
    
      ROS_WARN("Failed to perform motion.");
      return false;
    }
    

### 씬 준비하기[](<subframes_tutorial.md#preparing-the-scene> "이 제목으로 링크")

메인 함수에서 먼저 계획 씬에 객체들을 생성한 다음, 실린더를 로봇에 부착합니다. 실린더를 부착하면 Rviz에서 보라색으로 표시됩니다.
    
    
    spawnCollisionObjects(planning_scene_interface);
    moveit_msgs::AttachedCollisionObject att_coll_object;
    att_coll_object.object.id = "cylinder";
    att_coll_object.link_name = "panda_hand";
    att_coll_object.object.operation = att_coll_object.object.ADD;
    ROS_INFO_STREAM("Attaching cylinder to robot.");
    planning_scene_interface.applyAttachedCollisionObject(att_coll_object);
    

### 로봇 인터랙티브 테스트하기[](<subframes_tutorial.md#interactively-testing-the-robot> "이 제목으로 링크")

시뮬레이션과 상호작용하여 특정 명령에 대한 로봇의 반응을 확인할 수 있는 간단한 명령줄 인터페이스를 설정했습니다. 이를 통해 상자와 실린더를 제거하고 다시 생성하고 부착하거나, 새로운 계획 요청을 생성하는 동작을 실험해 볼 수 있습니다. 로봇을 새로운 위치로 이동시킨 후, 그 위치에 상자와 실린더를 다시 생성해 볼 수도 있습니다(이들은 손목에 상대적으로 생성됩니다). 또는 명령 7과 8을 사용하여 서로 다른 프레임을 공간상의 동일한 위치로 이동시켜 보는 것도 좋습니다.

명령 “2”는 실린더의 끝을 상자의 위쪽(상단의 애니메이션에서 오른쪽으로 보이는 부분)으로 이동시킵니다.
    
    
    else if (character_input == 2)
    {
      ROS_INFO_STREAM("Moving to top of box with cylinder tip");
      target_pose.header.frame_id = "box/top";
      target_orientation.setRPY(180.0 / 180.0 * M_PI, 0, 90.0 / 180.0 * M_PI);
      target_pose.pose.orientation = tf2::toMsg(target_orientation);
      target_pose.pose.position.z = 0.01;
      showFrames(target_pose, "cylinder/tip");
      moveToCartPose(target_pose, group, "cylinder/tip");
    }
    

### 방향 설정하기[](<subframes_tutorial.md#setting-the-orientation> "이 제목으로 링크")

대상 포즈는 박스 서브프레임에 상대적으로 주어집니다:
    
    
    target_pose.header.frame_id = "box/bottom";
    

방향은 실린더와 박스 서브프레임을 정렬하기 위해 RPY 각도로 결정됩니다:
    
    
    target_orientation.setRPY(0, 180.0 / 180.0 * M_PI, 90.0 / 180.0 * M_PI);
    target_pose.pose.orientation = tf2::toMsg(target_orientation);
    

박스와의 거리를 유지하기 위해 작은 오프셋을 사용합니다:
    
    
    target_pose.pose.position.z = 0.01;
    showFrames(target_pose, "cylinder/tip");
    moveToCartPose(target_pose, group, "cylinder/tip");
    

## 기술적 참고사항[](<subframes_tutorial.md#technical-notes> "이 제목으로 링크")

서브프레임은 TF에 알려져 있지 않기 때문에, MoveIt 계획 요청 외부에서는 사용할 수 없습니다. 서브프레임으로의 변환이 필요하다면, `PlanningScene`의 `CollisionRobot`에서 `getFrameTransform` 함수를 사용하여 얻을 수 있습니다. 이는 `Eigen::Isometry3d` 객체를 반환하며, 여기서 평행이동과 쿼터니언을 추출할 수 있습니다([여기](<https://eigen.tuxfamily.org/dox/group__TutorialGeometry.html>) 참조). 추출한 평행이동과 쿼터니언은 변환을 생성하고, 이를 `TFListener`에 등록하는 데 사용할 수 있습니다.

## 서브프레임 시각화하기[](<subframes_tutorial.md#visualizing-subframes> "이 제목으로 링크")

현재 서브프레임을 시각화하는 기능은 없지만, 이 기능을 구현하는 풀 리퀘스트는 언제든 환영합니다!

## 문제 해결[](<subframes_tutorial.md#troubleshooting> "이 제목으로 링크")

직접 생성하지 않은 오래된 moveit_config 패키지를 사용하는 경우, 서브프레임에 필요한 플래닝 어댑터가 구성되지 않았을 수 있으며, 서브프레임 링크를 찾을 수 없을 수 있습니다. 이 문제를 해결하려면, 자신의 moveit_config 패키지에서 `<robot_moveit_config>/launch` 폴더 내의 `ompl_planning_pipeline.launch` 파일을 엽니다. 팬더 로봇의 경우 이 파일을 참조할 수 있습니다: [이 파일](<https://github.com/moveit/panda_moveit_config/blob/melodic-devel/launch/ompl_planning_pipeline.launch.xml>). 이 실행 파일을 수정하고, `<arg name="planning_adapters">`가 언급된 라인을 찾은 후, `default_planning_request_adapters/FixStartStatePathConstraints` 뒤에 `default_planning_request_adapters/ResolveConstraintFrames`를 삽입하세요.
