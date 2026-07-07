---
source: https://moveit.picknik.ai/main/doc/examples/pick_place/pick_place_tutorial.html
---

# Pick and Place[](<pick_place_tutorial.md#pick-and-place> "Link to this heading")

**NOTE:** 이 튜토리얼에서 사용되는 기능은 더 이상 사용되지 않습니다. 피크 앤드 플레이스 작업을 수행하려면 MoveIt Task Constructor(MTC)를 사용해야 합니다([MoveIt Task Constructor를 사용한 피크 앤드 플레이스](<../../tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.md>)).

MoveIt에서 그립 동작은 MoveGroup 인터페이스를 사용하여 수행됩니다. 객체를 잡기 위해 `moveit_msgs::Grasp` 메시지를 생성해야 하며, 이를 통해 그립 동작과 관련된 다양한 포즈와 자세를 정의할 수 있습니다. 다음 비디오를 시청하여 이 튜토리얼의 출력을 확인해 보세요:

## 시작하기[](<pick_place_tutorial.md#getting-started> "Link to this heading")

아직 하지 않았다면 [시작하기](<../../tutorials/getting_started/getting_started.md>)의 단계를 모두 완료했는지 확인하세요.

## 데모 실행하기[](<pick_place_tutorial.md#running-the-demo> "Link to this heading")

두 개의 터미널을 엽니다. 첫 번째 터미널에서 RViz를 시작하고 모든 것이 로드될 때까지 기다립니다:
    
    
    roslaunch panda_moveit_config demo.launch
    

두 번째 터미널에서 피크 앤드 플레이스 튜토리얼을 실행합니다:
    
    
    rosrun moveit_tutorials pick_place_tutorial
    

이 튜토리얼 시작 부분의 비디오와 유사한 화면을 보게 될 것입니다.

## `moveit_msgs::Grasp` 이해하기[](<pick_place_tutorial.md#understanding-moveit-msgs-grasp> "Link to this heading")

자세한 문서는 [moveit_msgs/Grasp.msg.](<http://docs.ros.org/noetic/api/moveit_msgs/html/msg/Grasp.html>)를 참고하세요.

메시지의 관련 필드는 다음과 같습니다:-

  * `trajectory_msgs/JointTrajectory pre_grasp_posture` \- 그립 전에 엔드 이펙터 그룹의 관절 경로를 정의합니다.

  * `trajectory_msgs/JointTrajectory grasp_posture` \- 객체를 잡을 때 엔드 이펙터 그룹의 관절 경로를 정의합니다.

  * `geometry_msgs/PoseStamped grasp_pose` \- 엔드 이펙터가 그립을 시도해야 하는 포즈입니다.

  * `moveit_msgs/GripperTranslation pre_grasp_approach` \- 객체에 접근하는 방향과 이동 거리를 정의하는 데 사용됩니다.

  * `moveit_msgs/GripperTranslation post_grasp_retreat` \- 객체를 잡은 후 이동할 방향과 이동 거리를 정의하는 데 사용됩니다.

  * `moveit_msgs/GripperTranslation post_place_retreat` \- 객체를 특정 위치에 배치한 후 이동할 방향과 이동 거리를 정의하는 데 사용됩니다.




## 전체 코드[](<pick_place_tutorial.md#the-entire-code> "Link to this heading")

전체 코드는 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/pick_place>)에서 moveit_tutorials GitHub 프로젝트에서 확인할 수 있습니다.

### 환경 생성하기[](<pick_place_tutorial.md#creating-environment> "Link to this heading")

3개의 충돌 객체를 저장할 벡터를 생성합니다.
    
    
    std::vector<moveit_msgs::CollisionObject> collision_objects;
    collision_objects.resize(3);
    

큐브가 처음 위치할 첫 번째 테이블을 추가합니다.
    
    
    collision_objects[0].id = "table1";
    collision_objects[0].header.frame_id = "panda_link0";
    
    /* 프리미티브와 그 차원을 정의합니다. */
    collision_objects[0].primitives.resize(1);
    collision_objects[0].primitives[0].type = collision_objects[0].primitives[0].BOX;
    collision_objects[0].primitives[0].dimensions.resize(3);
    collision_objects[0].primitives[0].dimensions[0] = 0.2;
    collision_objects[0].primitives[0].dimensions[1] = 0.4;
    collision_objects[0].primitives[0].dimensions[2] = 0.4;
    
    /* 테이블의 포즈를 정의합니다. */
    collision_objects[0].primitive_poses.resize(1);
    collision_objects[0].primitive_poses[0].position.x = 0.5;
    collision_objects[0].primitive_poses[0].position.y = 0;
    collision_objects[0].primitive_poses[0].position.z = 0.2;
    collision_objects[0].primitive_poses[0].orientation.w = 1.0;
    

