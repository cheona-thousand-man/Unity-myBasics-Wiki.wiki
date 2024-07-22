## 개요
Fusion에서 Peer 간의 데이터를 전송하는 주요 수단

![image](https://github.com/user-attachments/assets/e327627e-b968-4f69-87b5-5e8219d2cc0f)

### 네트워크 속성 (Neworked Properties) 
- `[Networked] 속성이 있는 NetworkBehaviour의 속성`
  - 상태 
  - 해당 값은 StateAuthority Peer에서 다른 모든 Peer로 자동으로 복제

### 원격 절차 호출 (RPC) 
- `[Rpc] 속성이 있는 NetworkBehaviour의 메서드`
  - 호출 시, 해당 메서드가 Room의 다른 Peer에서 실행
  - 이는 근본적으로 Message Wrapper이며 큰 Payuload 사용 금지

### 데이터 스트리밍 (Data Streaming)
- RPC를 통해 동기화하기에는 너무 큰(Payload) 데이터는 Fusion의 데이터 스트리밍 API를 사용하여 전송
- 데이터를 자동으로 더 작은 조각으로 나누고 대상 Peer에서 다시 조립

### 플레이어 입력 (Player Input) 
##### 서버 클라이언트 모드에만 관련이 있으며 공유 서버 모드에서는 사용되지 않음
- `INetworkRunnerCallbacks.OnInput 콜백`
  - 매 Tick마다 수집된 입력은 서버로 복제
  - 이러한 입력은 버퍼에 저장되어 각 Tick 시뮬레이션에서 사용
  - 입력은 `FixedUpdateNetwork` 내에서 `GetInput 메서드`를 사용하여 획득(해당 네트워크 객체의 입력 권한에 의해 제공된 입력을 반환)