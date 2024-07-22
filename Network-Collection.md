## 개요
- Fusion은 네트워크된 속성으로 사용할 수 있는 구조체 기반의 컬렉션 타입 제공
  - NetworkArray<T>
  - NetwrkDictionary<K, V>
  - NetworkLinkedList<T>
  - NetworkString<Size>
> 이 컬렉션들은 참조 타입이 아닌 구조체라는 점을 유의해야 합니다. 따라서 일부 C# 컬렉션과의 사용법 차이가 있습니다 (INetworkStructs에서 사용법 참조)

**허용되는 T/K/V 타입**
- 기본 타입들
  - byte, sbyte
  - Int16, Int32, Int64
  - UInt16, UInt32, UInt64
  - float
  - double
- 유니티 구조체 타입 (ILWeaver.cs에 정의됨)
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
- System.Guid
- 사용자 정의 INetworkStructs
- Fusion 정의 INetworkStructs
  - NetworkString<IFixedStorage>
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
  - SceneRef
  - TickTimer
  - IFixedStorage (_2, _4, _8, _16, _32, _64, _128, _256, _512)

## 선언
- NetworkArray, NetworkDictionary, NetworkLinkedList는 [Networked] 속성과 함께 속성으로 정의
- [Networked] 속성은 ILWeaver에게 이러한 컬렉션을 관련된 NetworkRunner와 Simulation 인스턴스의 백업 메모리에 연결하는 속성 코드를 생성하도록 지시
- [Capacity] 속성은 최대 요소 수를 지정하는 데 사용
  - 사용 여부에 관계없이 이만큼의 메모리가 할당되므로 예상되는 최대 요소 수를 충족할 수 있는 가장 작은 숫자 선택
  - 요소는 값이 변경되지 않는 한 네트워크 트래픽 생성X
```C#
// 기본 네트워크 컬렉션 선언
[Networked, Capacity(4)]
NetworkArray<int> NetArray => default;
```

## 초기화
NetworkArray, NetworkDictionary, NetworkLinkedList가 NetworkBehaviour의 네트워크된 속성으로 선언될 때 `MakeInitializer()`를 사용하여 초기 값 정의
```C#
[Networked]
[Capacity(4)] // 컬렉션의 고정 용량 설정
NetworkArray<int> NetArray { get; }
  // 선택적 초기화
  = MakeInitializer(new int[] { 0, 1, 2, 3 });

[Networked, Capacity(4)]
NetworkLinkedList<int> NetLList { get; }
  // 선택적 초기화
  = MakeInitializer(new int[] { 0, 1, 2, 3 });

[Networked, Capacity(2)]
NetworkDictionary<int, int> NetDict { get; }
  // 선택적 초기화
  = MakeInitializer(new Dictionary<int, int> { { 0, 0 }, { 1, 1 } });
```

## NetworkArray<T>
- NetworkArray는 Fusion에서 네트워크된 속성으로 사용할 수 있는 C# 배열의 구조체 대체물
- NetworkArray는 값을 가져오고 설정하는 메서드와 다른 컬렉션으로 복사할 수 있는 IEnumerable 컬렉션

**주요 메서드**
- Get(int index)
- Set(int, T)
```C#
public class CollectionTestsArray : NetworkBehaviour
{
  [Networked]
  [Capacity(4)] // 컬렉션의 고정 용량 설정
  NetworkArray<NetworkString<_32>> NetArray { get; } =
    MakeInitializer(new NetworkString<_32>[] { "#0", "#1", "#2", "#3" });

  public override void FixedUpdateNetwork()
  {
    NetArray.Set(0, "Zero");
    NetArray.Set(1, "One");
    NetArray.Set(2, "Two");

    // NetworkDictionary 속성에서는 유효하지 않으므로 Set()을 사용해야 합니다.
    // NetArray[3] = "Three";

    NetArray.Set(0, NetArray[0].ToUpper());
    NetArray.Set(1, NetArray.Get(1).ToLower());
    NetArray.Set(2, default);

    for (int i = 0; i < NetArray.Length; ++i)
    {
      Debug.Log($"{i}: '{NetArray[i]}''");
    }
  }
}
```

## NetworkDictionary<K, V>
- NetworkDictionary는 Fusion에서 네트워크된 속성으로 사용할 수 있는 C# 딕셔너리의 구조체 대체물

**주요 메서드 및 속성**
- Clear()
- Add(K, V)
- Remove(K)
- ContainsKey(K)
- ContainsValue(V)
- Get(K)
- Set(K, V)
- this[K]
- Capacity
- Count
```C#
public class NetworkDictionaryExample : NetworkBehaviour
{
  [Networked]
  [Capacity(4)] // 컬렉션의 고정 용량 설정
  [UnitySerializeField] // 인스펙터에 이 private 속성을 표시합니다.
  private NetworkDictionary<int, NetworkString<_32>> NetDict => default;

  public override void FixedUpdateNetwork()
  {
    NetDict.Clear();
    NetDict.Add(0, "Zero");
    NetDict.Add(2, "Two");
    NetDict.Add(5, "Five");

    // 인덱서로 값을 설정하는 것은 유효하지 않습니다.
    // 이것이 struct 기반 NetworkDictionary와 C# Dictionary 사용법의 차이점 중 하나입니다.
    // NetDict[0] = "Foo"; // 이는 유효하지 않습니다.

    if (NetDict.ContainsKey(0))
    {
      NetDict.Set(0, NetDict[0].ToUpper());
    }

    if (NetDict.TryGet(5, out var value))
    {
      NetDict.Set(5, value.ToLower());
    }

    NetDict.Remove(2);

    foreach(var kvp in NetDict)
    {
      Debug.Log($"{NetDict.Count}/{NetDict.Capacity} Key:{kvp.Key} Value:{kvp.Value}");
    }
  }
}
```

