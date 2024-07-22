## 개요
- 플레이어가 만든 맵과 같이 많은 양의 데이터를 네트워크를 통해 전송해야 할 경우 
  - **`부적합`** 네트워크 속성(Networked Properties), 원격 프로시저 호출(Remote Procedure Calls, RPCs)
  - **`적합`** Fusion의 데이터 스트리밍 API 사용

- `NetworkRunner`의 `SendReliableDataToPlayer`와 `SendReliableDataToServer` 메서드를 사용하여 큰 바이트 배열 전송
```C#
// 전송해야 할 큰 데이터
byte[] largeData = new byte[10000];

// 데이터를 위한 고유 키로 4개의 숫자를 제공
var key = ReliableKey.FromInts(42, 0, 0, 0);

// 공유 모드에서 또는 서버/호스트로 플레이어에게 데이터 전송
runner.SendReliableDataToPlayer(playerRef, key, largeData);

// 클라이언트로서 서버/호스트에 데이터 전송
runner.SendReliableDataToServer(key, largeData);
```
1. 데이터는 여러 조각으로 나누어져서 서버/대상 클라이언트로 스트리밍된 후 재조립
2. 전체 데이터가 수신되면, INetworkRunnerCallbacks.OnReliableDataReceived 콜백 호출   

- 데이터 전송 상태를 추적하기 위한 별도의 콜백 제공

```C#
public void OnReliableDataReceived(NetworkRunner runner, PlayerRef player, ReliableKey key, ArraySegment<byte> data) { }

public void OnReliableDataProgress(NetworkRunner runner, PlayerRef player, ReliableKey key, float progress) { }
```
여러 데이터 집합을 병렬로 스트리밍할 수 있으며, 각 데이터 집합은 16바이트의 키(네 개의 int 또는 두 개의 ulong으로 생성됨)로 식별