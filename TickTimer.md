### 개요
- Photon에서 네트워크 객체 상태 동기화하는데 사용하는 기능(동기화된 가상의 타이머)
- NetworkRunner와 함께 사용
- 목표 Tick(TickTimer 초기화 시 저장)을 저장하고 현재 simulation Tick(NetworkRunner에서 가져옴)을 사용하여 검사 실행하는 구조체

### API
- **CreateFromSeconds** 제공한 Seconds와 현재 Tick을 기반으로 계산된 목표 Tick이 포함된 TickTimer 반환
- **CreateFromTicks** 제공한 Ticks과 현재 Tick을 기반으로 계산된 목표 Tick이 포함된 TickTimer 반환
- **RemainingTime** TickTimer 만료까지 남은 Seconds 반환
- **RemainingTicks** TickTimer 만료까지 남은 Ticks 반환
- **IsRunning** 목표 Tick > 현재 Tick ? true : false
- **Expired** 목표 Tick <= 현재 Tick ? true : false
- **ExpiredOrNotRunning** TickTimer 상태가 default or TickTimer.None or Expired일 경우 true 반환

### TickTimer 초기화
- TickTimer가 만료된 경우, 매 Tick마다 true 반환
- 만료 후 두 번째 Tick부터는 재설정하는 게 유용
```C#
[Networked] TickTimer timer { get; set; }

void FixedUpdateNetwork()
{
  if (timer.Expired(Runner))
  {
    // Execute Logic

    // Reset timer
    timer = TickTimer.None;
    // alternatively: timer = default.

    Debug.Log("Timer Expired");
  }
}
```

### 커스텀 기능 추가
- CustomTickTimer 생성
```C#
public struct CustomTickTimer : INetworkStruct
{
  private int _target;
  private int _initialTick;

  public bool Expired(NetworkRunner runner) => runner.IsRunning && _target > 0
    && (Tick) _target <= runner.Simulation.Tick;

  public bool IsRunning => _target > 0;

  public static CustomTickTimer CreateFromTicks(NetworkRunner runner, int ticks)
  {
    if (runner == false || runner.IsRunning == false)
      return new CustomTickTimer();

    CustomTickTimer fromTicks = new CustomTickTimer();
    fromTicks._target = (int) runner.Simulation.Tick + ticks;
    fromTicks._initialTick = runner.Simulation.Tick;
    return fromTicks;
  }

  public float NormalizedValue(NetworkRunner runner)
  {
    if (runner == null || runner.IsRunning == false || IsRunning == false)
      return 0;

    if (Expired(runner))
      return 1;

    return ElapsedTicks(runner) / (_target - (float)_initialTick);
  }

  public int ElapsedTicks(NetworkRunner runner)
  {
    if (runner == false || runner.IsRunning == false)
      return 0;

    if (IsRunning == false || Expired(runner))
      return 0;

    return runner.Simulation.Tick - _initialTick;
  }
}
```
- CustomTickTimer 사용
```C#
[Networked]
public CustomTickTimer MyTickTimer { get; set; }

public void StartTimer()
{
  if (Runner.IsServer)
  {
    MyTickTimer = CustomTickTimer.CreateFromTicks(Runner, 120);
  }
}

public override void FixedUpdateNetwork()
{
  Debug.Log($"Elapsed {MyTickTimer.ElapsedTicks(Runner)} ticks.");
  Debug.Log($"Normalized Value {MyTickTimer.NormalizedValue(Runner)}.");

  if (MyTickTimer.Expired(Runner))
  {
    // Execute Logic

    // Reset timer
    MyTickTimer = default;

    Debug.Log("Timer Finished on tick: " + Runner.Simulation.Tick);
  }
}
```