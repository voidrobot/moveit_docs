---
source: https://moveit.picknik.ai/main/doc/examples/motion_planning_python_api/motion_planning_python_api_tutorial.html
---

# MoveItPy 모션 계획 API[](<motion_planning_python_api_tutorial.md#motion-planning-python-api> "Link to this heading")

이 튜토리얼에서는 `moveit_py`의 모션 계획 API의 기본 사항을 다룹니다. 이 튜토리얼은 다음과 같은 섹션으로 구성됩니다:

  * **Getting Started:** 튜토리얼 설정 요구 사항 개요입니다.

  * **Planning Parameters 이해하기:** 지원되는 플래너의 매개변수 설정 개요입니다.

  * **싱글 파이프라인 계획 (기본 구성):** 사전 지정된 로봇 구성을 사용한 계획입니다.

  * **싱글 파이프라인 계획 (로봇 상태):** 로봇 상태 인스턴스를 사용한 계획입니다.

  * **싱글 파이프라인 계획 (포즈 목표):** 포즈 목표를 사용한 계획입니다.

  * **싱글 파이프라인 계획 (사용자 지정 제약 조건):** 사용자 지정 제약 조건을 사용한 계획입니다.

  * **멀티 파이프라인 계획:** 병렬로 여러 계획 파이프라인 실행입니다.

  * **플래닝 씬 사용:** 충돌 객체 추가 및 제거, 충돌 검사입니다.




[MoveItCpp 튜토리얼](<../moveit_cpp/moveitcpp_tutorial.md>) 및 [Move Group C++ 인터페이스](<../move_group_interface/move_group_interface_tutorial.md>)

이 튜토리얼의 코드는 [moveit2_tutorials GitHub 프로젝트에서 여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/motion_planning_python_api>)에서 찾을 수 있습니다.

## 시작하기[](<motion_planning_python_api_tutorial.md#getting-started> "Link to this heading")

이 튜토리얼을 완료하려면 MoveIt 2 및 해당 튜토리얼을 포함하는 작업 공간을 설정해야 합니다. 그러한 작업 공간을 설정하는 방법에 대한 개요는 [시작하기 가이드](<../../tutorials/getting_started/getting_started.md>)에 제공되며, 추가 정보를 위해 이 가이드를 참조하십시오.

작업 공간을 설정한 후에는 다음 명령을 실행하여 이 튜토리얼의 코드를 실행할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials motion_planning_python_api_tutorial.launch.py
    

## 계획 매개변수 이해하기[](<motion_planning_python_api_tutorial.md#understanding-planning-parameters> "Link to this heading")

MoveIt은 기본적으로 여러 계획 라이브러리를 지원하며, 사용하고자 하는 플래너에 대한 설정/매개변수를 제공하는 것이 중요합니다.

이를 위해 `moveit_py` 노드와 관련된 매개변수를 정의하는 yaml 구성 파일을 지정합니다.

다음은 그러한 구성 파일의 예시입니다:
    
    
    planning_scene_monitor_options:
            name: "planning_scene_monitor"
            robot_description: "robot_description"
            joint_state_topic: "/joint_states"
            attached_collision_object_topic: "/moveit_cpp/planning_scene_monitor"
            publish_planning_scene_topic: "/moveit_cpp/publish_planning_scene"
            monitored_planning_scene_topic: "/moveit_cpp/monitored_planning_scene"
            wait_for_initial_state_timeout: 10.0
    
    planning_pipelines:
            pipeline_names: ["ompl", "pilz_industrial_motion_planner", "chomp", "ompl_rrt_star"]
    
    plan_request_params:
            planning_attempts: 1
            planning_pipeline: ompl
            max_velocity_scaling_factor: 1.0
            max_acceleration_scaling_factor: 1.0
    
    ompl_rrtc:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: ompl
                    planner_id: "RRTConnectkConfigDefault"
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 1.0
    
    ompl_rrt_star:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: ompl_rrt_star
                    planner_id: "RRTstarkConfigDefault"
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 1.5
    
    pilz_lin:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: pilz_industrial_motion_planner
                    planner_id: "PTP"
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 0.8
    
    chomp:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: chomp
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 1.5
    

