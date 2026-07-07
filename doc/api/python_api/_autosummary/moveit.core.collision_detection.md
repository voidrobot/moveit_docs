---
source: https://moveit.picknik.ai/main/doc/api/python_api/_autosummary/moveit.core.collision_detection.html
---

# moveit.core.collision_detection[](<moveit.core.collision_detection.md#module-moveit.core.collision_detection> "이 항목으로 링크")

클래스

[`AllowedCollisionMatrix`](<moveit.core.collision_detection.md#moveit.core.collision_detection.AllowedCollisionMatrix> "moveit.core.collision_detection.AllowedCollisionMatrix") | 허용 충돌 행렬 구조의 정의입니다.  
---|---  
[`CollisionRequest`](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest> "moveit.core.collision_detection.CollisionRequest") | 충돌 검사 요청의 표현입니다.  
[`CollisionResult`](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult> "moveit.core.collision_detection.CollisionResult") | 충돌 검사 결과의 표현입니다.  
  
_class _moveit.core.collision_detection.AllowedCollisionMatrix[](<moveit.core.collision_detection.md#moveit.core.collision_detection.AllowedCollisionMatrix> "이 정의로 링크")
    

허용 충돌 행렬 구조의 정의입니다. 충돌 세계의 모든 요소는 이름을 통해 참조됩니다. 이 클래스는 허용되는 충돌과 허용되지 않는 충돌을 나타냅니다.

clear()[](<moveit.core.collision_detection.md#moveit.core.collision_detection.AllowedCollisionMatrix.clear> "이 정의로 링크")
    

허용 충돌 행렬을 초기화합니다.

get_entry()[](<moveit.core.collision_detection.md#moveit.core.collision_detection.AllowedCollisionMatrix.get_entry> "이 정의로 링크")
    

두 개체 쌍의 허용 충돌 항목을 가져옵니다.

매개변수:
    

  * **name1** (_str_) – 첫 번째 개체의 이름.

  * **name2** (_str_) – 두 번째 개체의 이름.



반환값:
    

_(bool, str)_ – 충돌이 허용되는지 여부 및 허용된 충돌의 유형.

remove_entry()[](<moveit.core.collision_detection.md#moveit.core.collision_detection.AllowedCollisionMatrix.remove_entry> "이 정의로 링크")
    

두 요소 쌍에 해당하는 항목을 제거합니다. 해당 쌍이 충돌 행렬에 존재하지 않으면 아무것도 발생하지 않습니다.

매개변수:
    

  * **name1** (_str_) – 첫 번째 개체의 이름.

  * **name2** (_str_) – 두 번째 개체의 이름.




set_entry()[](<moveit.core.collision_detection.md#moveit.core.collision_detection.AllowedCollisionMatrix.set_entry> "이 정의로 링크")
    

두 개체 간 허용 충돌 상태를 설정합니다.

매개변수:
    

  * **name1** (_str_) – 첫 번째 개체의 이름.

  * **name2** (_str_) – 두 번째 개체의 이름.

  * **allowed** (_bool_) – true이면 두 개체 간 충돌이 허용됨을 나타냅니다. false이면 두 개체 간 충돌이 허용되지 않음을 나타냅니다.




_class _moveit.core.collision_detection.CollisionRequest[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest> "이 정의로 링크")
    

충돌 검사 요청의 표현입니다.

_property _contacts[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.contacts> "이 정의로 링크")
    

접촉을 계산할지 여부를 나타냅니다.

유형:
    

bool

_property _cost[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.cost> "이 정의로 링크")
    

충돌 비용을 계산할지 여부를 나타냅니다.

유형:
    

bool

_property _distance[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.distance> "이 정의로 링크")
    

근접 거리를 계산할지 여부를 나타냅니다.

유형:
    

bool

_property _joint_model_group_name[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.joint_model_group_name> "이 정의로 링크")
    

충돌을 확인할 그룹 이름(선택 사항; 비어 있으면 전체 로봇을 대상으로 함)

유형:
    

str

_property _max_contacts[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.max_contacts> "이 정의로 링크")
    

계산할 전체 최대 접촉 수입니다.

유형:
    

int

_property _max_contacts_per_pair[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.max_contacts_per_pair> "이 정의로 링크")
    

물체 쌍당 계산할 최대 접촉 수(여러 물체가 다른 구성에서 접촉할 수 있음).

유형:
    

int

_property _max_cost_sources[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.max_cost_sources> "이 정의로 링크")
    

비용이 계산될 때, 이 값은 반환할 상위 비용 소스의 수를 정의합니다.

유형:
    

int

_property _verbose[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionRequest.verbose> "이 정의로 링크")
    

감지된 충돌에 대한 정보를 보고할지 여부를 나타내는 플래그입니다.

유형:
    

bool

_class _moveit.core.collision_detection.CollisionResult[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult> "이 정의로 링크")
    

충돌 검사 결과의 표현입니다.

_property _collision[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult.collision> "이 정의로 링크")
    

충돌이 발견되었는지 여부를 나타냅니다. true이면 충돌이 발생했으며, false이면 충돌이 발생하지 않았습니다.

유형:
    

bool

_property _contact_count[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult.contact_count> "이 정의로 링크")
    

반환된 접촉 수입니다.

유형:
    

int

_property _contacts[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult.contacts> "이 정의로 링크")
    

접촉 중인 물체 ID 쌍과 접촉 자체에 대한 정보를 반환하는 딕셔너리입니다.

유형:
    

dict

_property _cost_sources[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult.cost_sources> "이 정의로 링크")
    

계산된 비용의 개별 비용 소스입니다.

유형:
    

dict

_property _distance[](<moveit.core.collision_detection.md#moveit.core.collision_detection.CollisionResult.distance> "이 정의로 링크")
    

두 물체 사이의 가장 가까운 거리입니다.

유형:
    

float
