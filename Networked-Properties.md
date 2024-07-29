## 개요
1. `NetworkBehaviour`에서 파생된 클래스의 속성으로, 해당 Network Object의 네트워크 상태를 정의

2. **네트워크 속성 정의** [Networked] 속성을 NetworkBehaviour에서 파생된 클래스의 자동 속성에 추가   
(Fusion이 해당 속성의 getter와 setter를 연결하는 IL 코드를 자동으로 생성하여 관련 네트워크 객체의 상태 메모리 버퍼에 연결)

> 이 속성을 직접 구현하지 마십시오. 자동 속성으로 남겨두십시오. 특별한 속성 처리가 필요한 경우 다른 속성으로 래핑이 필요합니다.

```C#
public class PlayerBehaviour : NetworkBehaviour
{
  [Networked] public float Health { get; set; }
}
```

일반적으로 이러한 상태에 대한 변경 사항은 시뮬레이션의 일부로 FixedUpdateNetwork()에서 수행    
(클라이언트 예측과 올바르게 작동하도록 보장하며, 복제될 때 변경 사항의 Tick 단위 정확도 보장)

> 공유 모드에서는 Update()나 FixedUpdate()와 같은 다른 타이밍 세그먼트에서 네트워크 속성을 수정하는 것이 가능한 경우도 있습니다.

```C#
public override void FixedUpdateNetwork()
{
    Health += Runner.DeltaTime * HealthRegen;
}
``` 

### 허용되는 Type
- **Primitives**
  - byte, sbyte
  - short, int, long
  - ushort, uint, ulong
  - float, double
  - bool (int로 변환됨)
- [Capacity] 속성을 사용하여 최대 길이를 설정한 **`String`** (기본값 16)
- **유니티 구조체 유형** (ILWeaver.cs에 정의됨)
  - Vector2, Vector3, Vector4
  - Quaternion
  - Matrix4x4
  - Vector2Int, Vector3Int
  - BoundingSphere
  - Bounds
  - Rect
  - BoundsInt
  - RectInt
  - Color, Color32
- **열거형**
- **System.Guid**
- **사용자 정의 INetworkStructs**
- **Fusion 정의 INetworkStructs**
  - NetworkString<>
    - 네트워크에서 문자열 데이터 전송
  - IFixedStorage<>
  - NetworkBool
    - 네트워크에서 bool 값 전송
  - Ptr
  - Angle
  - BitSet64, BitSet128, BitSet192, BitSet256
  - PlayerRefSet
  - NetworkId
  - NetworkButtons
    - 네트워크고 버튼 입력 상태 전송 / 여러 개의 버튼 상태를 단일 변수로 전송 
  - NetworkRNG
  - NetworkObjectGuid
  - NetworkPrefabRef
    - 네트워크 객체 생성 / 특정 Prefab과 연결된 작업 수행 / 동적 생성이 필요한 오브젝트를 다른 Client와 동기화
  - NetworkObjectHeader
  - NetworkPrefabId
  - SceneRef
  - TickTimer
  - IFixedStorage (_2, _4, _8, _16, _32, _64, _128, _256, _512)
- **Fusion 유형**
  - NetworkObject (NetworkId로 직렬화됨)
  - NetworkBehaviour (NetworkId 및 NetworkBehaviour 인덱스로 직렬화됨)
  - PlayerRef (PlayerRef.PlayerId로 직렬화됨)
- **네트워크 컬렉션**
  - [Capacity] 속성을 사용하여 최대 길이를 설정한 `NetworkArray<T>`
  - [Capacity] 속성을 사용하여 최대 개수를 설정한 `NetworkDictionary<K, V>`
  - [Capacity] 속성을 사용하여 최대 개수를 설정한 `NetworkLinkedList<T>`
- 미리 정의된 IFixedStorage 유형 중 하나를 사용하여 최대 크기를 설정한 `NetworkString<_size>` (_X로 명명된 저장소 구조체의 크기 예: _32)

### Fusion 객체 Type 네트워킹
- NetworkObject 및 NetworkBehaviour 참조는 NetworkBehaviour의 네트워크 속성이 될 수 있음(참조는 INetworkStruct에서 유효하지 않음)
- 네트워크 된 NetworkObject 및 NetworkBehaviour 참조는 NetworkId 및 NetworkBehaviourId 값으로 변환