구성 파일의 첫 번째 블록은 계획 장면 모니터 옵션을 설정합니다(계획 장면 모니터에 익숙하지 않은 경우 [이 튜토리얼](<../planning_scene_monitor/planning_scene_monitor_tutorial.md>)을 검토하는 것을 고려해 보십시오):
    
    
    planning_scene_monitor_options:
            name: "planning_scene_monitor"
            robot_description: "robot_description"
            joint_state_topic: "/joint_states"
            attached_collision_object_topic: "/moveit_cpp/planning_scene_monitor"
            publish_planning_scene_topic: "/moveit_cpp/publish_planning_scene"
            monitored_planning_scene_topic: "/moveit_cpp/monitored_planning_scene"
            wait_for_initial_state_timeout: 10.0
    

구성 파일의 두 번째 블록은 사용할 계획 파이프라인을 설정합니다. MoveIt은 OMPL, Pilz 산업 모션 플래너, STOMP(확률적 경로 최적화), SBPL(검색 기반 계획 라이브러리), CHOMP(공변 해밀토니안 최적화)를 포함한 여러 동작 계획 라이브러리를 지원합니다. `moveit_py` 노드를 구성할 때 사용할 계획 파이프라인의 구성을 지정해야 합니다:
    
    
    planning_pipelines:
            pipeline_names: ["ompl", "pilz_industrial_motion_planner", "chomp", "ompl_rrt_star"]
    

이러한 각 파이프라인에 대해 계획 요청을 위한 플래너 ID와 계획 시도 횟수 등의 기타 설정을 통해 사용하려는 플래너를 식별하는 구성을 제공해야 합니다:
    
    
    ompl_rrtc:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: ompl
                    planner_id: "RRTConnectkConfigDefault"
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 0.5
    
    ompl_rrt_star:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: ompl_rrt_star
                    planner_id: "RRTstarkConfigDefault"
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 1.5
    
    pilz_lin:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: pilz_industrial_motion_planner
                    planner_id: "PTP"
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 0.8
    
    chomp:
            plan_request_params:
                    planning_attempts: 1
                    planning_pipeline: chomp
                    max_velocity_scaling_factor: 1.0
                    max_acceleration_scaling_factor: 1.0
                    planning_time: 1.5
    

이러한 지정된 매개변수는 `moveit_py` 노드 매개변수로 제공되며, 계획 수행 시 런타임에 활용됩니다. 이것이 우리가 다음에 조사할 내용입니다.

## moveit_py 및 계획 컴포넌트 인스턴스화[](<motion_planning_python_api_tutorial.md#instantiating-moveit-py-and-planning-component> "Link to this heading")

모션을 계획하기 전에 `moveit_py` 노드와 그 파생 계획 컴포넌트를 인스턴스화해야 합니다. 또한 `rclpy` 로거 객체도 인스턴스화할 것입니다:
    
    
    rclpy.init()
    logger = rclpy.logging.get_logger("moveit_py.pose_goal")
    
    # instantiate MoveItPy instance and get planning component
    panda = MoveItPy(node_name="moveit_py")
    panda_arm = panda.get_planning_component("panda_arm")
    logger.info("MoveItPy instance created")
    

`panda_arm` 변수로 표현된 계획 컴포넌트를 사용하여 모션 계획 을 시작할 수 있습니다. 또한 계획 및 실행을 위한 헬퍼 함수도 정의할 것입니다:
    
    
    def plan_and_execute(
            robot,
            planning_component,
            logger,
            single_plan_parameters=None,
            multi_plan_parameters=None,
            ):
            """A helper function to plan and execute a motion."""
            # plan to goal
            logger.info("Planning trajectory")
            if multi_plan_parameters is not None:
                    plan_result = planning_component.plan(
                            multi_plan_parameters=multi_plan_parameters
                    )
            elif single_plan_parameters is not None:
                    plan_result = planning_component.plan(
                            single_plan_parameters=single_plan_parameters
                    )
            else:
                    plan_result = planning_component.plan()
    
            # execute the plan
            if plan_result:
                    logger.info("Executing plan")
                    robot_trajectory = plan_result.trajectory
                    robot.execute(robot_trajectory, controllers=[])
            else:
                    logger.error("Planning failed")
    

## 싱글 파이프라인 계획 - 기본 구성[](<motion_planning_python_api_tutorial.md#single-pipeline-planning-default-configurations> "Link to this heading")

