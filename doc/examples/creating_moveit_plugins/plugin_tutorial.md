---
source: https://moveit.picknik.ai/main/doc/examples/creating_moveit_plugins/plugin_tutorial.html
---

# MoveIt 플러그인 생성하기[](<plugin_tutorial.md#creating-moveit-plugins> "이 헤딩으로 링크")

[이 페이지](<http://wiki.ros.org/pluginlib>)는 ROS에서 플러그인을 추가하는 방법에 대해 자세히 설명합니다. 필요한 두 가지 요소는 기본 클래스와 플러그인 클래스입니다. 플러그인 클래스는 기본 클래스를 상속하고 가상 함수를 오버라이드합니다. 이 목적에 사용되는 주요 라이브러리는 pluginlib입니다. 이 튜토리얼에서는 모션 플래너, 컨트롤러 매니저, 제약 조건 샘플러의 세 가지 유형의 플러그인을 다룹니다.

## 모션 플래너 플러그인[](<plugin_tutorial.md#motion-planner-plugin> "이 헤딩으로 링크")

이 섹션에서는 MoveIt에 새로운 모션 플래너를 플러그인으로 추가하는 방법을 보여줍니다. MoveIt에서의 기본 클래스는 `planning_interface`이며, 모든 새로운 플래너 플러그인은 이 클래스를 상속해야 합니다. 시연을 위해 두 상태 사이의 관절 공간에서 동작을 계획하는 선형 보간 플래너(lerp)를 구현합니다. 이 플래너는 필요한 기본 요소를 포함하므로 새로운 플래너를 추가할 때 시작점으로 사용할 수 있습니다. 이 튜토리얼에서 설계된 최종 소스 파일은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/creating_moveit_plugins/lerp_motion_planner/src>)에서 확인할 수 있습니다. 다음 그래프는 MoveIt에서 새로운 플래너를 추가할 때 클래스 간의 관계를 간단히 보여줍니다.

![../../../_images/lerp_planner.png](../../../_images/lerp_planner.png)

먼저 `moveit_tutorials` 패키지에서 플러그인 클래스를 생성합니다. `lerp`에 대한 플러그인 클래스를 만들기 위해 `src` 폴더에 `lerp_planner_manager.cpp`라는 파일을 생성합니다. 이 파일에서 `LERPPlanPlannerManager`는 `planning_interface`의 `PlannerManager` 클래스의 함수를 오버라이드합니다. 파일 끝에서 `CLASS_LOADER_REGISTER_CLASS` 매크로(클래스 로더에서 제공)를 사용하여 `LERPPlanPlannerManager` 클래스를 플러그인으로 등록해야 합니다:
    
    
    CLASS_LOADER_REGISTER_CLASS(emptyplan_interface::EmptyPlanPlannerManager, planning_interface::PlannerManager);
    

다음으로 `PlanningContext`의 함수를 오버라이드하는 `LERPPlanningContext` 클래스를 생성합니다. 이 클래스는 계획 문제를 풀고 솔루션을 반환하는 `solve` 함수를 오버라이드합니다. `solve` 함수 구현이 플래너 코드베이스의 많은 클래스를 필요로 할 수 있으므로, 실제로 플래너의 `solve` 메서드 구현을 수행할 또 다른 클래스인 `LERPInterface`를 생성하는 것이 더 읽기 쉽습니다. 기본적으로 이 클래스는 새로운 모션 플래너 알고리즘의 진입점입니다. 이 `solve` 함수의 응답은 `moveit_msgs::MotionPlanDetailedResponse` 타입으로 준비되며, `LERPPlanningContext` 클래스에서 `planning_interface::MotionPlanDetailedResponse`로 변환됩니다.

또한, `PlannerConfigurationSettings`을 사용하여 플래너별 매개변수를 전달할 수 있습니다. 다른 방법으로는 ROS 파라미터 서버를 사용하여 YAML 파일에서 이러한 매개변수를 읽는 방법이 있습니다. 이 튜토리얼에서는 lerp 플래너에 대해 `panda_moveit_config` 패키지의 `lerp_planning.yaml` 파일을 사용하며, 이 파일에는 `num_steps`라는 단 하나의 매개변수만 포함되어 있으며, `lerp_interface`의 `solve` 함수가 호출될 때마다 이 매개변수가 로드됩니다.