### 기본 값 설정
[Networked] 속성에 대해 기본 값을 설정할 수 있습니다.

- 일반 유형
```C#
public class PlayerBehaviour : NetworkBehaviour
{
  [Networked] public float Health { get; set; } = 100;
  [Networked] public NetworkObject DefaultNetworkObject { get; set; } = GameObject.FindGameObjectWithTag("Foo").GetComponent<NetworkObject>();
}
```

- 컬렉션   
`NetworkArray<T>`, `NetworkDictionary<K, V>`, `NetworkLinkedList<T>`, `NetworkString<_size>`와 같은 네트워크 컬렉션은 특별한 구문이 필요

### Capacity   
`NetworkArray`, `NetworkDictionary`, `NetworkLinkedList`, `NetworkString` 및 `string`의 최대 크기를 정의하는 데 사용
```C#
public class MyNetworkBehaviour : NetworkBehaviour
{
  [Networked, Capacity(14)]
  string MyString { get; set; }

  [Networked, Capacity(8)]
  NetworkArray<byte> MyArray { get; }
}
```

### 참조 및 포인터 (Ref and Ptr)
참조와 포인터에 대해 적절한 생성자를 사용해 기본 값 설정
```C#
[Networked] public ref Byte Prop => ref MakeRef<Byte>(123);
[Networked] public Byte* Prop => MakePtr<Byte>(123);
```

### 변경 감지

### 고급 Bool 처리
값의 변경이 감지되지 않을 수 있는 경우(`bool이 true로 전환된 후 다시 false로 돌아가거나`, `토글이 손실되거나`, `데이터 손실`, `공유 모드에서 스쿼싱`, `플레이어가 늦게 참여하는 경우` 등) int를 대신 사용 권장
- 예시는 bool 상태를 인코딩하기 위해 int 부호 값을 사용하고, 절대 값을 사용하여 값이 변경된 횟수나 마지막으로 변경된 시간 저장
```C#
public class MyNetworkBehaviour : NetworkBehaviour
{
  // 가상 bool의 백업 값입니다.
  [Networked] int _intToggle { get; set; }

  // 이 속성은 여전히 정상적인 bool처럼 동작하면서
  // 변경 횟수를 백업 값에 자동으로 인코딩합니다.
  private bool CountToggle
  {
    // 0을 false로 간주합니다. 0을 true로 표시하려면 <=를 사용할 수 있습니다.
    get => _intToggle > 0;
    // set 호출마다 절대값을 증가시키고
    // false는 음수, true는 양수로 부호를 설정합니다.
    set =>
      _intToggle = _intToggle >= 0 ?
        value ?   _intToggle + 1 : -(_intToggle + 1) :
        value ? -(_intToggle - 1):   _intToggle - 1;
  }

  private int toggleCount => _intToggle >= 0 ? _intToggle : -_intToggle;
}
```
```C#
public class MyNetworkBehaviour : NetworkBehaviour
{
  // 가상 bool의 백업 값입니다.
  [Networked] int _intToggle { get; set; }

  // 이 속성은 여전히 정상적인 bool처럼 동작하면서
  // 현재 틱을 백업 값에 자동으로 인코딩합니다.
  private bool TickToggle
  {
    get => _intToggle > 0;
    set => _intToggle = value ? Runner.Tick : -Runner.Tick;
  }

  private Tick toggleLastChangedTick => _intToggle >= 0 ? _intToggle : -_intToggle;
}
```

### 보간 (Interpolation)

### 제네릭 (Generic)
1. NetworkBehaviour 상속받는 클래스 생성 가능
2. 클래스에 [Networked] 속성이 포함 가능
```C#
// 이 코드는 유효합니다.
class ValidGenericClass_With_NonGenericProperty<T> : NetworkBehaviour {
    [Networked] public int Prop { get; set; }
}
```
그러나 <T> 유형의 제네릭 [Networked] 속성은 사용 불가
```C#
// 이 코드는 유효하지 않습니다.
class InValidGenericClass_With_GenericProperty<T> : NetworkBehaviour {
    [Networked] public T Prop { get; set; }
}
```