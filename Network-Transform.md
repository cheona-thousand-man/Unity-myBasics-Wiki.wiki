## 개요
`NetworkTransform` 컴포넌트는 `NetworkTRSP`에서 파생
- Unity의 게임 오브젝트에 추가하여 Transform의 위치, 회전 상태를 자동 동기화
- 선택적으로 스케일과 부모 상태 동기화 가능

### 사용법
`NetworkTransform` 컴포넌트를 `Network Object`의 루트 또는 자식에 추가하여 그 Transform의 상태 변화 복제

> 주의: 부모 동기화는 `Network Object`의 루트에 있는 `NetworkTransform` 컴포넌트에만 적용됩니다. 이는 MainTRSP를 나타내야 합니다.

### 스케일 동기화 (Sync Scale)
이 옵션을 활성화하면 `transform.localScale` 값 동기화

### 부모 동기화 (Sync Parent)
이 옵션을 활성화하면 `transform.parent` 동기화

- 부모 동기화와 관련된 몇 가지 주의사항
  - 부모 Transform에는 반드시 `NetworkBehaviour` 컴포넌트 존재(부모를 찾기 위한 `NetworkBehaviourId`를 사용)
  - `NetworkTransform`은 `Network Object`의 루트에 존재(부모 동기화는 중첩된 `Network Objects`에만 적용 / 단일 `Network Object`의 자식 구조 변경 불가)
  - 부모 Transform은 `Network Object`의 자식 Transform일 수 있음(ex) 플레이어의 손, 발 등)

### AutoAOIOverride
이 옵션을 활성화하면, 부모 Transform이 자동으로 해당 부모 `Network Object`에 대한 `AreaOfInterestOverride`를 설정
- 자식 객체가 부모 `Network Object`와 동일한 플레이어 관심 영역을 갖도록 보장
- ex) 플레이어가 오브젝트를 들고 있을 경우, 그 오브젝트는 그 플레이어의 업데이트를 받고 있는 다른 플레이어들에게만 업데이트

### Teleport()
이 메서드를 호출하면 Transform의 위치와 회전이 지정된 값으로 설정되며, Teleport 이벤트가 네트워크로 전송
- 이로 인해 이전 Tick 상태와 현재 Tick 상태 사이의 보간이 `Render()`에서 중지되고, Teleport 상태로 즉시 전환