### 플러그인 내보내기[](<plugin_tutorial.md#export-the-plugin> "이 헤딩으로 링크")

먼저, 플러그인을 ROS 툴체인에서 사용할 수 있도록 해야 합니다. 이를 위해 플러그인 설명 XML 파일(`emptyplan_interface_plugin_description.xml`)을 생성해야 하며, 이 파일에는 다음 옵션이 포함된 `library` 태그가 있어야 합니다:
    
    
    <library  path="libmoveit_emptyplan_planner_plugin">
      <class name="emptyplan_interface/EmptyPlanPlanner" type="emptyplan_interface::EmptyPlanPlannerManager" base_class_type="planning_interface::PlannerManager">
       <description>
       </description>
      </class>
    </library>
    

그런 다음, 위 XML 파일의 주소와 패키지.xml 파일의 `export` 태그를 사용하여 플러그인을 내보냅니다:
    
    
    <export>
       <moveit_core plugin="${prefix}/emptyplan_interface_plugin_description.xml"/>
    </export>
    

참고로, 태그 이름 `moveit_core`는 기본 클래스 `planning_interface`가 위치한 패키지와 동일해야 합니다.

### 플러그인 확인하기[](<plugin_tutorial.md#check-the-plugin> "이 헤딩으로 링크")

다음 명령을 실행하면 새 플러그인이 올바르게 생성되고 내보내졌는지 확인할 수 있습니다:
    
    
    rospack plugins --attrib=plugin moveit_core
    

결과에는 플러그인 설명 XML 파일의 주소와 함께 `moveit_planners_lerp`가 포함되어야 합니다:
    
    
    moveit_tutorials <ros_workspace>/src/moveit_tutorials/creating_moveit_plugins/lerp_motion_planner/lerp_interface_plugin_description.xml
    

### 플러그인 사용하기[](<plugin_tutorial.md#plugin-usage> "이 헤딩으로 링크")

이 하위 섹션에서는 이전에 생성한 lerp 플래너를 로드하고 사용하는 방법을 설명합니다. 이를 위해 `lerp_example.cpp`라는 이름의 ROS 노드를 생성합니다. 첫 번째 단계는 요청된 계획 그룹과 관련된 로봇의 상태 및 관절 그룹, 그리고 계획 장면을 다음 코드 라인을 통해 가져오는 것입니다:
    
    
    moveit::core::RobotStatePtr robot_state(new moveit::core::RobotState(robot_model));
    const moveit::core::JointModelGroup* joint_model_group = robot_state->getJointModelGroup(PLANNING_GROUP);
    const std::vector<std::string>& joint_names = joint_model_group->getVariableNames();
    planning_scene::PlanningScenePtr planning_scene(new planning_scene::PlanningScene(robot_model));
    

다음 단계는 pluginlib을 사용하여 플래너를 로드하고, 우리가 생성한 플래너 이름인 `planner_plugin_name` 매개변수를 설정하는 것입니다:
    
    
    boost::scoped_ptr<pluginlib::ClassLoader<planning_interface::PlannerManager>> planner_plugin_loader;
    planning_interface::PlannerManagerPtr planner_instance;
    std::string planner_plugin_name =  "lerp_interface/LERPPlanner";
    node_handle.setParam("planning_plugin", planner_plugin_name);
    