사전 정의된 로봇 구성(srdf 파일에 정의됨)으로 계획하는 단일 계획 파이프라인을 실행하여 `moveit_py` 모션 계획 API 탐색을 시작합니다:
    
    
    # set plan start state using predefined state
    panda_arm.set_start_state(configuration_name="ready")
    
    # set pose goal using predefined state
    panda_arm.set_goal_state(configuration_name="extended")
    
    # plan to goal
    plan_and_execute(panda, panda_arm, logger)
    

## 싱글 파이프라인 계획 - 로봇 상태[](<motion_planning_python_api_tutorial.md#single-pipeline-planning-robot-state> "Link to this heading")

다음으로, 로봇 상태에 대해 계획을 세울 것입니다. 이 방법은 로봇 상태 구성을 원하는 대로 변경할 수 있으므로(예: 조인트 값 설정) 매우 유연합니다. 여기서는 `set_start_state_to_current_state` 메서드를 사용하여 로봇의 시작 상태를 현재 상태로 설정하고, `set_goal_state` 메서드를 사용하여 목표 상태를 임의 구성으로 설정한 다음, 목표 상태에 대해 계획을 세우고 계획을 실행할 것입니다:
    
    
    # instantiate a RobotState instance using the current robot model
    robot_model = panda.get_robot_model()
    robot_state = RobotState(robot_model)
    
    # randomize the robot state
    robot_state.set_to_random_positions()
    
    # set plan start state to current state
    panda_arm.set_start_state_to_current_state()
    
    # set goal state to the initialized robot state
    logger.info("Set goal state to the initialized robot state")
    panda_arm.set_goal_state(robot_state=robot_state)
    
    # plan to goal
    plan_and_execute(panda, panda_arm, logger)
    

## 싱글 파이프라인 계획 - 포즈 목표[](<motion_planning_python_api_tutorial.md#single-pipeline-planning-pose-goal> "Link to this heading")

목표 상태를 지정하는 또 일반적인 방법은 포즈 목표를 나타내는 ROS 메시지를 사용하는 것입니다. 여기서는 로봇의 엔드 이펙터에 대한 포즈 목표를 설정하는 방법을 보여줍니다:
    
    
    # set plan start state to current state
    panda_arm.set_start_state_to_current_state()
    
    # set pose goal with PoseStamped message
    pose_goal = PoseStamped()
    pose_goal.header.frame_id = "panda_link0"
    pose_goal.pose.orientation.w = 1.0
    pose_goal.pose.position.x = 0.28
    pose_goal.pose.position.y = -0.2
    pose_goal.pose.position.z = 0.5
    panda_arm.set_goal_state(pose_stamped_msg=pose_goal, pose_link="panda_link8")
    
    # plan to goal
    plan_and_execute(panda, panda_arm, logger)
    

## 싱글 파이프라인 계획 - 사용자 지정 제약 조건[](<motion_planning_python_api_tutorial.md#single-pipeline-planning-custom-constraints> "Link to this heading")

사용자 지정 제약 조건을 통해 모션 계획의 출력을 제어할 수도 있습니다. 여기서는 관절 제약 조건 집합을 만족하는 구성을 향해 계획을 세우는 방법을 보여줍니다:
    
    
    # set plan start state to current state
    panda_arm.set_start_state_to_current_state()
    
    # set constraints message
    joint_values = {
            "panda_joint1": -1.0,
            "panda_joint2": 0.7,
            "panda_joint3": 0.7,
            "panda_joint4": -1.5,
            "panda_joint5": -0.7,
            "panda_joint6": 2.0,
            "panda_joint7": 0.0,
    }
    robot_state.joint_positions = joint_values
    joint_constraint = construct_joint_constraint(
            robot_state=robot_state,
            joint_model_group=panda.get_robot_model().get_joint_model_group("panda_arm"),
    )
    panda_arm.set_goal_state(motion_plan_constraints=[joint_constraint])
    
    # plan to goal
    plan_and_execute(panda, panda_arm, logger)
    

## 멀티 파이프라인 계획[](<motion_planning_python_api_tutorial.md#multi-pipeline-planning> "Link to this heading")

