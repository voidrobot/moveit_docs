---
source: https://moveit.picknik.ai/main/doc/examples/bullet_collision_checker/bullet_collision_checker.html
---

# Bullet을 사용한 충돌 검사[](<bullet_collision_checker.md#using-bullet-for-collision-checking> "이 heading으로 링크")

[![../../../_images/bullet_collision_visualized.png](../../../_images/bullet_collision_visualized.png) ](<../../../_images/bullet_collision_visualized.png>)

유연한 충돌 라이브러리(FCL) 외에도 [Bullet Collision Detection](<https://pybullet.org/wordpress/>)이 충돌 검사기로 제공됩니다. 이 튜토리얼은 [시각화된 충돌 보기](../visualizing_collisions/visualizing_collisions_tutorial.md) 튜토리얼을 기반으로 충돌을 보여줍니다.

또한 연속 충돌 감지(CCD)가 가능하며 Bullet을 사용해 시연됩니다.

## 시작하기[](<bullet_collision_checker.md#getting-started> "이 heading으로 링크")

이미 수행하지 않았다면 [시작하기](../../tutorials/getting_started/getting_started.md)의 단계를 완료했는지 확인하세요.

## 코드 실행[](<bullet_collision_checker.md#running-the-code> "이 heading으로 링크")

다음 명령을 실행하여 moveit_tutorials에서 직접 코드를 실행합니다:
    
    
    roslaunch moveit_tutorials bullet_collision_checker_tutorial.launch
    

이제 팬더 로봇과 상자 모두 인터랙티브 마커가 있는 것을 볼 수 있습니다. 이 마커를 드래그하여 이동할 수 있습니다. FCL과 달리 Bullet은 형태의 모든 개별 접촉점을 계산하지 않고 가장 깊은 관통점만 계산한다는 점에 유의하세요.

![../../../_images/fcl_vs_bullet_markers.png](../../../_images/fcl_vs_bullet_markers.png)

왼쪽: FCL 충돌 결과. 오른쪽: Bullet 충돌 결과.

현재 버전의 Bullet을 충돌 감지기로 구현한 것은 내부 충돌 관리자가 가변 멤버이므로 스레드 안전하지 않다는 점에 유의하세요.

### 연속 충돌 감지[](<bullet_collision_checker.md#continuous-collision-detection> "이 heading으로 링크")

또한 Bullet은 연속 충돌 기능을 제공합니다. 즉, 두 개의 이산 로봇 상태 사이의 환경 전환 중에 충돌이 발생하지 않음을 보장할 수 있습니다. CCD 시연을 보려면 RViz 하단 왼쪽에 있는 `moveit_visual_tools` 패널의 `다음` 버튼을 클릭하세요. 인터랙티브 로봇이 사라지고 로봇이 상자 바로 뒤에 있는 상태로 나타납니다. 다시 `다음`을 누르면 로봇이 상자 바로 앞에 있는 구성으로 점프합니다. 두 상태 모두에서 충돌이 감지되지 않음(터미널 출력 참조)을 확인할 수 있습니다.

![../../../_images/bullet_CCD_discrete.png](../../../_images/bullet_CCD_discrete.png)

왼쪽: 구성 1에서의 로봇. 오른쪽: 구성 2에서의 로봇.

다음 `다음`을 누르면 두 개의 이산 자세 사이에 캐스트된 로봇 모델을 사용하여 CCD가 수행됩니다. 충돌이 보고됨(터미널 출력에서 세부 정보 참조).

[![../../../_images/bullet_CCD_both_states.png](../../../_images/bullet_CCD_both_states.png) ](<../../../_images/bullet_CCD_both_states.png>)

`다음`을 한 번 더 누르면 튜토리얼이 종료됩니다.

## 관련 코드[](<bullet_collision_checker.md#relevant-code> "이 heading으로 링크")

전체 코드는 moveit_tutorials GitHub 프로젝트에서 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/bullet_collision_checker>)에서 확인할 수 있습니다. 이 데모가 어떻게 작동하는지 이해하는 데 필요한 많은 정보는 Bullet에 초점을 맞춘 이 튜토리얼을 위해 생략되었습니다. 충돌 시각화에 대한 코드 설명은 [시각화된 충돌 보기](../visualizing_collisions/visualizing_collisions_tutorial.md)를 참조하세요.

