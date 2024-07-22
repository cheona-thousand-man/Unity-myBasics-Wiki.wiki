## 개요
`INetworkStruct`는 Fusion에서 네트워크 속성과 RPC 메서드에 사용될 수 있는 구조체 정의
- 사용자 정의 INetworkStruct는 다음 조건 충족
  - struct 타입
  - INetworkStruct 인터페이스를 구현
  - be 블리터블(blittable)

#### Blittable 요구 사항
INetworkStruct는 blittable = 관리되는 컨텍스트와 관리되지 않는 컨텍스트 모두에서 절대적인 메모리 풋프린트 보유 
- 필드 멤버가 될 수 없는 타입
  - 참조 타입(`ref types`)
  - string 또는 char (대신 `NetworkString`을 사용)
  - bool (대신 `NetworkBool` 또는 `int`를 사용)
> 참고: bool은 컴파일되며 대부분의 경우에 작동할 수 있지만, 플랫폼 간에 일관되게 작동하지 않을 수 있으므로 NetworkBool을 사용하는 것이 좋습니다.

### 허용되는 필드 타입
- Blittable primitives
  - byte, sbyte
  - short, int, long
  - ushort, uint, ulong
  - float, double
- Blittable Unity Struct Types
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
- 열거형(Enums)
- 시스템 Blittable 타입 (예: System.Guid)
- 사용자 정의 Blittable Struct
- Fusion 정의 INetworkStruct
  - NetworkString<>
  - NetworkBool
  - Ptr
  - Angle
  - BitSet64, BitSet128, BitSet192, BitSet256
  - PlayerRefSet
  - NetworkId
  - NetworkButtons
  - NetworkRNG
  - NetworkObjectGuid
  - NetworkPrefabRef
  - NetworkObjectHeader
  - NetworkPrefabId
  - PlayerRef
  - SceneRef
  - TickTimer
  - IFixedStorage (_2, _4, _8, _16, _32, _64, _128, _256, _512)
- 네트워크 컬렉션
  - [Capacity] 속성을 사용하여 최대 길이가 설정된 `NetworkArray<T>` (기본값은 1)
  - [Capacity] 속성을 사용하여 최대 개수가 설정된 `NetworkDictionary<K, V>`
  - [Capacity] 속성을 사용하여 최대 개수가 설정된 `NetworkLinkedList<T>`
  - `NetworkString<_size>`
- 고정 크기 버퍼(unsafe: `fixed int MyArray[32]`와 같은)

## 사용법
### INetworkStruct를 네트워크 속성으로 사용
- 구조체는 값 타입
- 편의를 위해 네트워크 속성은 ref 키워드 사용 가능
- 복사본을 다룰 필요 없이 속성 멤버를 직접 수정
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        public int IntField;
    }

    // 편의를 위해, 선언된 네트워크 INetworkStructs는 ref 키워드를 사용할 수 있으며,
    // 이를 통해 복사본을 다룰 필요 없이 멤버를 직접 수정할 수 있습니다.
    [Networked]
    public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

    // 네트워크 구조체를 일반적으로 선언할 수도 있지만,
    // 이 경우 getter는 참조가 아닌 복사본을 반환합니다.
    [Networked]
    public NetworkStructExample NetworkedStruct { get; set; }

    public override void Spawned()
    {
        NetworkedStruct.IntField = 5;
        Debug.Log(NetworkedStruct.IntField); // 기본값(0)이 출력되고 5가 아닙니다.

        NetworkedStructRef.IntField = 5;
        Debug.Log(NetworkedStructRef.IntField); // 5가 출력됩니다.
    }
}
```

### 간단한 Blittable 값 타입
- non-float Blittable 원시 타입은 기본 필드 선언 가능 (추가 코딩이나 속성X) 
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        // non-float 원시 구조체와 열거형 타입은 필드로 정상적으로 사용할 수 있습니다.
        // 단, bool은 비-블리터블이므로 필드로 사용할 수 없습니다.
        public SnapAxis EnumField;
        public int IntField;
        public Color32 Color32Field;
        public Vector2Int VectorIntField;
    }
}
```