`moveit_cpp` 및 `moveit_py`의 최근 추가 기능으로 여러 계획 파이프라인을 병렬로 실행하고 생성된 모든 운동 계획 중에서 작업 요구 사항을 가장 잘 충족하는 운동 계획을 선택할 수 있습니다. 이전 섹션에서는 계획 파이프라인 세트를 정의했습니다. 여기서는 이러한 파이프라인 중 일부를 사용하여 병렬 계획을 세우는 방법을 살펴볼 것입니다:
    
    
    # set plan start state to current state
    panda_arm.set_start_state_to_current_state()
    
    # set pose goal with PoseStamped message
    panda_arm.set_goal_state(configuration_name="ready")
    
    # initialise multi-pipeline plan request parameters
    multi_pipeline_plan_request_params = MultiPipelinePlanRequestParameters(
            panda, ["ompl_rrtc", "pilz_lin", "chomp", "ompl_rrt_star"]
    )
    
    # plan to goal
    plan_and_execute(
            panda,
            panda_arm,
            logger,
            multi_plan_parameters=multi_pipeline_plan_request_params,
    )
    
    # execute the plan
    if plan_result:
            logger.info("Executing plan")
            panda_arm.execute()
    

## 플래닝 씬 사용[](<motion_planning_python_api_tutorial.md#using-a-planning-scene> "Link to this heading")

이 섹션의 코드는 다른 Python 파일을 실행해야 하며, 다음과 같이 지정할 수 있습니다:
    
    
    ros2 launch moveit2_tutorials motion_planning_python_api_tutorial.launch.py example_file:=motion_planning_python_api_planning_scene.py
    

플래닝 씬과의 상호작용은 플래닝 씬 모니터를 생성하는 것을 요구합니다:
    
    
    panda = MoveItPy(node_name="moveit_py_planning_scene")
    panda_arm = panda.get_planning_component("panda_arm")
    planning_scene_monitor = panda.get_planning_scene_monitor()
    

그런 다음 플래닝 씬 모니터의 `read_write` 컨텍스트를 사용하여 플래닝 씬에 충돌 객체를 추가할 수 있습니다:
    
    
    with planning_scene_monitor.read_write() as scene:
            collision_object = CollisionObject()
            collision_object.header.frame_id = "panda_link0"
            collision_object.id = "boxes"
    
            box_pose = Pose()
            box_pose.position.x = 0.15
            box_pose.position.y = 0.1
            box_pose.position.z = 0.6
    
            box = SolidPrimitive()
            box.type = SolidPrimitive.BOX
            box.dimensions = dimensions
    
            collision_object.primitives.append(box)
            collision_object.primitive_poses.append(box_pose)
            collision_object.operation = CollisionObject.ADD
    
            scene.apply_collision_object(collision_object)
            scene.current_state.update()  # Important to ensure the scene is updated
    

객체를 제거하는 것도 비슷하게 `CollisionObject.REMOVE` 작업을 사용하거나 씬에서 모든 객체를 제거하여 달성할 수 있습니다:
    
    
    with planning_scene_monitor.read_write() as scene:
            scene.remove_all_collision_objects()
            scene.current_state.update()
    

플래닝 씬 모니터의 `read_only` 컨텍스트를 사용하여 씬을 수정하지 않아도 되는 작업(예: 충돌 검사)에 사용할 수도 있습니다. 예를 들어:
    
    
    with planning_scene_monitor.read_only() as scene:
            robot_state = scene.current_state
            original_joint_positions = robot_state.get_joint_group_positions("panda_arm")
    
            # Set the pose goal
            pose_goal = Pose()
            pose_goal.position.x = 0.25
            pose_goal.position.y = 0.25
            pose_goal.position.z = 0.5
            pose_goal.orientation.w = 1.0
    
            # Set the robot state and check collisions
            robot_state.set_from_ik("panda_arm", pose_goal, "panda_hand")
            robot_state.update()  # required to update transforms
            robot_collision_status = scene.is_state_colliding(
                    robot_state=robot_state, joint_model_group_name="panda_arm", verbose=True
            )
            logger.info(f"\nRobot is in collision: {robot_collision_status}\n")
    
            # Restore the original state
            robot_state.set_joint_group_positions(
                    "panda_arm",
                    original_joint_positions,
            )
            robot_state.update()  # required to update transforms
    
