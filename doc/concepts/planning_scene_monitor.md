---
source: https://moveit.picknik.ai/main/doc/concepts/planning_scene_monitor.html
---

# 플래닝 씬 모니터[](<planning_scene_monitor.md#planning-scene-monitor> "Link to this heading")

`플래닝 씬`은 로봇 주변 세계의 표현과 로봇 자체의 상태를 저장하는 데 사용되는 객체입니다. `플래닝 씬` 객체의 내부 상태는 일반적으로 `플래닝 씬 모니터` 컴포넌트에 의해 유지되며, 이를 통해 스레드 안전하게 상태를 읽고 쓸 수 있습니다.

특히, `move_group` 노드와 RViz 플래닝 씬 플러그인은 각각 자체 플래닝 씬 모니터(PSM)를 유지합니다. `move_group` 노드의 PSM은 토픽 `/planning_scene`를 _수신_하고, 자신의 플래닝 씬 상태를 토픽 `monitored_planning_scene`로 _게시_합니다. 후자는 RViz 플래닝 씬 플러그인에서 수신됩니다.

![../../_images/planning_scene_monitor.svg](../../_images/planning_scene_monitor.svg)

## 세계 기하 모니터[](<planning_scene_monitor.md#world-geometry-monitor> "Link to this heading")

세계 기하 모니터는 로봇의 센서(예: 라이더 또는 깊이 카메라)와 사용자 입력을 이용해 세계 기하를 구축합니다. 아래에서 설명하는 `occupancy map 모니터`를 사용하여 로봇 주변 환경의 3차원 표현을 구축하고, `planning_scene` 토픽의 정보를 활용하여 객체 정보를 추가합니다.

## 3D 인식[](<planning_scene_monitor.md#d-perception> "Link to this heading")

MoveIt에서의 3D 인식은 `occupancy map 모니터`가 담당합니다. 이 모니터는 플러그인 아키텍처를 사용하여 위 그림에 표시된 다양한 센서 입력을 처리합니다. 특히, MoveIt에는 두 가지 유형의 입력에 대한 내장 지원이 있습니다:

  * **포인트 클라우드** : `PointCloudOccupancyMapUpdater` 플러그인이 처리합니다.

  * **깊이 이미지** : `DepthImageOccupancyMapUpdater` 플러그인이 처리합니다.

참고: 사용자 정의 업데이터를 플러그인으로 추가하여 occupancy map 모니터에 통합할 수 있습니다.

## Octomap[](<planning_scene_monitor.md#octomap> "Link to this heading")

Occupancy map 모니터는 환경의 occupancy map을 유지하기 위해 [Octomap](<https://octomap.github.io/>)을 사용합니다. Octomap은 개별 셀에 대한 확률적 정보를 인코딩할 수 있지만, 현재 MoveIt에서는 이 정보를 사용하지 않습니다. Octomap은 MoveIt이 사용하는 충돌 검사 라이브러리인 FCL에 직접 전달할 수 있습니다.

### 깊이 이미지 Occupancy Map Updater[](<planning_scene_monitor.md#depth-image-occupancy-map-updater> "Link to this heading")

깊이 이미지 occupancy map 업데이터는 자체 _셀프 필터_ 를 포함합니다. 즉, 깊이 맵에서 로봇의 시각적으로 보이는 부분을 제거합니다. 이 작업은 현재 로봇 상태(로봇 상태)에 대한 정보를 사용하여 수행됩니다.
