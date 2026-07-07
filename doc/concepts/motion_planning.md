---
source: https://moveit.picknik.ai/main/doc/concepts/motion_planning.html
---

# 모션 플래닝[](<motion_planning.md#motion-planning> "링크 이동")

## 모션 플래닝 플러그인[](<motion_planning.md#the-motion-planning-plugin> "링크 이동")

MoveIt은 **플러그인 인터페이스**를 통해 모션 플래너와 작업합니다. 이를 통해 MoveIt은 여러 라이브러리의 다양한 모션 플래너와 통신하고 사용할 수 있어, MoveIt이 쉽게 확장 가능하도록 설계되었습니다. 모션 플래너와의 인터페이스는 `move_group` 노드가 제공하는 ROS 액션 또는 서비스를 통해 이루어집니다. `move_group`의 기본 모션 플래너는 MoveIt Setup Assistant를 통해 OMPL과 MoveIt의 OMPL 인터페이스를 사용하여 구성됩니다. 기본적으로 제공되는 다른 플래너로는 Pilz 산업 모션 플래너와 CHOMP가 있습니다.

## 모션 플래닝 요청[](<motion_planning.md#the-motion-plan-request> "링크 이동")

모션 플래닝 요청은 모션 플래너가 수행할 동작을 지정합니다. 일반적으로 모션 플래너에게 관절 공간에서 팔을 다른 위치로 이동시키거나, 엔드 이펙터를 새로운 자세로 이동시키도록 요청합니다. 충돌은 기본적으로 확인됩니다(자기 충돌 및 연결된 객체 포함). 또한 `planning_pipeline` 및 `planner_id` 매개변수를 통해 플래너를 지정하고, 모션 플래너가 확인해야 할 제약 조건을 설정할 수 있습니다. MoveIt에서 제공하는 내장 제약 조건은 다음과 같은 **운동학적 제약 조건**입니다:

  * **위치 제약 조건** : 링크의 위치를 공간의 특정 영역 내로 제한합니다.
  * **방향 제약 조건** : 링크의 방향을 지정된 롤, 피치 또는 요 한도 내로 제한합니다.
  * **시야 제약 조건** : 링크의 특정 지점을 특정 센서의 시야 콘 내로 제한합니다.
  * **관절 제약 조건** : 관절을 두 값 사이로 제한합니다.
  * **사용자 지정 제약 조건** : 사용자 정의 콜백을 통해 직접 제약 조건을 지정할 수도 있습니다.




## 모션 플래닝 결과[](<motion_planning.md#the-motion-plan-result> "링크 이동")

**move_group** 노드는 모션 플래닝 요청에 응답하여 원하는 궤적을 생성합니다. 이 궤적은 팔(또는 관절 그룹)을 원하는 위치로 이동시킵니다. **move_group**의 출력이 궤적이지 단지 경로가 아니라는 점을 주의해야 합니다. **move_group**은 지정된 최대 속도와 가속도(있는 경우)를 사용하여 관절 수준에서 속도 및 가속도 제약을 준수하는 궤적을 생성합니다.

## 모션 플래닝 어댑터[](<motion_planning.md#motion-planning-adapters> "링크 이동")

![../../_images/motion_planner.png](../../_images/motion_planner.png)

완전한 모션 플래닝 파이프라인은 모션 플래너와 **플래닝 요청 어댑터**(Planning Request Adapter)라고 하는 다른 구성 요소들을 연결합니다. 플래닝 요청 어댑터는 모션 플래닝 요청의 사전 처리 및 응답의 사후 처리를 가능하게 합니다. 사전 처리는 예를 들어 로봇의 시작 상태가 지정된 관절 한계 바깥쪽에 약간 위치해 있는 상황에서 유용합니다. 사후 처리는 예를 들어 로봇을 위한 경로를 시간 매개변수가 있는 궤적으로 변환하는 작업 등에 필요합니다. MoveIt은 각각 매우 특정 기능을 수행하는 기본 모션 플래닝 어댑터 세트를 제공합니다.

### CheckStartStateBounds[](<motion_planning.md#checkstartstatebounds> "링크 이동")

시작 상태 한계 수정 어댑터는 시작 상태를 URDF에 지정된 관절 한계 내로 수정합니다. 이 어댑터가 필요한 경우는 물리적 로봇의 관절 한계가 제대로 구성되지 않았을 때 발생합니다. 로봇은 그 결과 하나 이상의 관절이 관절 한계를 약간 벗어나 있는 구성에 도달할 수 있습니다. 이 경우, 모션 플래너는 시작 상태가 관절 한계 바깥쪽에 있다고 판단하여 계획을 세울 수 없습니다. “CheckStartStateBounds” 플래닝 요청 어댑터는 시작 상태를 관절 한계로 이동시켜 “수정”합니다. 그러나 이는 항상 올바른 해결책은 아닙니다. 예를 들어 관절이 관절 한계를 크게 벗어난 경우에는 적절하지 않습니다. 어댑터의 매개변수 중 하나는 관절이 한계를 얼마나 벗어났을 때 “수정 가능”한 것으로 간주할지를 지정합니다.

### ValidateWorkspaceBounds[](<motion_planning.md#validateworkspacebounds> "링크 이동")

작업 공간 한계 수정 어댑터는 기본 작업 공간을 계획용으로 지정합니다: 10m x 10m x 10m 크기의 큐브입니다. 이 작업 공간은 플래닝 요청에 해당 필드가 채워지지 않았을 때에만 지정됩니다.

### CheckStartStateCollision[](<motion_planning.md#checkstartstatecollision> "링크 이동")

시작 상태 충돌 수정 어댑터는 지정된 구성(충돌 상태)에서 충돌이 없는 새로운 구성을 근처에서 샘플링하려고 시도합니다. 이때 관절 값을 소량 disturbances(摂동)하여 탐색합니다. disturbance의 양은 **jiggle_fraction** 매개변수로 제어되며, 이는 관总的 운동 범위의 백분율로 표현됩니다. 이 어댑터의 다른 매개변수는 포기하기 전에 어댑터가 샘플링할 랜덤 disturbances의 횟수를 지정합니다.

### AddTimeParameterization[](<motion_planning.md#addtimeparameterization> "링크 이동")

모션 플래너는 일반적으로 “운동학적 경로”를 생성합니다. 즉, 속도 또는 가속도 제약을 따르지 않고 시간 매개변수가 없는 경로를 말합니다. 이 어댑터는 속도 및 가속도 제약을 적용하여 모션 플래닝 결과를 “시간 매개변수화”합니다.

### ResolveConstraintFrames[](<motion_planning.md#resolveconstraintframes> "링크 이동")

목표 제약 조건은 하위 프레임(예: 객체 `cup`의 하위 프레임인 `cup/handle`에서의姿勢 목표)을 사용하여 설정할 수 있습니다. 이 어댑터는 제약 조건의 프레임을 객체 또는 로봇 프레임(예: `cup`)으로 변경합니다.

## OMPL[](<motion_planning.md#ompl> "링크 이동")

OMPL(Open Motion Planning Library)은 주로 무작위화 기반 모션 플래너를 구현하는 오픈소스 모션 플래닝 라이브러리입니다. MoveIt은 OMPL과 직접 통합되어, 해당 라이브러리의 모션 플래너를 기본/주요 플래너 세트로 사용합니다. OMPL의 플래너는 추상적입니다. 즉, OMPL에는 로봇의 개념이 없습니다. 대신, MoveIt은 OMPL을 구성하고 로봇 분야의 문제를 다룰 수 있는 백엔드를 OMPL에 제공합니다.