플래너를 로드한 후에는 이동 계획 문제의 시작 및 목표 상태를 설정해야 합니다. 시작 상태는 로봇의 현재 상태이며, 이를 `req.start_state`에 설정합니다. 반면, 목표 제약 조건은 목표 상태와 관절 모델 그룹을 사용하여 `moveit_msgs::Constraints`를 생성하여 설정하고, 이를 `req.goal_constraint`에 제공합니다. 다음 코드는 이러한 단계를 보여줍니다:
    
    
    // Get the joint values of the start state and set them in request.start_state
    std::vector<double> start_joint_values;
    robot_state->copyJointGroupPositions(joint_model_group, start_joint_values);
    req.start_state.joint_state.position = start_joint_values;
    
    // Goal constraint
    moveit::core::RobotState goal_state(robot_model);
    std::vector<double> joint_values = { 0.8, 0.7, 1, 1.3, 1.9, 2.2, 3 };
    goal_state.setJointGroupPositions(joint_model_group, joint_values);
    moveit_msgs::Constraints joint_goal = kinematic_constraints::constructGoalConstraints(goal_state, joint_model_group);
    req.goal_constraints.clear();
    req.goal_constraints.push_back(joint_goal);
    

지금까지 우리는 플래너를 로드하고 이동 계획 문제를 위한 시작 및 목표 상태를 생성했지만, 아직 문제를 해결하지 않았습니다. 주어진 시작 및 목표 상태에 대한 정보를 기반으로 관절 공간에서 이동 계획 문제를 해결하는 것은 `PlanningContext` 인스턴스를 생성하고 그 `solve` 함수를 호출하여 수행됩니다. 이 solve 함수에 전달되는 응답은 `planning_interface::MotionPlanResponse` 타입이어야 함을 기억하세요:
    
    
    planning_interface::PlanningContextPtr context = planner_instance->getPlanningContext(planning_scene, req, res.error_code_);
    

마지막으로, 이 노드를 실행하기 위해 런치 폴더의 `lerp_example.launch`를 roslaunch해야 합니다. 이 런치 파일은 `panda_moveit_config` 패키지의 `demo.launch`를 실행하며, 플래너 이름으로 `lerp`를 전달합니다. 그런 다음 `lerp_example`이 실행되고 `lerp_planning.yaml`이 로드되어 lerp 전용 매개변수가 ROS 파라미터 서버에 설정됩니다.

## 컨트롤러 매니저 플러그인 예시[](<plugin_tutorial.md#example-controller-manager-plugin> "이 헤딩으로 링크")

MoveIt 컨트롤러 매니저는 다소 오해를 소지할 수 있는 이름이지만, 사용자 정의 저수준 컨트롤러에 대한 인터페이스입니다. 더 나은 생각 방법은 _컨트롤러 인터페이스_라고 생각하는 것입니다. 대부분의 사용 사례에서는 이미 ROS 액션을 통해 FollowJointTrajectory를 제공하는 로봇 컨트롤러가 있다면 포함된 [MoveItSimpleControllerManager](<https://github.com/moveit/moveit2/blob/main/moveit_plugins/moveit_simple_controller_manager>)가 충분합니다. _ros_control_을 사용하는 경우, 포함된 [MoveItRosControlInterface](<https://github.com/moveit/moveit2/blob/main/moveit_plugins/moveit_ros_control_interface>)도 이상적입니다.

그러나 일부 애플리케이션에서는 더 사용자 정의된 컨트롤러 매니저가 필요할 수 있습니다. 사용자 정의 컨트롤러 매니저를 시작하기 위한 예시 템플릿은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/controller_configuration/src/moveit_controller_manager_example.cpp>)에서 제공됩니다.

## 제약 조건 샘플러 플러그인 예시[](<plugin_tutorial.md#example-constraint-sampler-plugin> "이 헤딩으로 링크")

  * `ROBOT_moveit_plugins` 패키지를 생성하고 그 안에 `ROBOT_constraint_sampler` 플러그인을 위한 서브 폴더를 만든 다음, `ROBOT_moveit_plugins/ROBOT_moveit_constraint_sampler_plugin`에서 제공하는 템플릿을 수정합니다.

  * `ROBOT_moveit_config/launch/move_group.launch` 파일 내에서 `<node name="move_group">` 태그 안에 다음 매개변수를 추가합니다:
        
        <param name="constraint_samplers" value="ROBOT_moveit_constraint_sampler/ROBOTConstraintSamplerAllocator"/>
        

  * 이제 move_group을 실행할 때, 새 제약 조건 샘플러를 기본값으로 사용해야 합니다.



