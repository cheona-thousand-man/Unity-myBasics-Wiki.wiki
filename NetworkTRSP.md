## 개요
`NetworkTRSP`는 모든 Transform 및 Rigidbody 동기화 컴포넌트가 Fusion의 관심 영역 시스템(Area Of Interest)과 호환되도록 필요한 처리를 구현하는 추상 기본 컴포넌트

### 사용법
- `NetworkTRSP`는 모든 Fusion Transform 및 Rigidbody 동기화 컴포넌트(예: `NetworkTransform`, `NetworkRigidbody`)의 기본 클래스
- 관심 영역(AOI) 처리를 지원하거나 미래의 사용자 정의 Shared Server 플러그인과 호환되도록 필요한 사용자 정의 동기화 컴포넌트의 기본 클래스로 사용

### TRSP 정의
TRSP는 Translate(변환), Rotation(회전), Scale(스케일), Parent(부모)의 약어
- `Translate` 위치(Position)
- `Rotation` 회전
- `Scale` 스케일
- `Parent` 부모

### IsMainTRSP
- **`IsMainTRSP`** `NetworkTRSP`가 `NetworkObject`와 동일한 GameObject의 Transform에 있을 경우 true 반환 (`NetworkTRSP`가 `NetworkObject` 자체의 위치 값을 나타냄) 
  - 해당 `NetworkObject`의 관심 영역(AOI)을 결정하는 데 사용
- `NetworkTRSP`가 자식 GameObject에 있을 경우(예: 손이나 머리) false 반환 
  - `NetworkObject`의 World location을 나타내지 않기 때문

### SetAreaOfInterestOverride() 메서드
`SetAreaOfInterestOverride()` 메서드는 `NetworkTRSP` 파생 컴포넌트(예: `NetworkTransform` 또는 `NetworkRigidbody3D`)가 자신의 위치 데이터 대신 다른 `NetworkObject`의 위치를 사용하여 관심 영역(Area Of Interest)을 결정하도록 지원   
![image](https://github.com/user-attachments/assets/09bf19ee-8234-4e1c-860a-d467a85108cc)

- `NetworkObject`가 다른 `NetworkObject`를 AOI 프록시(proxy)로 지정 
  - 플레이어가 `NetworkObject`를 집어 들고 손에 들고 있을 때, 이 `NetworkObject`의 관심 영역 오버라이드를 플레이어로 지정 권장 
  - 들고 있는 객체가 이제 자신의 로컬 위치를 보고 있으며, 이는 AOI 처리에 유효하지 않기 때문