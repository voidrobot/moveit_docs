---
source: https://moveit.picknik.ai/main/doc/how_to_guides/trac_ik/trac_ik_tutorial.html
---

# TRAC-IK 운동학 솔버[](<trac_ik_tutorial.md#trac-ik-kinematics-solver> "링크 이동")

[TRAC-IK](<https://bitbucket.org/traclabs/trac_ik>)은 TRACLabs에서 개발한 역운동학 솔버로, 두 가지 IK 구현을 스레딩을 통해 결합하여 일반적인 오픈소스 IK 솔버보다 더 신뢰성 있는 솔루션을 달성합니다. 그들의 문서에 따르면:

> (TRAC-IK)는 KDL의 인기 있는 역자코비안 방법에 대한 대안적인 역운동학 솔버를 제공합니다. 구체적으로, KDL의 수렴 알고리즘은 뉴턴 방법을 기반으로 하며, 이는 관절 한계가 있는 환경(많은 로봇 플랫폼에서 흔함)에서 잘 작동하지 않습니다. TRAC-IK는 두 가지 IK 구현을 동시에 실행합니다. 하나는 KDL의 뉴턴 기반 수렴 알고리즘의 간단한 확장으로, 관절 한계로 인한 국소 최소값을 감지하고 무작위 점프를 통해 이를 완화합니다. 두 번째는 SQP(순차적 2차 계획법) 비선형 최적화 접근 방식으로, 관절 한계를 더 잘 처리하는 준뉴턴 방법을 사용합니다. 기본적으로, 이 알고리즘 중 하나가 수렴하여 답을 찾으면 IK 탐색이 즉시 반환됩니다. 거리와 조작성 같은 보조 제약 조건도 제공되어 "최적의" IK 솔루션을 받을 수 있습니다.

패키지 [trac_ik_kinematics_plugin](<https://bitbucket.org/traclabs/trac_ik/src/rolling/trac_ik_kinematics_plugin/>)은 기본 KDL 솔버를 대체할 수 있는 `KinematicsBase` MoveIt 인터페이스를 제공합니다. 현재, 모방 조인트는 _지원되지_ 않습니다.

## 설치[](<trac_ik_tutorial.md#install> "링크 이동")

TRAC-IK 저장소의 `rolling` 브랜치는 최신 ROS 2 구현을 가지고 있지만, 바이너리로도 제공됩니다.

소스 코드를 빌드하고 싶다면, ROS 2 워크스페이스로 이동하세요. 예를 들어 `~/moveit2_ws`처럼 말입니다.
    
    
    cd ~/moveit2_ws/src
    git clone -b rolling https://bitbucket.org/traclabs/trac_ik.git
    

## 사용법[](<trac_ik_tutorial.md#usage> "링크 이동")

  * 로봇에 대해 생성된 MoveIt [kinematics.yaml](<../../examples/kinematics_configuration/kinematics_configuration_tutorial.md>) 파일을 찾으세요.

  * `kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin` (또는 유사한 표현)을 `kinematics_solver: trac_ik_kinematics_plugin/TRAC_IKKinematicsPlugin`로 교체하세요.

  * 해당 패키지의 `package.xml` 파일에 `<depend>trac_ik_kinematics_plugin</depend>` 태그가 추가되어 있는지 확인하세요.

  * 원한다면 매개변수를 설정하세요:

    * **kinematics_solver_timeout** (초 단위 타임아웃, 예: `0.005`) 및 **position_only_ik** **지원됩니다**.

    * **solve_type**은 `Speed`, `Distance`, `Manip1`, `Manip2`일 수 있습니다(자세한 내용은 아래 참조). 기본값은 `Speed`입니다.

    * **epsilon**은 유효한 솔루션을 판단하는 데 사용되는 카르테시안 오차 거리입니다. 기본값은 `1e-5`입니다.

    * **kinematics_solver_attempts** 매개변수는 불필요합니다: KDL과 달리, TRAC-IK 솔버는 멈췄을 때 이미 재시작을 수행하기 때문입니다.

    * **kinematics_solver_search_resolution**은 여기에서는 적용되지 않습니다.




[trac_ik_lib](<https://bitbucket.org/traclabs/trac_ik/src/rolling/trac_ik_lib/>) 패키지 문서(약간의 수정 적용)에서 솔브 타입 파라미터에 대한 몇 가지 정보를 제공합니다:

>   * `Speed`: 매우 빠르게 첫 번째로 찾은 솔루션을 반환합니다.
> 
>   * `Distance`: 전체 타임아웃 동안 실행한 후, 시드로부터의 제곱합 오차(SSE)를 최소화하는 솔루션을 반환합니다.
> 
>   * `Manip1`: 전체 타임아웃 동안 실행한 후, `sqrt(det(J*J^T))`(즉, 야코비안의 특이값의 곱)을 최대화하는 솔루션을 반환합니다.
> 
>   * `Manip2`: 전체 타임아웃 동안 실행한 후, 야코비안의 최소 특이값과 최대 특이값의 비율을 최소화하는 솔루션을 반환합니다.
> 
> 

