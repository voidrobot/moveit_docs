---
source: https://moveit.picknik.ai/main/doc/concepts/trajectory_processing.html
---

# 트랙터리 처리[](<trajectory_processing.md#trajectory-processing> "링크 복사하기")

## 시간 매개변수화[](<trajectory_processing.md#time-parameterization> "링크 복사하기")

Motion 플래너는 일반적으로 “경로”만 생성하며, 즉 경로와 관련된 타이밍 정보가 없습니다. MoveIt에는 이러한 경로를 작업하고 개별 관절에 부과된 최대 속도 및 가속도 한도를 고려하여 적절히 시간 매개변수화된 트랙터리를 생성할 수 있는 여러 [트랙터리 처리](<../../api/html/namespacetrajectory__processing.html>) 알고리즘이 포함되어 있습니다. 이러한 한도는 각 로봇에 대해 지정된 특수 `joint_limits.yaml` 구성 파일에서 읽어옵니다. 이 구성 파일은 선택 사항이며, URDF의 속도 또는 가속도 한도를 대체합니다. 2023년 1월 기준으로 권장되는 알고리즘은 [TimeOptimalTrajectoryGeneration](<../../api/html/classtrajectory__processing_1_1TimeOptimalTrajectoryGeneration.html>) (TOTG)입니다. 이 알고리즘의 주의 사항은 로봇이 정지 상태에서 시작하고 정지 상태에서 끝나야 한다는 것입니다. 기본적으로 TOTG 타임스텝은 0.1초입니다.
