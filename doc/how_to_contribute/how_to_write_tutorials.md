---
source: https://moveit.picknik.ai/main/doc/how_to_contribute/how_to_write_tutorials.html
---

# MoveIt 튜토리얼 작성 방법[](<how_to_write_tutorials.md#how-to-write-a-moveit-tutorial> "Link to this heading")

이 가이드는 MoveIt 문서를 위한 튜토리얼 작성 방법을 설명합니다. 튜토리얼은 많은 신규 사용자가 처음 보는 자료이므로 기여할 수 있는 가장 유용한 방법 중 하나입니다. 새 튜토리얼을 제출하려는 모든 기여자를 위한 지침입니다. 이 저장소의 [README](<https://github.com/moveit/moveit2_tutorials/blob/main/README.md>)에 기여를 위한 추가 품질 기준과 방법이 있습니다.

## 학습 목표[](<how_to_write_tutorials.md#learning-objectives> "Link to this heading")

  * 튜토리얼에 포함되어야 할 정보 유형.

  * MoveIt 문서 섹션의 튜토리얼에 대한 적절한 포맷팅.




## 요구 사항[](<how_to_write_tutorials.md#requirements> "Link to this heading")

  * Ubuntu 20.04

  * ROS 2 Galactic

  * MoveIt 2




## 단계[](<how_to_write_tutorials.md#steps> "Link to this heading")

  1. [MoveIt 2 튜토리얼 저장소](<https://github.com/moveit/moveit2_tutorials.git>)을 포크하고 직관적인 이름의 새 브랜치를 시작합니다(예: `jack/how-to-tutorials`).

  2. `doc/tutorials` 디렉터리에 `.rst` 확장자를 가진 새 파일을 생성합니다. 제목은 간결한 설명이어야 합니다(예: “MoveIt Quickstart in RViz”).

  3. [튜토리얼 페이지](<../tutorials/tutorials.md>)에 튜토리얼 링크를 추가합니다.

  4. 다음 지침을 따라 reStructuredText(.rst)로 소개를 작성합니다.

     * 이 튜토리얼의 목적과 대상 사용자를 설명해야 합니다.

     * 이 특정 가이드를 의도하지 않은 사용자가 자주 찾을 수 있다고 생각되면, 적절한 리소스로 연결되는 링크를 추가해야 합니다.

  5. 구체적인 학습 목표(즉, 튜토리얼을 읽고 나면 독자가 알게 될 내용)를 작성합니다.

  6. 이 튜토리얼에 필요한 시스템 또는 장비 요구 사항을 추가하여 사용자가 이 튜토리얼이 자신에게 적합한지 판단할 수 있도록 합니다.

  7. 독자가 쉽게 따라올 수 있을 만큼 충분한 세부 정보를 제공하면서 상호작용 단계를 구성합니다.

  8. 튜토리얼을 요약하고 추가 자료를 제공하는 결론을 작성합니다.

  9. 독자가 다음에 따라야 할 튜토리얼 링크를 추가합니다.

  10. 새 페이지를 [MoveIt 2 튜토리얼 저장소](<https://github.com/moveit/moveit2_tutorials.git>)에 PR로 제출합니다.




## 템플릿[](<how_to_write_tutorials.md#template> "Link to this heading")
    
    
    <Title>
    -------
    
    <Brief description of the tutorial with image showing what will be accomplished.>
    
    Background
    ----------
    
    <Explanation of what the user should have already done before this tutorial.>
    
    Steps
    -----
    
    1. <First Step>
    ---------------
    
    <This should describe an action that the user should take such as creating a ROS project or typing up some code.>
    
    1.1) <Explanation First Step>
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    
    <Use sub-steps like this to walk the user through an explanation of what they did.>
    
    1.2) <Action First step>
    ^^^^^^^^^^^^^^^^^^^^^^^
    
    <Use a sub-step like this to describe running the new code and what the results should be.>
    
    2. <Second Step>
    ----------------
    
    <...>
    
    Conclusion
    ----------
    
    <Here is where you explain what the user has read and provide additional references.>
    
    Next Step
    ---------
    
    <Link to the next tutorial here.>
    

## 추가 참고 자료[](<how_to_write_tutorials.md#further-reading> "Link to this heading")

  * [How to Contribute to This Site](<how_to_contribute_to_site.md>)

  * [How to Cross-Reference Content](<how_to_cross_reference.md>)



