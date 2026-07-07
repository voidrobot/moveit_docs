---
source: https://moveit.picknik.ai/main/doc/how_to_guides/how_to_write_doxygen.html
---

# Doxygen 댓글 기여 방법[](<how_to_write_doxygen.md#how-to-contribute-doxygen-comments> "Link to this heading")

이 가이드에서는 Doxygen 댓글을 기여할 때 좋은 관행에 대한 소개와 개요를 제공합니다.

## 학습 목표[](<how_to_write_doxygen.md#learning-objectives> "Link to this heading")

  * 유용한 Doxygen 댓글 작성 방법

  * 유용한 Doxygen 플러그인들




## 지침[](<how_to_write_doxygen.md#instructions> "Link to this heading")

MoveIt(또는 실제로 모든 코드)에 기여할 때는 코드가 읽기 쉬우면서 전체적으로 잘 주석 처리되어 있는지 확인해야 합니다. Doxygen 주석을 사용하면 문서의 표준화가 가능하며, 모든 기여에 특정 정보가 포함되도록 보장할 수 있습니다. Doxygen의 주요 장점 중 하나는 일관되고 읽기 쉬운 형식으로 API 문서를 자동으로 생성할 수 있다는 점입니다.

플러그인이 존재하여 Doxygen 문서 생성을 자동화할 수 있습니다.

  * [SublimeText](<https://packagecontrol.io/packages/DoxyDoxygen>)

  * [VIM](<https://www.vim.org/scripts/script.php?script_id=987>)

  * [VSCode](<https://marketplace.visualstudio.com/items?itemName=cschlosser.doxdocgen>)

또한 [다양한 다른 IDEs](<https://www.doxygen.nl/helpers.html>)에서도 지원됩니다.

일반적으로 Doxygen 주석은 최소한 해당 주석을 달고 있는 대상에 대한 간단한 설명을 포함해야 합니다. 입력 매개변수(존재하는 경우)와 출력 매개변수(존재하는 경우)에 대한 설명도 유용합니다.

다음은 몇 가지 예시입니다:

> 
>     /** @brief 로봇 자체 충돌 확인. 어떤 링크 쌍 사이에서도 충돌 여부를 확인하며, 충돌은 전혀 무시되지 않습니다.
>     *
>     *  @param req 충돌 요청을 캡슐화하는 CollisionRequest 객체
>     *  @param res 충돌 결과를 캡슐화하는 CollisionResult 객체
>     *  @param state 충돌 검사가 수행되는 kinematic 상태 */
>     virtual void checkSelfCollision(const CollisionRequest& req, CollisionResult& res,
>                                     const moveit::core::RobotState& state) const = 0;
>     
>     
>     
>     /** @brief 테서랙트 접촉 관리자의 경계 볼륨 계층 구조(BVH) 구현체 */
>     class BulletBVHManager
>     {
>     ...
>     
>     
>     
>         /** @brief 우리 플러그인 라이브러리의 ClassLoader를 사용하여 Type의 하위 클래스 인스턴스를 생성하고 반환합니다.
>     * @param class_id 부모 클래스의 클래스들 중에서 해당 클래스를 유일하게 식별하는 문자열입니다. 예를 들어, rviz::GridDisplay는
>     *        rviz/Grid일 수 있습니다.
>     * @param error_return NULL이 아니고 오류가 발생한 경우, *error_return은 문제의 설명으로 설정됩니다.
>     * @return class_id로 식별되는 클래스의 새 인스턴스, 오류가 발생한 경우 NULL.
>     *
>     * makeRaw()가 NULL을 반환하고 error_return이 NULL이 아닌 경우, *error_return은 설정됩니다.
>     * 성공 시, *error_return은 변경되지 않습니다. */
>         virtual Type* makeRaw(const QString& class_id, QString* error_return = nullptr) {
>     

이 예시들은 입력 및 출력 매개변수의 타입과 설명을 제공하고, 함수 또는 클래스가 수행하는 역할을 간단히 보여줍니다.

## 추가 읽기[](<how_to_write_doxygen.md#further-reading> "Link to this heading")

리포지토리를 둘러보며 Doxygen 댓글의 추가 예시들을 확인해 보세요. 기여할 코드와 유사한 코드를 보고 그 주석을 살펴보는 것이 가장 쉬운 학습 방법입니다.

Doxygen API를 로컬에서 생성하는 방법에 대한 가이드는 [여기](<how_to_generate_api_doxygen_locally.md>)에서 확인할 수 있습니다.

Doxygen 문서화 가이드는 [여기](<https://www.doxygen.nl/manual/docblocks.html>)에서 확인할 수 있습니다.
