## 개요
`NetworkMecanimAnimator`는 Unity의 `Mecanim Animator` 컴포넌트와 연관된 상태와 파라미터 값 동기화
> 참고: `NetworkMecanimAnimator`를 사용하여 애니메이션을 동기화하는 것이 항상 이상적인 답이 아닐 수 있습니다. 해당 기능을 사용하면 네트워크 트래픽이 크 증가할 수 있습니다.

### 사용법
모든 컨트롤러 코드는 입력을 `State Authority`와 `Input Authority`에 적용하고, Proxies에는 적용X(Fusion의 입력 시스템을 사용하면 자동 적용)
```C#
void FixedUpdateNetwork()
{
  // 입력이 사용 가능한 경우 (StateAuthority 및 InputAuthority가 true),
  // 그리고 Forward Tick 에서만 Animator에 대한 변경 사항을 적용합니다.
  if (GetInput(out var input) && Runner.IsForward)
  {
     // Animator에 입력 적용
  }
}
```

#### Fusion 입력 처리 없는 `Shared Mode`
- `Shared Mode`는 Fusion 입력 시스템을 사용하지 않아도 되며, 입력 수집과 적용 직접 처리
- 입력을 `State Authority`에서만 적용하도록 제한
```C#
void FixedUpdateNetwork()
{
  // Shared Mode에서:
  // Animator에 대한 변경 사항은 StateAuthority에서만 적용합니다.
  if (HasStateAuthority)
  {
     // Animator에 입력 적용
  }
}
```

#### SetTrigger()
- `Animator.SetTrigger()` 대신 `NetworkMecanimAnimator.SetTrigger()` 메서드 권장
  - `Animator` 컴포넌트의 값을 `NetworkMecanimAnimator`가 캡처하기 전에 기본 bool 값이 false로 재설정될 수 있음
  - `NetworkMecanimAnimator.SetTrigger()`에는 `passThroughOnInputAuthority` 옵션O 
    - 입력 권한(Input Authority)에서 즉시 `Animator.SetTrigger()` 호출