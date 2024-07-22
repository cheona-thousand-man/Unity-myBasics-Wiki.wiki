## 개요
Fusion은 다음과 같은 여러 방법으로 변경 감지를 제공
- **`Render()` 변경 감지** 변경이 감지되었을 때 실행되는 코드가 게임 플레이 시뮬레이션에 영향을 미치지 않고 시각적인 목적으로만 존재
  - 건강 네트워크 속성이 변경될 때 UI Health 바 업데이트
  - 색상 네트워크 속성이 변경될 때 플레이어의 메쉬 렌더러 색상 업데이트
- **`FixedUpdateNetwork()` 변경 감지** [Host/Server Mode] 변경 감지가 게임 플레이에 영향을 미치는 경우
  - 스태미나 네트워크 속성이 50 이하로 떨어질 때 플레이어의 이동 속도가 50% 감소
    - `FixedUpdateNetwork`에서 변경 감지를 실행하면 클라이언트 측 예측과 서버의 시뮬레이션이 일치하고 올바른 롤백 가능
- **커스텀 변경 감지** 커스텀 간격으로 변경 감지를 수동으로 실행
- [Shared Mode] `Render()` 변경 감지가 대부분의 경우 충분함

### OnChangedRender
- 네트워크 속성의 변경을 감지하려면, `OnChangedRender` 속성을 해당 속성에 추가
  - 메서드 이름을 인수로 받음 
  - 주어진 메서드는 동일한 `NetworkBehaviour`에서 void 함수
> 중요: `OnChangedRender`는 객체가 클라이언트에 처음으로 스폰될 때 호출되지 않습니다. 객체를 초기화하려면 `Spawned` 함수를 오버라이드하고 거기서 변경된 함수를 호출하거나 객체를 수동으로 초기화해야 합니다.
```C#
public class Example : NetworkBehaviour
{
    [Networked, OnChangedRender(nameof(OnColorChanged))]
    public Color NetworkedColor { get; set; }

    public Material material;

    public void OnColorChanged()
    {
        material.color = NetworkedColor;
    }
}
```
> `nameof(OnColorChanged)`는 메서드 이름 문자열을 속성에 제공하기 위해 사용됩니다. 이를 통해 함수 이름을 리팩토링할 때 속성이 자동으로 새 이름으로 업데이트됩니다.

### OnNetworkedPropertyChanged
- NetworkedProperty의 값이 변경될 때 호출
- 값이 변경된 후 다른 클라이언트와의 동기화가 이루어지며, 이 메서드를 통해 해당 변경 사항을 처리하거나, 사용자 인터페이스 업데이트, 게임 로직 수행
```C#
public class Player : NetworkBehaviour
{
    [Networked]
    public int HP { get; set; }

    public override void OnNetworkedPropertyChanged<T>(T oldValue, T newValue)
    {
        base.OnNetworkedPropertyChanged<T>(oldValue, newValue);

        // 체력 값이 변경될 때마다 UI 업데이트
        if (typeof(T) == typeof(int) && newValue is int newHP)
        {
            UpdateHealthUI(newHP);
        }
    }

    private void UpdateHealthUI(int newHP)
    {
        // UI 요소를 업데이트하는 코드
        Debug.Log($"Player's health updated to: {newHP}");
    }
}
```

### OnStateChanged
- NetworkBehaviour의 상태가 변경될 때 호출
- 상태 변경에 따라 추가적인 초기화나 설정 작업 수행
- NetworkedProperty뿐만 아니라 객체의 전체적인 상태에 대한 변경 감지
```C#
public class Player : NetworkBehaviour
{
    [Networked]
    public bool IsDead { get; set; }

    public override void OnStateChanged()
    {
        base.OnStateChanged();

        // 플레이어의 상태가 변경될 때마다 호출됨
        if (IsDead)
        {
            HandlePlayerDeath();
        }
    }

    private void HandlePlayerDeath()
    {
        // 플레이어가 죽었을 때 처리할 로직
        Debug.Log("Player has died. Triggering death sequence...");
        // 예를 들어, 게임 오버 화면을 표시하거나 리스폰을 처리합니다.
    }
}
```

#### 이전 값
변경 발생 전의 이전 값 접근
```C#
[Networked]
[OnChangedRender(nameof(CounterChanged))]
public int Counter { get; set; }

void CounterChanged(NetworkBehaviourBuffer previous)
{
    var prevValue = GetPropertyReader<int>(nameof(Counter)).Read(previous);
    Log.Info($"counter changed: {Counter}, prev: {prevValue}");
}
```
> `GetPropertyReader<T>`를 호출할 때 타입은 네트워크 속성의 타입과 일치해야 합니다.

### ChangeDetector
- **ChangeDetector**는 `OnChangedRender` 속성보다 더 많은 유연성 제공 
- `FixedUpdateNetwork`에서 변경 감지 또는 수동 간격에서 변경 감지 허용