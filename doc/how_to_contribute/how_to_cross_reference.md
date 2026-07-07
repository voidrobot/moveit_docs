---
source: https://moveit.picknik.ai/main/doc/how_to_contribute/how_to_cross_reference.html
---

# 내용 교차 참조 방법[](<how_to_cross_reference.md#how-to-cross-reference-content> "이 제목으로 링크")

이 문서는 이 웹사이트의 다른 문서와 API를 성공적으로 연결하는 방법에 대한 기초 가이드입니다.

내용을 참조하는 방법이 다양하고 때로는 너무 많아서, 새 기여자는 어떤 방법을 사용해야 할지 이해하기 어려울 수 있습니다. 어떤 방법은 로컬에서는 작동하지만 배포된 웹사이트에서는 기능적인 링크를 만들지 못할 수도 있습니다. 이러한 이유로, 이 웹사이트에서 내용의 교차 참조에 제안된 Sphinx 역할만 사용할 것을 기여자에게 요청합니다.

## 학습 목표[](<how_to_cross_reference.md#learning-objectives> "이 제목으로 링크")

  * Sphinx의 `:ref:` 및 `:doc:` 역할을 사용한 문서 및 섹션 링크

  * `_autosectionlabel_` 확장 프로그램에서 생성된 `:ref:` ID 사용

  * `_doxylink_` 확장 프로그램의 `:cpp_api:` 역할을 사용한 C++ API 참조

## 다른 문서 및 섹션 링크[](<how_to_cross_reference.md#linking-to-other-documents-and-sections> "이 제목으로 링크")

Sphinx는 `:doc:` 및 `:ref:` 역할을 통해 [내용 교차 참조](<https://docs.readthedocs.io/en/stable/guides/cross-referencing-with-sphinx.html#cross-referencing-using-roles>)를 제공하며, 다른 Sphinx 확장 프로그램과의 호환성과 다중 배포 지원을 보장하기 위해 이를 사용하는 것이 좋습니다.

다른 문서에 링크하려면 `:doc:` 역할을 다음과 같이 사용할 수 있습니다: [Getting Started](<../tutorials/getting_started/getting_started.md>) (`:doc:`/doc/tutorials/getting_started/getting_started``). `:ref:` 역할은 페이지의 명시적 대상에 연결되는 ID를 받아들입니다. 편의를 위해, 우리는 모든 섹션에 대해 고유하고 사람이 읽을 수 있는 참조 대상을 생성하는 Sphinx 확장 프로그램 [autosectionlabel](<https://www.sphinx-doc.org/en/master/usage/extensions/autosectionlabel.html>)를 활성화했습니다. 문서 경로와 섹션 제목을 제공하여 모든 문서의 섹션을 링크할 수 있습니다 [다음과 같이](<../tutorials/getting_started/getting_started.md#install-ros-2-and-colcon>) (`:ref:`like this <doc/tutorials/getting_started/getting_started:Install ROS 2 and Colcon>``). `:doc:` 역할은 절대 경로가 `/`로 시작해야 하는 반면, `_autosectionlabel_` 확장은 `/` 없이 `:ref` 경로 레이블을 만든다는 점에 주의하세요.

## API 문서 참조[](<how_to_cross_reference.md#referencing-the-api-documentation> "이 제목으로 링크")

API 페이지는 Doxygen을 사용해 생성되며 Sphinx가 아니므로 `:doc:` 및 `:ref:` 역할은 API 페이지를 찾을 수 없습니다. 우리는 [doxylink](<https://sphinxcontrib-doxylink.readthedocs.io/en/stable/>) 및 사용자 정의 `:cpp_api:` 역할을 사용하여 기호로부터 API 페이지로의 링크를 생성합니다.

다음은 몇 가지 예시이며, 일부 링크는 제목이 있고 일부는 제목이 없다는 점에 유의하세요:

  * 네임스페이스: `:cpp_api:`moveit::core`` -> [moveit::core](<../../api/html/namespacemoveit_1_1core.html>)

  * 클래스: `:cpp_api:`moveit::core::RobotModel`` -> [moveit::core::RobotModel](<../../api/html/classmoveit_1_1core_1_1RobotModel.html>)

  * 함수 및 멤버:

    * `:cpp_api:`RobotModel::getName() <moveit::core::RobotModel::getName>`` -> [RobotModel::getName()](<../../api/html/classmoveit_1_1core_1_1RobotModel.html#a24026a3c4737c307b06fae35c2b13a6d>)

    * `:cpp_api:`moveit::core::RobotModel::enforcePositionBounds(double *state) const`` -> [moveit::core::RobotModel::enforcePositionBounds(double *state) const](<../../api/html/classmoveit_1_1core_1_1RobotModel.html#afdec7be1e4b3f50a2c825b91d0288355>)

    * `:cpp_api:`RobotModel::root_link_ <moveit::core::RobotModel::root_link_>`` -> [RobotModel::root_link_](<../../api/html/classmoveit_1_1core_1_1RobotModel.html#ae451fbc52771f3399576ee1c8b60f835>)

  * 파일: `:cpp_api:`robot_model.cpp`` -> [robot_model.cpp](<../../api/html/moveit__core_2robot__model_2src_2robot__model_8cpp.html>)

특정 기호를 어떻게 링크해야 할지 확신이 서지 않는다면, `MoveIt.tag` 파일 내에서 모든 Doxygen 참조를 찾을 수 있습니다. 이 파일은 빌드 유형에 따라 `build/html/api/` 또는 `build/html/<branch>/api/` 내에 위치합니다.

## 권장 사항과 주의사항[](<how_to_cross_reference.md#do-s-and-don-ts> "이 제목으로 링크")

다음과 같이 **해주세요** :

  * 코드를 포함하여 가능한 한 많이 교차 참조

  * 링크에 의미 있는 제목을 제공하거나 API 기호를 줄여서 가독성 향상

다음과 같이 **하지 마세요** :

  * 튜토리얼 또는 API 참조를 위한 원시 URL 사용

  * GitHub 소스 파일 링크 대신 Doxygen 페이지 사용 선호

## 추가 학습 자료[](<how_to_cross_reference.md#further-reading> "이 제목으로 링크")

  * [이 사이트에 기여하는 방법](<how_to_contribute_to_site.md>)

  * [MoveIt 튜토리얼 작성 방법](<how_to_write_tutorials.md>)

  * [MoveIt 방법 가이드 작성 방법](<how_to_write_how_to_guides.md>)