큐브를 놓을 두 번째 테이블을 추가합니다.
    
    
    collision_objects[1].id = "table2";
    collision_objects[1].header.frame_id = "panda_link0";
    
    /* 프리미티브와 그 차원을 정의합니다. */
    collision_objects[1].primitives.resize(1);
    collision_objects[1].primitives[0].type = collision_objects[1].primitives[0].BOX;
    collision_objects[1].primitives[0].dimensions.resize(3);
    collision_objects[1].primitives[0].dimensions[0] = 0.4;
    collision_objects[1].primitives[0].dimensions[1] = 0.2;
    collision_objects[1].primitives[0].dimensions[2] = 0.4;
    
    /* 테이블의 포즈를 정의합니다. */
    collision_objects[1].primitive_poses.resize(1);
    collision_objects[1].primitive_poses[0].position.x = 0;
    collision_objects[1].primitive_poses[0].position.y = 0.5;
    collision_objects[1].primitive_poses[0].position.z = 0.2;
    collision_objects[1].primitive_poses[0].orientation.w = 1.0;
    

조작할 객체를 정의합니다.
    
    
    collision_objects[2].header.frame_id = "panda_link0";
    collision_objects[2].id = "object";
    
    /* 프리미티브와 그 차원을 정의합니다. */
    collision_objects[2].primitives.resize(1);
    collision_objects[2].primitives[0].type = collision_objects[1].primitives[0].BOX;
    collision_objects[2].primitives[0].dimensions.resize(3);
    collision_objects[2].primitives[0].dimensions[0] = 0.02;
    collision_objects[2].primitives[0].dimensions[1] = 0.02;
    collision_objects[2].primitives[0].dimensions[2] = 0.2;
    
    /* 객체의 포즈를 정의합니다. */
    collision_objects[2].primitive_poses.resize(1);
    collision_objects[2].primitive_poses[0].position.x = 0.5;
    collision_objects[2].primitive_poses[0].position.y = 0;
    collision_objects[2].primitive_poses[0].position.z = 0.5;
    collision_objects[2].primitive_poses[0].orientation.w = 1.0;
    

### 피크 파이프라인[](<pick_place_tutorial.md#pick-pipeline> "Link to this heading")

시도할 그립 벡터를 생성합니다. 현재 단일 그립만 생성 중입니다. 이는 그립 생성기를 사용하여 여러 그립을 생성하고 테스트할 때 유용합니다.
    
    
    std::vector<moveit_msgs::Grasp> grasps;
    grasps.resize(1);
    

#### 그립 포즈 설정하기[](<pick_place_tutorial.md#setting-grasp-pose> "Link to this heading")

이것은 panda_link8의 포즈입니다.   
그립 포즈를 설정할 때, 조작기의 마지막 링크인 **panda_link8**의 포즈로 설정해야 한다는 점을 확인하세요. **panda_link8**에서 엔드 이펙터의 손바닥까지의 변환을 보상해야 합니다.
    
    
    grasps[0].grasp_pose.header.frame_id = "panda_link0";
    tf2::Quaternion orientation;
    orientation.setRPY(-M_PI / 2, -M_PI / 4, -M_PI / 2);
    grasps[0].grasp_pose.pose.orientation = tf2::toMsg(orientation);
    grasps[0].grasp_pose.pose.position.x = 0.415;
    grasps[0].grasp_pose.pose.position.y = 0;
    grasps[0].grasp_pose.pose.position.z = 0.5;
    

#### 프리-그립 접근 설정하기[](<pick_place_tutorial.md#setting-pre-grasp-approach> "Link to this heading")
    
    
    /* frame_id에 상대적으로 정의됨 */
    grasps[0].pre_grasp_approach.direction.header.frame_id = "panda_link0";
    /* 방향은 양의 x 축으로 설정됨 */
    grasps[0].pre_grasp_approach.direction.vector.x = 1.0;
    grasps[0].pre_grasp_approach.min_distance = 0.095;
    grasps[0].pre_grasp_approach.desired_distance = 0.115;
    

#### 포스트-그립 후퇴 설정하기[](<pick_place_tutorial.md#setting-post-grasp-retreat> "Link to this heading")
    
    
    /* frame_id에 상대적으로 정의됨 */
    grasps[0].post_grasp_retreat.direction.header.frame_id = "panda_link0";
    /* 방향은 양의 z 축으로 설정됨 */
    grasps[0].post_grasp_retreat.direction.vector.z = 1.0;
    grasps[0].post_grasp_retreat.min_distance = 0.1;
    grasps[0].post_grasp_retreat.desired_distance = 0.25;
    

#### 그립 전 엔드 이펙터 자세 설정하기[](<pick_place_tutorial.md#setting-posture-of-eef-before-grasp> "Link to this heading")
    
    
    openGripper(grasps[0].pre_grasp_posture);
    