코드는 인터랙티브 로봇과 새로운 계획 장면을 생성하는 것으로 시작됩니다.
    
    
    InteractiveRobot interactive_robot("robot_description", "bullet_collision_tutorial/interactive_robot_state");
    g_planning_scene = std::make_unique<planning_scene::PlanningScene>(interactive_robot.robotModel());
    

### 충돌 감지기를 Bullet으로 변경[](<bullet_collision_checker.md#changing-the-collision-detector-to-bullet> "이 heading으로 링크")

활성 충돌 감지기는 계획 장치를 사용하여 Bullet용 특정 충돌 감지기 할당자로 설정됩니다.
    
    
    g_planning_scene->setActiveCollisionDetector(collision_detection::CollisionDetectorAllocatorBullet::create());
    

인터랙티브 `interactive_robot`에 대한 이해는 [시각화된 충돌 보기](../visualizing_collisions/visualizing_collisions_tutorial.md)를 참조하세요.

### 연속 충돌 검사 실행[](<bullet_collision_checker.md#running-continuous-collision-checks> "이 heading으로 링크")

CCD 시연을 위해 팬더 로봇이 다시 로드되고それと 함께 새로운 계획 장면이 생성됩니다. Bullet이 다시 활성 충돌 감지기로 설정됩니다.
    
    
    robot_model::RobotModelPtr robot_model = moveit::core::loadTestingRobotModel("panda");
    auto planning_scene = std::make_shared<planning_scene::PlanningScene>(robot_model);
    planning_scene->setActiveCollisionDetector(collision_detection::CollisionDetectorAllocatorBullet::create());
    

상자가 추가되고 로봇이 해당 위치로 이동됩니다.
    
    
    Eigen::Isometry3d box_pose{ Eigen::Isometry3d::Identity() };
    box_pose.translation().x() = 0.43;
    box_pose.translation().y() = 0;
    box_pose.translation().z() = 0.55;
    
    auto box = std::make_shared<shapes::Box>(BOX_SIZE, BOX_SIZE, BOX_SIZE);
    planning_scene->getWorldNonConst()->addToObject("box", box, box_pose);
    
    robot_state::RobotState& state = planning_scene->getCurrentStateNonConst();
    state.setToDefaultValues();
    
    double joint2 = -0.785;
    double joint4 = -2.356;
    double joint6 = 1.571;
    double joint7 = 0.785;
    state.setJointPositions("panda_joint2", &joint2);
    state.setJointPositions("panda_joint4", &joint4);
    state.setJointPositions("panda_joint6", &joint6);
    state.setJointPositions("panda_joint7", &joint7);
    state.update();
    
    robot_state::RobotState state_before(state);
    

마지막으로 충돌 검사가 수행되고 결과가 터미널에 출력됩니다.
    
    
    collision_detection::CollisionResult res;
    collision_detection::CollisionRequest req;
    req.contacts = true;
    planning_scene->checkCollision(req, res);
    ROS_INFO_STREAM_NAMED("bullet_tutorial", (res.collision ? "In collision." : "Not in collision."));
    

이 코드는 두 번째 로봇 구성에 대해서도 반복됩니다. CCD 검사를 위해 두 로봇 상태를 동시에 표시합니다.
    
    
    moveit_msgs::DisplayRobotState msg_state_before;
    robot_state::robotStateToRobotStateMsg(state_before, msg_state_before.state);
    robot_state_publisher_2.publish(msg_state_before);
    

이제 두 가지 다른 로봇 상태를 사용하여 연속 충돌 검사를 수행할 수 있습니다. 계획 장면에는 아직 CCD를 직접 수행하는 함수가 없으므로 충돌 환경을 접근하여 검사를 수행해야 합니다.
    
    
    res.clear();
    planning_scene->getCollisionEnv()->checkRobotCollision(req, res, state, state_before);
    ROS_INFO_STREAM_NAMED("bullet_tutorial", (res.collision ? "In collision." : "Not in collision."));
    

터미널 출력에 “In collision.”이 표시된다는 점에 유의하세요.

## 런치 파일[](<bullet_collision_checker.md#launch-file> "이 heading으로 링크")

전체 런치 파일은 GitHub에서 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/bullet_collision_checker>)에서 확인할 수 있습니다. 이 튜토리얼의 모든 코드는 `moveit_tutorials` 패키지에서 컴파일 및 실행할 수 있습니다.
