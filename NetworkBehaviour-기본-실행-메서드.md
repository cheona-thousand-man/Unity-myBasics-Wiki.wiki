## 스크립트 시작 메서드
### 1. Awake()
- 게임 오브젝트가 활성화되면 제일 먼저 호출됩니다.
- **순서** Awake()는 스크립트가 로드되면 즉시 호출됩니다.
### 2. Start()
- Awake() 다음에 호출되며, 초기화에 사용됩니다.
- **순서** Awake() 이후, Start()가 호출됩니다.

## 네트워크 메서드
### 1. OnNetworkSpawn()
- **설명** 네트워크 오브젝트가 스폰될 때 호출됩니다. 이 메서드는 오브젝트가 네트워크에서 처음 활성화되었을 때 초기화 작업을 수행하는 데 사용됩니다.
- **사용 예** 오브젝트 초기화, 네트워크 변수 설정 등
```
public override void OnNetworkSpawn()
{
    base.OnNetworkSpawn();
    // 초기화 코드
}
```
### 2. OnNetworkDespawn()
- **설명** 네트워크 오브젝트가 디스폰될 때 호출됩니다. 네트워크 오브젝트가 네트워크에서 비활성화될 때 정리 작업을 수행하는 데 사용됩니다.
- **사용 예** 오브젝트 정리, 이벤트 핸들러 해제 등
```
public override void OnNetworkDespawn()
{
    base.OnNetworkDespawn();
    // 정리 코드
}
```
### 3. OnGainedOwnership()
- **설명** 클라이언트가 네트워크 오브젝트의 소유권을 획득할 때 호출됩니다. 이 메서드는 클라이언트가 오브젝트의 소유권을 얻었을 때 특정 작업을 수행하는 데 사용됩니다.
- **사용 예** 오브젝트 조작 권한 부여, UI 업데이트 등.
```
public override void OnGainedOwnership()
{
    base.OnGainedOwnership();
    // 소유권 획득 처리 코드
}
```
### 4. OnLostOwnership()
- **설명** 클라이언트가 네트워크 오브젝트의 소유권을 잃을 때 호출됩니다. 이 메서드는 클라이언트가 오브젝트의 소유권을 잃었을 때 특정 작업을 수행하는 데 사용됩니다.
- **사용 예** 오브젝트 조작 권한 해제, UI 업데이트 등.
```
public override void OnLostOwnership()
{
    base.OnLostOwnership();
    // 소유권 상실 처리 코드
}
```
### 5. OnNetworkObjectParentChanged()
- **설명** 네트워크 오브젝트의 부모가 변경될 때 호출됩니다. 이 메서드는 오브젝트 계층 구조 변경을 처리하는 데 사용됩니다.
- **사용 예** 부모-자식 관계 업데이트, 위치 재조정 등.
```
public override void OnNetworkObjectParentChanged(NetworkObject parentNetworkObject)
{
    base.OnNetworkObjectParentChanged(parentNetworkObject);
    // 부모 변경 처리 코드
}
```
### 6. OnNetworkBehaviourDestroyed()
- **설명** NetworkBehaviour가 파괴될 때 호출됩니다. 이 메서드는 NetworkBehaviour가 네트워크 오브젝트에서 제거되기 전에 특정 작업을 수행하는 데 사용됩니다.
- **사용 예** 자원 해제, 이벤트 핸들러 해제 등.
```
protected override void OnNetworkBehaviourDestroyed()
{
    base.OnNetworkBehaviourDestroyed();
    // 파괴 처리 코드
}
```

## 업데이트 메서드
### 1. Update()
- **설명** Unity의 일반적인 Update() 메서드로, 매 프레임 호출됩니다. 게임 로직 업데이트를 처리하는 데 사용됩니다.
- **사용 예** 입력 처리, 상태 업데이트 등
```
void Update()
{
    // 매 프레임 처리 코드
}
```
### 2. FixedUpdate()
- **설명** Unity의 FixedUpdate() 메서드로, 고정된 시간 간격으로 호출됩니다. 주로 물리 연산을 처리하는 데 사용됩니다.
- **사용 예** 물리 연산, 힘 적용 등.
```
void FixedUpdate()
{
    // 고정된 시간 간격으로 처리할 코드
}
```
### 3. LateUpdate()
- **설명** Unity의 LateUpdate() 메서드로, 매 프레임의 마지막에 호출됩니다. 주로 프레임의 마지막에 처리해야 할 작업에 사용됩니다.
- **사용 예** 카메라 추적, 애니메이션 후처리 등.
```
void LateUpdate()
{
    // 프레임 마지막에 처리할 코드
}
```

## 메서드 간 실행 순서
- **초기화 단계** Awake() -> Start()
- **(초기화 이후)프레임마다 호출** Update() -> FixedUpdate() -> LateUpdate()
- **네트워크 관련 이벤트** OnNetworkSpawn(), OnNetworkDespawn(), OnGainedOwnership(), OnLostOwnership(), OnNetworkObjectParentChanged(), OnNetworkBehaviourDestroyed()
> 초기화 단계 / 네트워크 이벤트(OnNetworkSpawn()등) 간 실행순서가 강제되지 않기 때문에, 이 부분에서 초기화/동기화 작업 시 주의