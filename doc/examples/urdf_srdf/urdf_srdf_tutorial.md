---
source: https://moveit.picknik.ai/main/doc/examples/urdf_srdf/urdf_srdf_tutorial.html
---

# URDF와 SRDF[](<urdf_srdf_tutorial.md#urdf-and-srdf> "Link to this heading")

## URDF[](<urdf_srdf_tutorial.md#urdf> "Link to this heading")

MoveIt 2는 로봇을 ROS와 ROS2에서 설명하는 네이티브 형식인 URDF(Unified Robot Description Format)로 시작합니다. 이 튜토리얼에서는 URDF 자료, 중요한 팁, 그리고 MoveIt 2에 특화된 요구사항 목록을 찾을 수 있습니다.

### URDF 자료[](<urdf_srdf_tutorial.md#urdf-resources> "Link to this heading")

  * [URDF ROS Wiki 페이지](<http://www.ros.org/wiki/urdf>) \- URDF ROS Wiki 페이지는 URDF에 대한 대부분의 정보를 제공합니다.

  * [URDF 튜토리얼](<https://docs.ros.org/en/rolling/Tutorials/URDF/URDF-Main.html>) \- URDF 작업에 대한 튜토리얼입니다.

  * [SOLIDWORKS URDF 플러그인](<http://www.ros.org/wiki/sw_urdf_exporter>) \- SOLIDWORKS 모델에서 직접 URDF를 생성할 수 있는 플러그인입니다.




**참고:** 위의 문서는 ROS를 대상으로 작성되었지만, ROS 명령을 ROS2로 변경하면(예: rosrun -> ros2 run 또는 roslaunch -> ros2 launch) 모든 문서가 유효합니다.

### 중요한 팁[](<urdf_srdf_tutorial.md#important-tips> "Link to this heading")

이 섹션에서는 MoveIt 2와 함께 사용할 수 있도록 생성한 URDF가 올바른지 확인하기 위한 팁을 제공합니다. MoveIt 2를 로봇과 함께 사용하기 전에 이 팁들을 모두 검토하세요.

#### 조인트 이름의 특수 문자[](<urdf_srdf_tutorial.md#special-characters-in-joint-names> "Link to this heading")

조인트 이름에는 다음 특수 문자가 포함되어서는 안 됩니다: -,[,],(,),

이러한 조인트 이름 제한을 곧 해제할 수 있기를 바랍니다.

#### 안전 한계[](<urdf_srdf_tutorial.md#safety-limits> "Link to this heading")

일부 URDF에는 로봇의 조인트 한계 외에도 안전 한계가 설정되어 있습니다. 다음은 팬더 헤드 팬 조인트에 지정된 안전 컨트롤러의 예시입니다:
    
    
    <safety_controller k_position="100" k_velocity="1.5" soft_lower_limit="-2.857" soft_upper_limit="2.857"/>
    

“soft_lower_limit” 필드와 “soft_upper_limit” 필드는 이 조인트의 조인트 위치 한계를 지정합니다. MoveIt 2는 이 한계를 URDF에 지정된 조인트의 하드 한계와 비교하여 더 보수적인 한계를 선택합니다.

참고

안전 컨트롤러의 “soft_lower_limit”와 “soft_upper_limit”가 0.0으로 설정된 경우, 해당 조인트는 움직일 수 없습니다. MoveIt 2는 올바른 로봇 모델을 지정하도록 사용자에게 의존합니다.

#### 충돌 확인[](<urdf_srdf_tutorial.md#collision-checking> "Link to this heading")

MoveIt 2는 충돌 확인에 URDF에 지정된 메시를 사용합니다. URDF에서는 시각화와 충돌 확인용으로 두 개의 메시 세트를 별도로 지정할 수 있습니다. 일반적으로 시각화 메시는 상세하고 예쁘게 만들 수 있지만, 충돌 확인용 메시는 훨씬 덜 상세해야 합니다. 메시에 있는 삼각형 수가 로봇 링크의 충돌 확인에 걸리는 시간에 영향을 미칩니다. 전체 로봇의 삼각형 수는 수천 개 수준이어야 합니다.

#### URDF 테스트[](<urdf_srdf_tutorial.md#test-your-urdf> "Link to this heading")

URDF를 테스트하여 모든 것이 정상인지 확인하는 것이 매우 중요합니다. ROS URDF 패키지는 check_urdf 도구를 제공합니다. check_urdf 도구를 사용하여 URDF를 확인하려면 다음 지침을 따르세요 [여기](<http://wiki.ros.org/urdf#Verification>).

### URDF 예시[](<urdf_srdf_tutorial.md#urdf-examples> "Link to this heading")

ROS를 사용하는 로봇에 사용할 수 있는 많은 URDF가 있습니다.

  * [URDF 예시](<http://www.ros.org/wiki/urdf/Examples>) \- ROS 커뮤니티의 URDF 목록입니다.

## SRDF[](<urdf_srdf_tutorial.md#srdf> "Link to this heading")

SRDF 또는 시맨틱 로봇 설명 형식은 URDF를 보완하고 조인트 그룹, 기본 로봇 구성, 추가 충돌 확인 정보, 그리고 로봇의 포즈를 완전히 지정하기 위해 필요한 추가 변환을 지정합니다. SRDF를 생성하는 권장 방법은 MoveIt 설정 어시스턴트를 사용하는 것입니다.

### 가상 조인트[](<urdf_srdf_tutorial.md#virtual-joints> "Link to this heading")

URDF에는 로봇의 물리적 조인트에 대한 정보만 포함됩니다. 종종 월드 좌표계에 대한 루트 링크의 포즈를 지정하기 위해 추가 조인트를 정의해야 하는 경우가 있습니다. solche 경우, 가상 조인트를 사용하여 이 연결을 지정합니다. 예를 들어, 평면에서 움직이는 PR2와 같은 이동 로봇은 세계 좌표 프레임을 로봇의 프레임에 연결하는 평면 가상 조인트로 지정됩니다. 산업용 매니퓰레이터와 같은 고정 로봇은 고정 조인트를 사용하여 월드에 연결되어야 합니다.

### 패시브 조인트[](<urdf_srdf_tutorial.md#passive-joints> "Link to this heading")

패시브 조인트는 구동되지 않는 로봇의 조인트이며, 예를 들어 차동 구동 로봇의 패시브 캐스터가 있습니다. 이들은 움직임 계획 또는 제어 파이프라인의 다양한 구성 요소가 조인트를 직접 제어할 수 없음을 알 수 있도록 SRDF에 별도로 지정됩니다. 로봇에 구동되지 않는 캐스터가 있는 경우, 이들은 패시브 캐스터로 지정되어야 합니다.

### 그룹[](<urdf_srdf_tutorial.md#groups> "Link to this heading")

‘그룹’(가끔 ‘JointGroup’ 또는 ‘플래닝 그룹’이라고도 함)은 MoveIt 2의 중심 개념입니다. MoveIt 2는 항상 특정 그룹에서 동작합니다. MoveIt 2는 현재 계획 중인 그룹의 조인트만 이동을 고려하고 다른 조인트는 정지 상태로 유지합니다. (로봇의 모든 조인트가 이동할 수 있는 움직임 계획을 달성하려면 모든 조인트를 포함하는 그룹을 생성하면 됩니다.) 그룹은 semplicemente 조인트와 링크의 집합이며, 여러 가지 다른 방식으로 지정할 수 있습니다:

#### 조인트 집합[](<urdf_srdf_tutorial.md#collection-of-joints> "Link to this heading")

그룹은 조인트 집합으로 지정할 수 있습니다. 각 조인트의 모든 자식 링크가 자동으로 그룹에 포함됩니다.

#### 링크 집합[](<urdf_srdf_tutorial.md#collection-of-links> "Link to this heading")

그룹은 또한 링크 집합으로 지정할 수 있습니다. 링크의 모든 부모 조인트도 그룹에 포함됩니다.

#### 직선 체인[](<urdf_srdf_tutorial.md#serial-chain> "Link to this heading")

직선 체인은 기본 링크와 끝 링크를 사용하여 지정됩니다. 체인에서의 끝 링크는 마지막 조인트의 자식 링크입니다. 체인에서의 기본 링크는 첫 번째 조인트의 부모 링크입니다.

#### 서브그룹 집합[](<urdf_srdf_tutorial.md#collection-of-sub-groups> "Link to this heading")

그룹은 또한 그룹의 집합일 수 있습니다. 예를 들어, left_arm과 right_arm을 두 개의 그룹으로 정의하고, 이러한 두 그룹을 포함하는 새로운 그룹인 both_arms를 정의할 수 있습니다.

### 엔드 이펙터[](<urdf_srdf_tutorial.md#end-effectors> "Link to this heading")

로봇의 특정 그룹은 엔드 이펙터라는 특별한 지정으로 할당될 수 있습니다. 엔드 이펙터는 일반적으로 고정 조인을 통해 다른 그룹(예: 팔)과 연결됩니다. 엔드 이펙터로 지정된 그룹을 지정할 때, 엔드 이펙터와 연결된 부모 그룹 사이에 공통 링크가 없는지 확인하는 것이 중요합니다.

### 자체 충돌[](<urdf_srdf_tutorial.md#self-collisions> "Link to this heading")

기본 자체 충돌 매트릭스 생성기(Setup Assistant의 일부)는 로봇에서 충돌 확인에서 안전하게 비활성화할 수 있는 링크 쌍을 검색하여 움직임 계획 처리 시간을 단축합니다. 이러한 링크 쌍은 항상 충돌 중이거나, 절대 충돌하지 않거나, 로봇의 기본 위치에서 충돌 중이거나, 운동 체인에서 서로 인접한 경우에 비활성화됩니다. 샘플링 밀도는 자체 충돌을 확인하기 위해 확인하는 무작위 로봇 위치의 수를 지정합니다. 높은 밀도는 더 많은 계산 시간을 요구하며, 낮은 밀도는 비활성화해서는 안 되는 쌍을 비활성화할 가능성이 더 높습니다. 기본값은 10,000번의 충돌 확인입니다. 충돌 확인은 처리 시간을 줄이기 위해 병렬로 수행됩니다.

### 로봇 포즈[](<urdf_srdf_tutorial.md#robot-poses> "Link to this heading")

SRDF에서는 로봇의 고정된 구성도 저장할 수 있습니다. 이 경우의 SRDF 전형적인 예시는 조작기의 홈 위치를 정의하는 것입니다. 구성은 문자열 ID로 저장되며, 이 ID를 사용하여 나중에 구성을 복구할 수 있습니다.

### SRDF 문서화[](<urdf_srdf_tutorial.md#srdf-documentation> "Link to this heading")

SRDF의 구문에 대한 자세한 내용은 [ROS SRDF Wiki 페이지](<http://www.ros.org/wiki/srdf>)를 참조하세요.

## URDF와 SRDF 로드[](<urdf_srdf_tutorial.md#loading-the-urdf-and-srdf> "Link to this heading")

RobotModel을 사용하는 MoveIt의 모든 구성 요소는 제대로 기능하기 위해 URDF와 SRDF에 접근해야 합니다. ROS 1에서는これを達成하기 위해それぞれのXMLを文字列パラメータ(`/robot_description`および`/robot_description_semantic`それぞれ)としてグローバルパラメータサーバーにロードしました。ROS 2にはグローバルパラメータサーバーがないため、適切なノードがすべてアクセスできるようにするには少し工夫が必要です。

### Launch 파일 지정[](<urdf_srdf_tutorial.md#launch-file-specification> "Link to this heading")

한 가지 옵션은 런치 파일을 사용하여 일반적으로 수행되는 각 노드에 필요한 매개변수를 설정하는 것입니다.

URDF를 로드하는 데는 종종 xacro를 사용하므로 다음과 같이 보입니다:
    
    
    from launch_ros.parameter_descriptions import ParameterValue
    from launch.substitutions import Command
    
    robot_description = ParameterValue(Command(['xacro ', PATH_TO_URDF]),
                                       value_type=str)
    

한편, SRDF는 명시적으로 읽어야 합니다.
    
    
    with open(PATH_TO_SRDF, 'r') as f:
        semantic_content = f.read()
    

그런 다음 이 값들을 각 노드에 로드해야 합니다.
    
    
    move_group_node = Node(package='moveit_ros_move_group', executable='move_group',
                           output='screen',
                           parameters=[{
                                'robot_description': robot_description,
                                'robot_description_semantic': semantic_content,
                                # More params
                           }],
                           )
    

### 문자열 토픽 지정[](<urdf_srdf_tutorial.md#string-topic-specification> "Link to this heading")

다른 접근 방식은 두 문자열을 토픽으로 게시하는 것입니다. 이 패턴은 이미 [Robot State Publisher](<https://github.com/ros/robot_state_publisher/blob/37aff2034b58794b78f1682c8fab4d609f5d2e29/src/robot_state_publisher.cpp#L136>)에서 수행되고 있으며, `/robot_description` 토픽에 `std_msgs/msg/String` 메시지를 게시합니다. 런치 파일에서 다음과 같이 수행할 수 있습니다:
    
    
    rsp_node = Node(package='robot_state_publisher',
                    executable='robot_state_publisher',
                    respawn=True,
                    output='screen',
                    parameters=[{
                        'robot_description': robot_description,
                        'publish_frequency': 15.0
                    }]
                    )
    

또한 MoveIt 노드에 토픽을 게시하도록 지시할 수도 있습니다.
    
    
    move_group_node = Node(package='moveit_ros_move_group', executable='move_group',
                           output='screen',
                           parameters=[{
                                'robot_description': robot_description,
                                'publish_robot_description': True,
                                # More params
                           }],
                           )
    

로봇 설명을 토픽으로 게시하는 것은 한 번만 수행하면 되며, 설명이 필요한 각 노드에서 수행할 필요는 없습니다.

마찬가지로, SRDF도 `std_msgs/msg/String` 메시지로 게시할 수 있습니다. 이를 위해서는 런치 파일에서 한 노드에 매개변수를 설정하고, 추가 매개변수 `publish_robot_description_semantic`을 True로 설정해야 합니다.
    
    
    move_group_node = Node(package='moveit_ros_move_group', executable='move_group',
                           output='screen',
                           parameters=[{
                                'robot_description_semantic': semantic_content,
                                'publish_robot_description_semantic': True,
                                # More params
                           }],
                           )
    

그러면 다른 모든 노드들이 게시된 문자열 메시지를 구독할 수 있습니다.

### 후드 내부: RDFLoader[](<urdf_srdf_tutorial.md#under-the-hood-rdfloader> "Link to this heading")

MoveIt 코드의 많은 곳에서 로봇 설명과 의미론은 [RDFLoader](<https://github.com/moveit/moveit2/blob/main/moveit_ros/planning/rdf_loader/include/moveit/rdf_loader/rdf_loader.hpp>) 클래스를 사용하여 로드되며, 이 클래스는 먼저 노드에서 매개변수를 읽으려고 시도하고, 실패하면 짧은 기간 동안 String 토픽을 구독하려고 시도합니다. 두 가지 방법 모두 매개변수를 가져오는 데 실패하면 콘솔에 경고가 출력됩니다.