### Float 타입
- Float 타입(원시 타입 및 float를 래핑하는 유니티의 일반 타입)은 필드 사용 가능 
- 필드로 사용할 때 Fusion ILWeaver에 의한 압축 처리X
  - Float 타입을 압축하려면, [Networked] 속성 사용 (Fusion의 ILWeaver가 압축 처리 구현)
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        // 인식된 플로트 기반 네트워크 속성은 Fusion의 압축을 구현합니다.
        // 예: Float, Double, Vector2, Vector3, Color, Matrix 등.
        // 여기서 자동 구현된 속성이 허용됩니다.
        [Networked]
        public Vector3 CompressedVector { get; set; }

        [Networked]
        public float CompressedFloat { get; set; }

        // 필드로 선언된 플로트 타입은 압축되지 않고 비트 단위로 복제됩니다.
        // 일반적으로 압축을 원하므로 이 처리는 대부분의 경우 사용되지 않아야 합니다.
        public Vector3 UncompressedVector;
        public float UncompressedFloat;
    }
}
```

### Bool 타입
- Bool 타입은 non-Blittable이므로 필드로 안전 사용 불가 
- Fusion은 NetworkBool 타입을 제공하여 bool과 상호 교환 가능
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        // 불리언을 네트워크화하는 선호 방법은 NetworkBool 타입을 사용하는 것입니다.
        public NetworkBool NetworkBool;

        // ILWeaver가 필요한 백업 int 및 구현을 생성하도록 하기 위해
        // 원시 bool에 대해 [Networked]가 필요합니다.
        // 이는 자동 구현된 속성이 아니라, 빈 getter/setter로 선언합니다.
        [Networked]
        public bool PrimitiveBool { get => default; set { } }
    }
}
```

### String
- string과 char 타입은 non-Blittable이므로 필드로 안전한 사용 불가 (자동 구현 속성이 아닌 속성으로 사용 가능)
- Fusion은 NetworkString<_size> 타입을 제공하여 문자열과 상호 교환
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        // INetworkStruct에서 문자열을 사용하는 가장 쉽고 깨끗한 방법은 
        // Fusion NetworkString<> 타입을 필드로 사용하는 것입니다.
        // _16은 16자의 용량을 할당한다는 것을 의미합니다.
        public NetworkString<_16> Name;

        // 선택적으로 정규 문자열을 속성으로 사용할 수 있습니다. (필드는 아님)
        [Networked]       // ILWeaver에게 이 속성을 확장하도록 알립니다.
        [Capacity(16)]    // 16자를 위한 메모리를 할당합니다.
        [UnityMultiline]  // 인스펙터에서 여러 줄로 강제하는 선택적 속성입니다.
        public string StringProperty { get => default; set { } }
    }

    // 편의를 위해, 선언된 네트워크 INetworkStructs는 ref 키워드를 사용할 수 있으며,
    // 이를 통해 복사본을 다룰 필요 없이 멤버를 직접 수정할 수 있습니다.
    [Networked]
    public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

    public override void Spawned()
    {
        NetworkedStructRef.Name = "John Conner";
    }
}
```

### 네트워크 컬렉션
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        // 네트워크 컬렉션은 자동 구현 속성으로 선언해서는 안 되며,
        // 기본 getter만 있어야 합니다 (IL Weaver가 getter를 대체할 것입니다).
        [Networked, Capacity(16)]
        public NetworkDictionary<int, NetworkString<_4>> DictOfStrings => default;
    }

    // 편의를 위해, 선언된 네트워크 INetworkStructs는 ref 키워드를 사용할 수 있으며,
    // 이를 통해 복사본을 다룰 필요 없이 멤버를 직접 수정할 수 있습니다.
    [Networked]
    public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

    public override void Spawned()
    {
        NetworkedStructRef.DictOfStrings.Set(1, "One");
        NetworkedStructRef.DictOfStrings.Set(4, "Four");

        Debug.Log($"Values Set: " +
                  $"1:{NetworkedStructRef.DictOfStrings.Get(1)} " +
                  $"4:{NetworkedStructRef.DictOfStrings[4]}");
    }
}
```

