---
source: https://moveit.picknik.ai/main/index.html
---

# MoveIt 2 Documentation[](<index.md#moveit-2-documentation> "Link to this heading")

통합된 MoveIt 문서에 오신 것을 환영합니다. 이 문서에는 튜토리얼, 방법 가이드, 핵심 개념 등이 포함됩니다.

MoveIt 2는 ROS 2용 로봇 조작 플랫폼으로, 동작 계획, 조작, 3D 인식, 운동학, 제어 및 탐색 분야의 최신 발전을 반영합니다. MoveIt 2는 2019년에 처음 출시되었습니다. ROS 1 문서에 대해서는 [MoveIt 1 튜토리얼](<https://moveit.github.io/moveit_tutorials>)을 참조하세요. 상업적으로 지원되는 버전에 대해서는 [MoveIt Pro 튜토리얼](<https://docs.picknik.ai/en/stable/>)을 확인하세요.

[![http://moveit.ros.org/assets/images/roadmap.png](http://moveit.ros.org/assets/images/roadmap.png) ](<http://moveit.ros.org/assets/images/roadmap.png>)

## 이 웹사이트 사용 방법[](<index.md#how-to-use-this-website> "Link to this heading")

  * [튜토리얼](<doc/tutorials/tutorials.md>)에서는 MoveIt으로 첫 번째 프로젝트를 만드는 과정을 안내합니다.

  * [방법 가이드](<doc/how_to_guides/how_to_guides.md>)에서는 “MoveIt으로 X를 어떻게 수행하나요?”에 대한 질문에 답변합니다.

  * [개념](<doc/concepts/concepts.md>)에서는 MoveIt의 설계에 대해 설명합니다.

  * [기여하기](<doc/how_to_contribute/how_to_contribute.md>)에서는 MoveIt 및 이 웹사이트에 기여하는 방법을 배울 수 있습니다.

  * [예시](<doc/examples/examples.md>)에서는 새 레이아웃에 아직 적응되지 않았거나 ROS 1에서 이식되지 않은 기타 유용한 페이지를 포함합니다.

  * [API 문서](<doc/api/api.md>)에서는 참조용 API 페이지로 이동합니다.




## 목차[](<index.md#table-of-contents> "Link to this heading")

  * [튜토리얼](<doc/tutorials/tutorials.md>)
    * [시작하기](<doc/tutorials/getting_started/getting_started.md>)
    * [RViz에서의 MoveIt 빠른 시작](<doc/tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.md>)
    * [첫 번째 C++ MoveIt 프로젝트](<doc/tutorials/your_first_project/your_first_project.md>)
    * [RViz에서 시각화하기](<doc/tutorials/visualizing_in_rviz/visualizing_in_rviz.md>)
    * [물체 주위 계획 수립하기](<doc/tutorials/planning_around_objects/planning_around_objects.md>)
    * [MoveIt Task Constructor를 이용한 Pick and Place](<doc/tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.md>)
  * [예시](<doc/examples/examples.md>)
    * [MoveGroup - C++에서의 ROS 래퍼](<doc/examples/examples.md#movegroup-ros-wrappers-in-c>)
    * [C++ API를 통해 MoveIt 직접 사용하기](<doc/examples/examples.md#using-moveit-directly-through-the-c-api>)
    * [Python API를 통해 MoveIt 직접 사용하기](<doc/examples/examples.md#using-moveit-directly-through-the-python-api>)
    * [새 로봇과의 통합](<doc/examples/examples.md#integration-with-a-new-robot>)
    * [구성](<doc/examples/examples.md#configuration>)
    * [기타](<doc/examples/examples.md#miscellaneous>)
  * [개념](<doc/concepts/concepts.md>)
    * [운동학](<doc/concepts/kinematics.md>)
    * [동작 계획](<doc/concepts/motion_planning.md>)
    * [하이브리드 계획](<doc/concepts/hybrid_planning/hybrid_planning.md>)
    * [move_group 노드](<doc/concepts/move_group.md>)
    * [플래닝 씬 모니터](<doc/concepts/planning_scene_monitor.md>)
    * [궤적 처리](<doc/concepts/trajectory_processing.md>)
    * [MoveIt Task Constructor](<doc/concepts/moveit_task_constructor/moveit_task_constructor.md>)
  * [방법 가이드](<doc/how_to_guides/how_to_guides.md>)
    * [MoveIt 구성 및 사용](<doc/how_to_guides/how_to_guides.md#configuring-and-using-moveit>)
    * [MoveIt 개발 및 문서화](<doc/how_to_guides/how_to_guides.md#developing-and-documenting-moveit>)
  * [API 문서](<doc/api/api.md>)
    * [C++ API 문서](<doc/api/cpp_api/api.md>)
    * [Python API 문서](<doc/api/python_api/api.md>)
  * [기여하기](<doc/how_to_contribute/how_to_contribute.md>)
    * [이 사이트에 기여하는 방법](<doc/how_to_contribute/how_to_contribute_to_site.md>)
    * [MoveIt 튜토리얼 작성 방법](<doc/how_to_contribute/how_to_write_tutorials.md>)
    * [MoveIt 방법 가이드 작성 방법](<doc/how_to_contribute/how_to_write_how_to_guides.md>)
    * [콘텐츠 간 참조 방법](<doc/how_to_contribute/how_to_cross_reference.md>)



## 기여자[](<index.md#attribution> "Link to this heading")

MoveIt 튜토리얼에 주요하게 기여한 분들의 이름을 시간순으로 정리하면 다음과 같습니다: Sachin Chitta, Dave Hershberger, Acorn Pooley, Dave Coleman, Michael Goerner, Francisco Suarez, Mike Lautman, Tyler Weaver, David Lu!!, Vatan Tezer, Andy Zelenak. 이들은 수년간 documentation에 큰 영향을 미친 [46명 이상의 기여자](<https://github.com/moveit/moveit2_tutorials/graphs/contributors>) 중 일부입니다.

문서 개선에 도움을 주시면 여기서도 언급해 드리겠습니다!

## 기업 후원[](<index.md#corporate-sponsorship> "Link to this heading")

  * Franka Emika에서 주최한 코드 스프린트 및 PickNik Robotics와의 협력으로 2018년에 튜토리얼이 대대적으로 업데이트되었습니다. ([블로그 게시물 확인하기!](<http://moveit.ros.org/moveit!/ros/2018/02/26/tutorials-documentation-codesprint.html>))

  * PickNik Robotics에서 주최한 문서 작성 마라톤으로 2022년에 튜토리얼이 또 한 번 크게 업데이트되었습니다. ([PickNik Robotics](<https://picknik.ai/>) 후원)