## NetworkLinkedList<T>
- NetworkLinkedList는 NetworkArray의 구조체 대체물
  - 추가된 항목은 백업 데이터의 빈 슬롯에 추가
  - 항목이 제거될 때, 백업 배열 데이터는 다른 요소를 메모리에서 이동X 
  - 구조체의 일부로 요소 순서에 대한 데이터를 저장
  - 열거자와 인덱서는 백업 배열에서 요소가 위치한 순서가 아닌 추가된 순서대로 요소 반환

```c#
public class NetworkLinkedListExample : NetworkBehaviour
{
  [Networked]
  [Capacity(4)] // 컬렉션의 고정 용량 설정
  [UnitySerializeField] // 인스펙터에 이 private 속성을 표시합니다.
  private NetworkLinkedList<NetworkString<_32>> NetList { get; }
    = MakeInitializer(new NetworkString<_32>[] { "Zero", "One", "Two", "Four"});

  public override void Spawned()
  {
    // 두 번째 항목을 제거하여 하나의 빈 용량을 남깁니다.
    NetList.Remove("One");

    // 값으로 항목 찾기
    NetList.Set(NetList.IndexOf("Two"), "TWO");

    // 새 항목 추가. 메모리에서는 이제 열린 메모리 위치를 채웁니다.
    NetList.Add("Five");

    // 인덱스 순서는 그대로 유지되므로,
    // 변경된 메모리 위치만 더티 상태가 되어 네트워크로 전송됩니다.
    Debug.Log($"List {NetList.Count}/{NetList.Capacity}" +
      $"0:'{NetList[0]}' 1:'{NetList[1]}' 2:'{NetList[2]} 3:'{NetList[3]}'");
  }
}

## NetworkString<Size>
- NetworkString은 문자열 데이터를 위한 고정 크기 컬렉션
  - 크기는 미리 정의된 IFixedStorage 타입 중 하나일 수 있으며, _X로 명명
  - _32는 uint[32]로 지원되며 최대 32자의 문자열 저장
```C#
public class NetworkStringExample : NetworkBehaviour
{
  [Networked]
  public NetworkString<_16> NetString { get; set; }

  public override void FixedUpdateNetwork()
  {
    if (Runner.IsServer) {
      NetString = System.IO.Path.GetRandomFileName();
    }
  }
}
```

## INetworkStructs에서 사용
네트워크 속성인 INetworkStruct의 값을 수정할 때는 다음 중 하나를 반드시 수행
- INetworkStruct의 복사본으로 작업한 후 수정된 복사본을 네트워크 속성에 적용
- 네트워크 속성을 참조로 정의
  - 네트워크 속성이 참조로 선언된 경우, 복사본을 만들 필요 없이 참조를 직접 수정 가능   
> 네트워크 속성 유형인 INetworkStruct는 초기화 가능
### 1. Networked Property로 Networked Collection 사용
```C#
public class NetworkDictionaryTest : NetworkBehaviour
{
  [System.Serializable]
  struct NetworkStruct : INetworkStruct
  {
    [Networked, Capacity(16)]
    public NetworkDictionary<int, int> NestedDict => default;

    // NetworkString은 일반 구조체이므로 Fusion 속성이 필요 없습니다.
    public NetworkString<_16> NestedString;

    // 필요한 경우 기본 초기화를 속성으로 정의합니다.
    public static NetworkStruct Defaults
    {
      get
      {
        var result = new NetworkStruct();
        result.NestedDict.Add(0, 0);
        result.NestedString = "Initialized";
        return result;
      }
    }
  }

  // 값 타입으로 정상적으로 선언된 속성
  [Networked]
  [UnitySerializeField]
  private NetworkStruct NestedStruct { get; set; } = NetworkStruct.Defaults;

  public void ModifyValues()
  {
    // NestedStruct는 값 타입이므로 수정은 복사본에서 수행하고,
    // 수정된 결과를 속성에 다시 적용해야 합니다.
    var copy = NestedStruct;
    copy.NestedDict.Add(copy.NestedDict.Count, default);
    copy.NestedString = System.IO.Path.GetRandomFileName();
    NestedStruct = copy;
  }
}
```

### 2. 참조된 Networked Property로 Networked Collection 사용
```C#
public class NetworkDictionaryTest : NetworkBehaviour
{
  [System.Serializable]
  struct NetworkStruct : INetworkStruct
  {
    [Networked, Capacity(16)]
    public NetworkDictionary<int, int> NestedDict => default;

    // NetworkString은 일반 구조체이므로 Fusion 속성이 필요 없습니다.
    public NetworkString<_16> NestedString;

    public static NetworkStruct Defaults
    {
      get
      {
        var result = new NetworkStruct();
        result.NestedDict.Add(0, 0);
        result.NestedString = "Initialized";
        return result;
      }
    }
  }

  // 참조 타입으로 선언된 속성, 값의 직접 수정 가능
  [Networked]
  [UnitySerializeField]
  private ref NetworkStruct NestedStruct => ref MakeRef(NetworkStruct.Defaults);

  public void ModifyValues()
  {
    // NestedStruct는 위에서 참조로 선언되었으므로,
    // 복사본 없이 참조를 직접 수정할 수 있습니다.
    NestedStruct.NestedDict.Add(NestedStruct.NestedDict.Count, default);
    NestedStruct.NestedString = System.IO.Path.GetRandomFileName();
  }
}
```