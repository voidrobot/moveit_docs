---
source: https://moveit.picknik.ai/main/doc/how_to_contribute/how_to_write_how_to_guides.html
---

# How to Write a MoveIt How-To Guide[](<how_to_write_how_to_guides.md#how-to-write-a-moveit-how-to-guide> "링크를 이 제목으로 연결")

이 가이드에서는 MoveIt 문서에 대한 How-To를 작성하는 방법을 설명합니다. 이 가이드는 주로 PickNik Robotics 직원이 사용해서 방법 문서를 표준화하는 데 도움을 주기 위한 것이지만, 새 가이드를 제출하고 싶은 모든 기여자도 사용할 수 있습니다. MoveIt 사용 방법을 다루는 How-To 가이드를 찾고 있다면 다음에서 확인할 수 있습니다: [How-To Guides](<../how_to_guides/how_to_guides.md>).

## 학습 목표[](<how_to_write_how_to_guides.md#learning-objectives> "링크를 이 제목으로 연결")

  * How-To에 포함해야 하는 정보 유형.

  * MoveIt 문서 섹션의 How-To 가이드에 대한 올바른 형식.




## 요구 사항[](<how_to_write_how_to_guides.md#requirements> "링크를 이 제목으로 연결")

  * Ubuntu 20.04

  * ROS 2 Galactic

  * MoveIt 2




## 단계[](<how_to_write_how_to_guides.md#steps> "링크를 이 제목으로 연결")

  1. [MoveIt 2 튜토리얼 저장소](<https://github.com/moveit/moveit2_tutorials.git>)를 포크하고 직관적인 이름을 가진 새 브랜치를 시작하세요(예: `jack/how-to-write-how-tos`).

  2. `doc/how_to_guides` 디렉터리에 `.rst` 확장자로 새 파일을 만드세요. 제목은 “How to”로 시작하고 답변하려는 구체적인 질문을 따라야 합니다(예: “How to Write a MoveIt How-To Guide”).

  3. 적절한 방법 가이드 페이지에 가이드 링크를 추가하세요:

     * [사용자 가이드](<../how_to_guides/how_to_guides.md>)

     * [기여자 가이드](<how_to_contribute.md>)

  4. 다음 지침에 따라 reStructuredText(.rst)를 사용하여 소개를 작성하세요:

     * 제목은 파일 이름과 같아야 합니다.

     * 소개에서는 이 방법 문서의 목적과 대상 독자를 설명해야 합니다.

     * 사람들이 실수로 이 특정 방법 문서를 자주 찾을 수 있다고 생각되면, 적절한 자원으로 링크를 추가하세요.

  5. 구체적인 학습 목표를 작성하세요(즉, 이 방법 문서를 끝까지 읽은 후에 독자가 알게 될 내용).

  6. 사용자가 이 방법 문서가 자신한테 적합한지 알 수 있도록 시스템 또는 장비 요구 사항을 추가하세요.

  7. 필요한 중간 단계를 빼놓지 않고 개별 실행 단계를 정리하세요.

  8. 심화 정보를 연결하는 “추가 읽을거리” 섹션을 만드세요.

  9. 새로운 페이지를 PR로 [MoveIt 2 튜토리얼 저장소](<https://github.com/moveit/moveit2_tutorials.git>)에 제출하세요.




## 템플릿[](<how_to_write_how_to_guides.md#template> "링크를 이 제목으로 연결")
    
    
    <제목>
    -------
    
    <이미지 또는 GIF를 통해 결과 보여주는 How-To 가이드에 대한 간단한 설명.>
    
    학습 목표
    -------------------
    
    <사용자가 배우게 될 내용 목록.>
    
    요구 사항
    ----------
    
    <사용자가 이해해야 할 내용 설명. 튜토리얼과 달리, 이러한 가이드는 독자적으로 존재하며 사용자가 훨씬 더 많은 배경을 가지고 있다고 가정할 수 있습니다.>
    
    단계
    -----
    
    <문제를 해결하기 위해 취해야 할 단계 목록.>
    
    추가 읽을거리
    ---------------
    
    <이 웹사이트 내외의 관련 콘텐츠에 대한 링크 목록.>
    

## 추가 읽을거리[](<how_to_write_how_to_guides.md#further-reading> "링크를 이 제목으로 연결")

  * [이 사이트에 기여하는 방법](<how_to_contribute_to_site.md>)

  * [MoveIt 개념: How-To 가이드](<../how_to_guides/how_to_guide.md>)