##### openGripper 함수[](<pick_place_tutorial.md#opengripper-function> "Link to this heading")
    
    
    /* 팬더 로봇의 두 손가락 관절을 모두 추가합니다. */
    posture.joint_names.resize(2);
    posture.joint_names[0] = "panda_finger_joint1";
    posture.joint_names[1] = "panda_finger_joint2";
    
    /* 객체가 들어갈 수 있도록 충분히 넓게 열고 설정합니다. */
    posture.points.resize(1);
    posture.points[0].positions.resize(2);
    posture.points[0].positions[0] = 0.04;
    posture.points[0].positions[1] = 0.04;
    posture.points[0].time_from_start = ros::Duration(0.5);
    

#### 그립 중 엔드 이펙터 자세 설정하기[](<pick_place_tutorial.md#setting-posture-of-eef-during-grasp> "Link to this heading")
    
    
    closedGripper(grasps[0].grasp_posture);
    

##### closedGripper 함수[](<pick_place_tutorial.md#closedgripper-function> "Link to this heading")
    
    
    /* 팬더 로봇의 두 손가락 관절을 모두 추가합니다. */
    posture.joint_names.resize(2);
    posture.joint_names[0] = "panda_finger_joint1";
    posture.joint_names[1] = "panda_finger_joint2";
    
    /* 닫히도록 설정합니다. */
    posture.points.resize(1);
    posture.points[0].positions.resize(2);
    posture.points[0].positions[0] = 0.00;
    posture.points[0].positions[1] = 0.00;
    posture.points[0].time_from_start = ros::Duration(0.5);
    

지원 표면을 table1로 설정합니다.
    
    
    move_group.setSupportSurfaceName("table1");
    

주어진 그립을 사용하여 객체를 집기 위해 pick을 호출합니다.
    
    
    move_group.pick("object", grasps);
    

### 플레이스 파이프라인[](<pick_place_tutorial.md#place-pipeline> "Link to this heading")

TODO(@ridhwanluthra) - place 함수를 호출하면 "모든 공급된 플레이스 위치가 실패했습니다. 마지막 위치를 자세히 설명하는 모드로 재시도합니다."라는 메시지가 나타날 수 있습니다. 이는 알려진 문제입니다.   
  
이상적으로는 시도할 플레이스 위치 벡터를 생성해야 하지만 이 예제에서는 단일 플레이스 위치만 생성합니다.
    
    
    std::vector<moveit_msgs::PlaceLocation> place_location;
    place_location.resize(1);
    

#### 플레이스 위치 포즈 설정하기[](<pick_place_tutorial.md#setting-place-location-pose> "Link to this heading")
    
    
    place_location[0].place_pose.header.frame_id = "panda_link0";
    tf2::Quaternion orientation;
    orientation.setRPY(0, 0, M_PI / 2);
    place_location[0].place_pose.pose.orientation = tf2::toMsg(orientation);
    
    /* 플레이스 위치의 경우, 객체의 중심 정확한 위치로 값을 설정합니다. */
    place_location[0].place_pose.pose.position.x = 0;
    place_location[0].place_pose.pose.position.y = 0.5;
    place_location[0].place_pose.pose.position.z = 0.5;
    

#### 프리-플레이스 접근 설정하기[](<pick_place_tutorial.md#setting-pre-place-approach> "Link to this heading")
    
    
    /* frame_id에 상대적으로 정의됨 */
    place_location[0].pre_place_approach.direction.header.frame_id = "panda_link0";
    /* 방향은 음의 z 축으로 설정됨 */
    place_location[0].pre_place_approach.direction.vector.z = -1.0;
    place_location[0].pre_place_approach.min_distance = 0.095;
    place_location[0].pre_place_approach.desired_distance = 0.115;
    

#### 포스트-플레이스 후퇴 설정하기[](<pick_place_tutorial.md#setting-post-place-retreat> "Link to this heading")
    
    
    /* frame_id에 상대적으로 정의됨 */
    place_location[0].post_place_retreat.direction.header.frame_id = "panda_link0";
    /* 방향은 음의 y 축으로 설정됨 */
    place_location[0].post_place_retreat.direction.vector.y = -1.0;
    place_location[0].post_place_retreat.min_distance = 0.1;
    place_location[0].post_place_retreat.desired_distance = 0.25;
    

#### 객체 배치 후 엔드 이펙터 자세 설정하기[](<pick_place_tutorial.md#setting-posture-of-eef-after-placing-object> "Link to this heading")
    
    
    /* 피크 경우와 유사하게 */
    openGripper(place_location[0].post_place_posture);
    

지원 표면을 table2로 설정합니다.
    
    
    group.setSupportSurfaceName("table2");
    

주어진 플레이스 위치를 사용하여 객체를 배치하기 위해 place를 호출합니다.
    
    
    group.place("object", place_location);
    
