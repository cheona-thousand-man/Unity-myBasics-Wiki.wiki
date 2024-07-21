## 개요
- NetworkObject 컴포넌트를 가진 GameObject
- 룸(Room) 내에서 단일 네트워크 엔티티
- Spawning이나 Scene Object 로딩으로 생성

### 1. NetworkId
- **NetworkId** 서버에서 NetworkObject 컴포넌트에 할당하는 Room 내 고유 정수 식별자
- 모든 Peer 간 일관성 / 네트워크에서 Object 참조에 사용

### 2. Spawning Network Objects
Object가 서버에 생성되고, Network Object & State가 연관된 모든 Peer에게 복제
- **Runner.Spawn() 호출** 
  - NetworkObject 컴포넌트가 있는 GameObject 생성
  - Spawn 액션이 네트워크에 복제
  - _(Runner.StartGame()에 전달된)_ **INetworkObjectProvider** 인스턴스화 된 Prefab, 기존 객체 복제, 코드로 새로운 사용자 Object 생성, Pool에서 객체 가져오기 등 spawned Object 구현 포함
- **Network Object가 포함된 Scene 로드**   

#### A. Runner.Spawn()으로 NetworkObject 생성
- [Host Mode] 서버에서만 호출
- [Shared Mode] 생성된 객체의 상태 권한을 가질 클라이언트에서 호출
- **호출 시,**
  - 지정된 Prefab 인스턴스화
  - NetworkObject 컴포넌트 NetworkRunner에 연결
  - 연관된 모든 Client에 복제

#### B. Prefab / Object Table
- Prefab의 네트워크 Spawn을 위해서는 Fusion에 등록 필요
  - 일반적으로 Fusion toolset에서 Prefab 자동 감지/등록
  - Unity Inspector에서 NetworkProjectConfig에서 **Rebuild Object Table**을 눌러 감지 작업 수동 트리거

#### C. 런타임 시 NetworkBehaviour 추가/제거
- Network Object Spawn 이후 NetworkBehaviour 추가/제거 불가
- Spawn 이전 NetworkBehaviour을 런타임에서 추가/제거 가능
  - NetworkObject 네트워킹 사용 준비(bake)
    - NetworkBehaviour 유효성 검사
    - Rpc 및 콜백 등록
    - 네트워킹 데이터 구조 생성
    - Prefab 정보 저장
  - INetworkObjectProvider 구현을 통해 인스턴스화

### 3. Scene Network Object 로드
- **ISceneManager 인스턴스로 Scene 로드**
  - Scene 내 활성화된 NetworkObject 서버(Server Mode) or 마스터 클라이언트(Shared Mode)에 첨부
  - [Server/Master Client] 각 Scene Object에 할당된 NetworkId가 모든 Client에 전달
  - [Client] 로드된 Scene Objcet 첨부 & NetworkId 할당

### 4. 첨부(Attaching)
- **Attaching** when NetworkObject Spawn or Load with Scene 
  - Network Object에 NetworkId 할당
  - NetwrokBehaviour 컴포넌트의 네트워크 속성을 위한 메모리 할당
  - 모든 관련된 NerworkBehaviour를 초기화 하는 과정
- **After attaching**
  - Network Object는 모든 자식 NetworkBehaviour에서 Spawned() 호출
  - 이후 Network Object 유효함 → 네트워크 속성 / Rpc 메서드 접근 가능
  - FixedUpdateNetwork() / Render() 같은 모든 관련 이벤트 메서드&인터페이스 호출 시작