---
source: https://moveit.picknik.ai/main/doc/concepts/kinematics.html
---

# Kinematics[](<kinematics.md#kinematics> "Link to this heading")

## Kinematics 플러그인[](<kinematics.md#the-kinematics-plugin> "Link to this heading")

MoveIt은 사용자가 자체 역기구학 알고리즘을 작성할 수 있도록 특별히 설계된 플러그인 인프라스트럭처를 사용합니다. 순방향 기구학 및 야코비안 계산은 RobotState 클래스 자체에 내장되어 있습니다. MoveIt용 기본 역기구학 플러그인은 [KDL](<https://github.com/orocos/orocos_kinematics_dynamics>) 기반의 수치적 야코비안 솔버를 사용합니다. 이 플러그인은 MoveIt Setup Assistant에 의해 자동으로 구성됩니다.

### 충돌 검사[](<kinematics.md#collision-checking> "Link to this heading")

MoveIt에서의 충돌 검사는 `CollisionWorld` 객체를 사용하여 Planning Scene 내에 구성됩니다. 다행히도 MoveIt은 사용자가 충돌 검사의 작동 방식에 대해 거의 신경 쓰지 않아도 되도록 설정되어 있습니다. MoveIt에서의 충돌 검사는 주로 [FCL](<https://flexible-collision-library.github.io/>) 패키지를 사용하며, 이는 MoveIt의 주요 충돌 검사 라이브러리입니다.

## 충돌 객체[](<kinematics.md#collision-objects> "Link to this heading")

MoveIt은 다음과 같은 다양한 유형의 객체에 대한 충돌 검사를 지원합니다:

  * **메시** \- `.stl` (표준 삼각형 언어) 또는 `.dae` (디지털 자산 교환) 형식 중 하나를 사용하여 로봇 링크와 같은 객체를 설명할 수 있습니다.

  * **기본 형태** \- 예: 상자, 실린더, 원뿔, 구 및 평면

  * **옥토맵** \- `Octomap` 객체를 직접 충돌 검사에 사용할 수 있습니다




## 허용 충돌 행렬 (ACM)[](<kinematics.md#allowed-collision-matrix-acm> "Link to this heading")

충돌 검사는 매우 비용이 많이 드는 작업으로, 종종 motion planning 시 계산 비용의 거의 90%를 차지합니다. `허용 충돌 행렬` 또는 `ACM`은 신체를 쌍으로 고려했을 때 충돌 검사가 필요한지 여부를 나타내는 바이너리 값을 인코딩합니다(이 신체는 로봇 상에 있거나 세계 상에 있을 수 있음). ACM에서 두 신체에 해당하는 값이 `true`로 설정되어 있으면, 해당 두 신체 간에 충돌 검사를 수행하지 않습니다. 예를 들어, 두 신체가 항상 충분히 멀리 떨어져서 결코 충돌할 수 없는 경우라면 충돌 검사가 필요하지 않습니다. 또는 두 신체가 기본적으로 접촉 상태에 있다면, 해당 쌍에 대해 ACM에서 충돌 검사를 비활성화해야 합니다.