### Fusion 객체 및 ID 타입
- INetworkStruct는 Fusion 객체를 Id로 해결할 수 없지만(관련 NetworkRunner를 알지 못함), 해당 Id 저장 가능 
- 참조 찾기는 NetworkRunner 인스턴스가 필요하므로 NetworkBehaviour에서 수행
```c#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        // Fusion 객체와 Ref ID 타입은 정수로 지원되므로,
        // 블리터블하며 기본 필드로 사용할 수 있습니다.
        public NetworkId NetworkIdField;
        public NetworkBehaviourId NetworkBehaviourIdField;
        public PlayerRef PlayerRefField;
    }

    [Networked]
    public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

    public override void Spawned()
    {
        // 이 NetworkBehaviour의 Id를 캡처합니다.
        NetworkedStructRef.NetworkBehaviourIdField = this;
    }

    public override unsafe void FixedUpdateNetwork()
    {
        // 네트워크된 ID를 사용하여 Runner에서 NetworkObject를 찾습니다.
        Runner.TryFindBehaviour(NetworkedStructRef.NetworkBehaviourIdField, out var nb);
        Debug.LogWarning($"NBID: {(nb == null ? "Null NB" : nb.Id.ToString())}");
    }
}
```

### INetworkStruct 중첩
INetworkStruct를 구현하는 구조체는 Blittable이므로 다른 INetworkStruct 정의 내에서 필드로 사용 가능
```c#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct InnerStruct : INetworkStruct
    {
        public int IntField;
    }

    public struct OuterStruct : INetworkStruct
    {
        public InnerStruct Inner;
    }

    [Networked]
    public ref OuterStruct Outer => ref MakeRef<OuterStruct>();
}
```

### 중첩된 INetworkStruct의 OnChanged
- 중첩된 INetworkStruct의 OnChanged 콜백은 구조체 전체의 변경 사항을 감지하며, 개별 값의 변경 사항을 모니터링 불가
- 개별 필드/속성에 대한 콜백이 필요한 경우, 해당 변수를 자체 네트워크 속성으로 NetworkBehaviour에 유지
```C#
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
    public struct NetworkStructExample : INetworkStruct
    {
        public NetworkBool NetworkBool;
    }

    [Networked(OnChanged = nameof(OnNetworkStructChanged))]
    public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

    // OnChanged는 전체 INetworkStruct의 변경 사항을 모니터링하므로,
    // 이 콜백은 구조체의 모든 변경 사항에 의해 트리거됩니다.
    public static void OnNetworkStructChanged(Changed<NetworkStructSampleCode> changed)
    {
        Debug.LogWarning($"Bool changed {changed.Behaviour.NetworkedStructRef.NetworkBool}");
    }

    public override unsafe void FixedUpdateNetwork()
    {
        // 매 틱마다 중첩된 불 값 토글하여 OnChanged 콜백을 트리거합니다.
        NetworkedStructRef.PrimitiveBool = !NetworkedStructRef.NetworkBool;
    }
}
```

### 고정 크기 버퍼 (Unsafe)
Unsafe 고정 크기 버퍼는 엄격하게 정의된 메모리 풋프린트와 정렬을 가지므로 유효
```C#
public struct NetworkStructExample : INetworkStruct
{
    // Fixed는 허용되며, 고급 사용자 지정 Unsafe 처리에 사용할 수 있습니다.
    public unsafe fixed byte FixedArray[32];
}
```