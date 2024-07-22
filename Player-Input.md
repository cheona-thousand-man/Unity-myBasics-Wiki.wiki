## 개요
- Fusion은 
  - 매 Tick마다 플레이어 입력을 수집
  - 입력 데이터를 히스토리 버퍼에 저장
  - 데이터를 서버에 자동으로 복제하는 메커니즘 제공
- 이 메커니즘은 주로 클라이언트 측 예측(client-side prediction)을 가능하게 하기 위해 제공
  - Tick 입력(Tick Inputs)은 Tick 시뮬레이션(FixedUpdateNetwork())에서 사용
  - 입력 권한(HasInputAuthority)이 있는 클라이언트와 서버 모두에서 일관된 결과 생성
  - 클라이언트의 히스토리 버퍼는 Tick의 재시뮬레이션에 사용

### Input Struct 정의
- **제약 사항**
  - INetworkInput을 상속
  - 원시 타입 및 구조체만 포함
  - Input Struct 및 포함된 모든 구조체는 최상위 구조체(즉, 클래스에 중첩X)
  - boolean 값은 bool 대신 NetworkBool을 사용   
(C#은 플랫폼 간 boolean의 크기에 대해 일관성을 보장하지 않으므로, NetworkBool을 사용해 직렬화)

```C#
public struct MyInput : INetworkedInput {
    public Vector3 aimDirection;
}
```

#### Buttons
버튼 클릭을 INetworkInput 구조체에 저장하는 wrapper를 제공

- Input Struct에 버튼 추가 방법
  - 버튼을 위한 열거형(enum) 생성 (중요: 열거형은 명시적으로 정의되어야 하며 0부터 시작)
  - INetworkedInput에 NetworkButtons 변수 추가
```C#
enum MyButtons {
    Forward = 0,
    Backward = 1,
    Left = 2,
    Right = 3,
    Jump = 4
}

public struct MyInput : INetworkInput {
    public NetworkButtons buttons;
    public Vector3 aimDirection;
}
```
- NetworkButtons 변수에서 값을 직접 할당하고 읽는 데 사용 가능한 API
  - **void Set(int button, bool state)** 버튼의 열거형 값과 그 상태(pressed = true, not pressed = false) 전달
  - **bool IsSet(int button)** 버튼의 열거형 값을 전달하고 해당 불리언 상태를 반환
> `NetworkButtons 타입`은 상태를 저장하지 않으므로 버튼의 이전 상태를 추적하기 위해 [Networked] 버전을 만들어야 합니다.
```C#
public class PlayerInputConsumerExample : NetworkBehaviour {
    [Networked] public NetworkButtons ButtonsPrevious { get; set; }

    // 자세한 코드는 아래의 GetInput() 섹션을 참조하세요.
}
```
- `NetworkButtons GetPressed(NetworkButtons previous)` 방금 눌린 버튼의 값 반환
- `NetworkButtons GetReleased(NetworkButtons previous)` 방금 해제된 버튼의 값 반환
- `(NetworkButtons, NetworkButtons) GetPressedOrReleased(NetworkButtons previous)` 방금 눌린 버튼과 해제된 버튼의 값을 touple로 반환
> 중요: 버튼 값을 할당할 때는 `Input.GetKey()`를 사용해야 합니다. `Input.GetKeyDown()` 또는 `Input.GetKeyUp()`는 Fusion Tick과 동기화되지 않으므로 무시될 수 있습니다.

### Poll Input 
- Fusion은 로컬 클라이언트에서 input polling하고, 미리 정의된 입력 구조체에 데이터 삽입
- Fusion Runner는 단일 입력 구조체만 추적하므로, input polling을 한 곳에서 구현하도록 권장
  - Fusion Runner는 `INetworkRunnerCallbacks.OnInput()` 메서드를 호출하여 input polling
  - `OnInput()`의 구현은 `INetworkInput을 상속받는 구조체`에 선택한 데이터 삽입 
  - `채워진 구조체`는 제공된 `NetworkInput`에 대해 `Set() 호출`을 통해 Fusion에 반환

> 중요
1. 여러 폴링 site가 있으면 마지막 input struct 버전만 유지
2. 입력은 로컬에서만 폴링(모든 모드)

#### SimulationBehaviour / NetworkBehaviour
- `OnInput()`을 `SimulationBehaviour` 또는 `NetworkBehaviour` 컴포넌트에서 사용하려면, 
  - `INetworkRunnerCallbacks` 인터페이스 구현
  - `NetworkRunner.AddCallbacks()`를 호출하여 콜백을 Loacl Runner에 등록
```C#
public class InputProvider : SimulationBehaviour, INetworkRunnerCallbacks {
    public void OnEnable(){
        if(Runner != null){
           Runner.AddCallbacks(this);
        }
    }

    public void OnInput(NetworkRunner runner, NetworkInput input) {
        var myInput = new MyInput();

        myInput.Buttons.Set(MyButtons.Forward, Input.GetKey(KeyCode.W));
        myInput.Buttons.Set(MyButtons.Backward, Input.GetKey(KeyCode.S));
        myInput.Buttons.Set(MyButtons.Left, Input.GetKey(KeyCode.A));
        myInput.Buttons.Set(MyButtons.Right, Input.GetKey(KeyCode.D));
        myInput.Buttons.Set(MyButtons.Jump, Input.GetKey(KeyCode.Space));

        input.Set(myInput);
    }

    public void OnDisable(){
        if(Runner != null){
            Runner.RemoveCallbacks(this);
        }
    }
}
```
#### MonoBehaviour 및 Pure C# 스크립트
- `일반 C# 스크립트` 또는 `MonoBehaviour`에서 입력을 폴링하려면,
  - `INetworkRunnerCallbacks` 및 `OnInput()` 구현
  - `NetworkRunner`에 스크립트를 등록하고 `AddCallbacks()` 호출
```C#
public class InputProvider : MonoBehaviour, INetworkRunnerCallbacks {
    public void OnEnable(){
        var myNetworkRunner = FindObjectOfType<NetworkRunner>();
        myNetworkRunner.AddCallbacks(this);
    }

    public void OnInput(NetworkRunner runner, NetworkInput input) {
        // 위의 SimulationBehaviour 및 NetworkBehaviour와 동일
    }

    public void OnDisable(){
        var myNetworkRunner = FindObjectOfType<NetworkRunner>();
        myNetworkRunner.RemoveCallbacks(this);
    }
}
```
#### Unity New Input System
- 프로세스는 동일하지만 입력 액션에서 오는 입력 수집
  - 입력 액션을 생성하고 원하는 버튼을 정의한 후 C# 클래스를 생성하고 코드에서 인스턴스를 생성 
  - `PlayerInput` 클래스의 이벤트를 사용 or
  - 입력을 로컬 캐시에 저장하여 `OnInput()`에서 사용
```C#
public class InputProvider : SimulationBehaviour, INetworkRunnerCallbacks {
    private PlayerActionMap _playerActionMap = new PlayerActionMap();

    public void OnEnable(){
        if(Runner != null){
            _playerActionMap.Player.Enable();
            Runner.AddCallbacks(this);
        }
    }

    public void OnInput(NetworkRunner runner, NetworkInput input) {
        var myInput = new MyInput();
        var playerActions = _playerActionMap.Player;

        myInput.buttons.Set(MyButtons.Jump, playerActions.Jump.IsPressed());

        input.Set(myInput);
    }

    public void OnDisable(){
        if(Runner != null){
            _playerActionMap.Player.Disable();
            Runner.RemoveCallbacks(this);
        }
    }
}
```

#### 낮은 Tick 속도에서 input polling
- Unity의 Update 함수를 사용하여 구조체에 기록된 입력을 누적하고 나중에 사용 가능
- OnInput에서 이 구조체를 읽고 `input.Set()` 호출을 통해 Fusion에 적절하게 전송한 다음, 다음 Tick을 위해 구조체 재설정
```C#
public class InputProvider : SimulationBehaviour, INetworkRunnerCallbacks {
    MyInput myInput = new MyInput();

    public void OnEnable() {
        if(Runner != null) {
            Runner.AddCallbacks(this);
        }
    }

    public void Update() {
        if (Input.GetMouseButtonDown(0)) {
            myInput.Buttons.Set(MyButtons.Attack, true);
        }

        if (Input.GetKeyDown(KeyCode.Space)) {
            myInput.Buttons.Set(MyButtons.Jump, true);
        }
    }

    public void OnInput(NetworkRunner runner, NetworkInput input) {
        input.Set(myInput);
        myInput = default;
    }
}
```

#### UI와 함께 input polling
- UI와 함께 입력을 폴링할 때는 위와 동일한 로직 수행
  - UI를 통해 호출된 `메서드`에서 `NetworkButton`을 설정하고, `OnInput`에서 읽고 재설정

### Read Input
- 입력은 시뮬레이션에 의해 읽혀서 현재 네트워크 상태를 새 상태로 수정
- Fusion은 입력 구조체를 네트워크를 통해 동기화
- 입력 권한(Input Authority) 및 상태 권한(State Authority)이 있는 클라이언트 및 호스트에게 사용 가능

> 주의: 플레이어 입력은 입력 권한과 상태 권한이 있는 클라이언트와 호스트에서만 사용 가능합니다. 
- [Host Mode/Server Mode] 입력이 특정 플레이어와 호스트/서버 시뮬레이션에만 사용 가능
- [Shared Mode] 로컬 시뮬레이션만 입력을 사용 가능 
- 입력은 클라이언트 간에 (자동) 공유X

#### GetInput()
1. `GetInput(out T input)`을 호출하여 Input struct 가져옴 
2. `입력 권한이 있는 네트워크 동작`(예: 플레이어 이동을 제어하는 구성 요소)의 `FixedUpdateNetwork()`에서 호출 필요

- GetInput() 호출은 다음과 같은 경우 false 반환
 - 클라이언트가 상태 권한 또는 입력 권한이 없는 경우
 - 시뮬레이션에서 요청한 입력 유형이 존재하지 않는 경우

- Game Mode 별 정보
  - [Host Mode/Server Mode] 주어진 Tick에 대한 입력이 특정 플레이어와 호스트/서버 시뮬레이션에만 제공(플레이어 간 공유X)
  - [Shared Mode]
    - `OnInput()`, `GetInput()` 패턴 권장
    - 로컬 시뮬레이션만 로컬 플레이어 입력에 접근 가능(플레이어간 공유X)
```C#
using Fusion;
using UnityEngine;

public class PlayerInputConsumerExample : NetworkBehaviour {
    [Networked] public NetworkButtons ButtonsPrevious { get; set; }

    public override void FixedUpdateNetwork() {
        if (GetInput<MyInput>(out var input) == false) return;

        var pressed = input.Buttons.GetPressed(ButtonsPrevious);
        var released = input.Buttons.GetReleased(ButtonsPrevious);

        ButtonsPrevious = input.Buttons;

        var vector = default(Vector3);

        if (input.Buttons.IsSet(MyButtons.Forward)) { vector.z += 1; }
        if (input.Buttons.IsSet(MyButtons.Backward)) { vector.z -= 1; }

        if (input.Buttons.IsSet(MyButtons.Left)) { vector.x -= 1; }
        if (input.Buttons.IsSet(MyButtons.Right)) { vector.x += 1; }

        DoMove(vector);

        if (pressed.IsSet(MyButtons.Jump)) {
            DoJump();
        }
    }

    void DoMove(Vector3 vector) {
        // 로직이 없는 더미 메서드
    }

    void DoJump() {
        // 로직이 없는 더미 메서드
    }
}
```

#### Runner.TryGetInputForPlayer()
- `NetworkRunner.TryGetInputForPlayer<T>(PlayerRef playerRef, out var input)`을 호출하여 네트워크 동작 외부에서 입력 구독 
- `INetworkInput` 유형과 함께 플레이어 지정 필요 
> 주의: GetInput()과 동일한 제한 사항이 적용됩니다. 즉, 입력 권한이 있는 클라이언트나 서버/호스트가 특정 플레이어에 대한 입력을 가져올 수 있습니다.

```C#
var myNetworkRunner = FindObjectOfType<NetworkRunner>();

if(myNetworkRunner.TryGetInputForPlayer<MyInput>(myNetworkRunner.LocalPlayer, out var input)){
    // 로직 수행
}
```

### 권한에 대한 참고 사항
1. 전체 시뮬레이션 권한을 보장하려면, 입력 구조체를 채울 때 `OnInput()`에서만 입력 값 수집
2. 입력을 기반으로 실행할 로직은 `GetInput()`에서 완전히 처리

- 예를 들어, 총알을 발사하는 경우:
  - **OnInput()** 플레이어의 발사 버튼 값 저장
  - **GetInput()** 발사 버튼이 눌렸는지 확인하고, 눌렸다면 총알 발사

### Multiple Player per Peer
- "소파", "분할 화면" 또는 "로컬" 멀티플레이어로 자주 불리는 이 경우, 
  - 하나의 Peer(예: 여러 컨트롤러가 있는 게임 콘솔)에서 여러 인간 플레이어가 입력을 제공하면서 온라인 멀티플레이어 게임에 참여 가능 
  - Fusion은 모든 플레이어를 단일 `PlayerRef`의 일부로 간주(구분X) 
  - 무엇이 "플레이어"인지와 그들이 제공하는 입력을 결정하는 것은 개발자 몫

- **이 사용 사례를 처리하는 한 가지 예** 
> 각 플레이어를 위한 `INetworkInput` 구조체를 중첩된 `INetworkStruct`로 정의
```C#
public struct PlayerInputs : INetworkStruct
{
  public Vector2 dir;
}

public struct CombinedPlayerInputs : INetworkInput
{
  public PlayerInputs PlayerA;
  public PlayerInputs PlayerB;
  public PlayerInputs PlayerC;
  public PlayerInputs PlayerD;

  public PlayerInputs this[int i]
  {
    get {
      switch (i) {
        case 0:  return PlayerA;
        case 1:  return PlayerB;
        case 2:  return PlayerC;
        case 3:  return PlayerD;
        default: return default;
      }
    }

    set {
      switch (i) {
        case 0:  PlayerA = value; return;
        case 1:  PlayerB = value; return;
        case 2:  PlayerC = value; return;
        case 3:  PlayerD = value; return;
        default: return;
      }
    }
  }
}
```
> 다중 플레이어 입력 수집
```C#
public class CouchCoopInput : MonoBehaviour, INetworkRunnerCallbacks
{
  public void OnInput(NetworkRunner runner, NetworkInput input)
  {
    var myInput = new CombinedPlayerInputs();
    myInput[0] = new PlayerInputs() { dir = new Vector2( Input.GetAxis("Joy1_X"), Input.GetAxis("Joy1_Y")) };
    myInput[1] = new PlayerInputs() { dir = new Vector2( Input.GetAxis("Joy2_X"), Input.GetAxis("Joy2_Y")) };
    myInput[2] = new PlayerInputs() { dir = new Vector2( Input.GetAxis("Joy3_X"), Input.GetAxis("Joy3_Y")) };
    myInput[3] = new PlayerInputs() { dir = new Vector2( Input.GetAxis("Joy4_X"), Input.GetAxis("Joy4_Y")) };
    input.Set(myInput);
  }
}
```
> 시뮬레이션을 위한 입력 가져오기
```C#
public class CouchCoopController : NetworkBehaviour
{
  private int _playerIndex;

  public override void FixedUpdateNetwork()
  {
    if (GetInput<CombinedPlayerInputs>(out var input))
    {
      var dir = input[_playerIndex].dir;
      float heading = Mathf.Atan2(dir.y, dir.x) * Mathf.Rad2Deg;
      transform.rotation = Quaternion.Euler(0f, heading - 90, 0f);
    }
  }
}
```