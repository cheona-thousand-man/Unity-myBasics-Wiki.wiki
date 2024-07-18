### 프로젝트 ID (Project ID)
- 역할: Lightship ARDK의 모든 네트워킹 세션은 프로젝트 ID를 통해 관리됩니다. 이 ID는 ARDK의 각 프로젝트를 식별하는 유니크한 식별자로 사용됩니다
- 기능 
  - 프로젝트 ID는 Lightship ARDK의 클라우드 서비스와 통신할 때 사용됩니다.
  - 이 ID는 Lightship ARDK의 여러 기능을 사용할 때 필요한 클라우드 프로젝트를 식별하는 데 사용됩니다(Niantic Lightship ARDK의 개발자 포털에서 API Key로 제공됩니다)
  - 호스트와 클라이언트는 같은 프로젝트 ID를 사용하여 같은 네트워크 환경에서 상호작용할 수 있게 됩니다.
### 룸 이름 (Room Name)
- 역할: 룸 이름은 실제 세션을 식별하는데 사용됩니다. 여러 개의 세션이 있을 수 있으므로 룸 이름으로 특정 세션에 참여할 수 있습니다.
- 기능
  - 호스트와 클라이언트는 같은 룸 이름을 사용하여 동일한 AR 세션에 참여합니다.
  - 이 이름은 특정 세션을 구분하는 역할을 하며, 동일한 룸 이름을 가진 다른 세션은 접근할 수 없습니다.

### 세션 생성 및 참여 과정
#### 1. 호스트가 세션을 생성
- 호스트는 StartSharedSpace 메서드를 호출하여 새로운 세션을 생성합니다.
- 이 과정에서 프로젝트 ID와 룸 이름이 사용되어 새로운 세션이 생성됩니다.
- StartSharedSpace의 인자로 룸 이름과 프로젝트 ID가 포함된 SharedSpaceManager를 설정합니다.

```
void StartSharedSpace()
{
    if (_sharedSpaceManager.GetColocalizationType() == SharedSpaceManager.ColocalizationType.MockColocalization)
    {
        var mockTrackingArgs = ISharedSpaceTrackingOptions.CreateMockTrackingOptions();
        var roomArgs = ISharedSpaceRoomOptions.CreateLightshipRoomOptions(
            roomName,
            MAX_AMOUNT_CLIENTS_ROOM,
            "MockColocalizationDemo"
        );
        _sharedSpaceManager.StartSharedSpace(mockTrackingArgs, roomArgs);
        return;
    }

    if (_sharedSpaceManager.GetColocalizationType() == SharedSpaceManager.ColocalizationType.ImageTrackingColocalization)
    {
        var imageTrackingOptions = ISharedSpaceTrackingOptions.CreateImageTrackingOptions(
            _targetImage, _targetImageSize
        );
        var roomArgs = ISharedSpaceRoomOptions.CreateLightshipRoomOptions(
          roomName,
          MAX_AMOUNT_CLIENTS_ROOM,
          "ImageColoalization"  
        );
        _sharedSpaceManager.StartSharedSpace(imageTrackingOptions, roomArgs);
    }
}
```

#### 2. 클라이언트가 세션에 참여
- 클라이언트는 동일한 룸 이름과 프로젝트 ID를 사용하여 세션에 참여합니다.
- 클라이언트는 StartSharedSpace 메서드를 호출하여 호스트가 생성한 세션에 참여합니다.

### 호스트와 클라이언트의 네트워킹 흐름
1. 호스트는 StartSharedSpace를 호출하여 프로젝트 ID와 룸 이름으로 새로운 AR 세션을 시작합니다.
2. 클라이언트는 동일한 프로젝트 ID와 룸 이름을 사용하여 해당 세션에 참여합니다.
3. 호스트와 클라이언트는 같은 프로젝트 ID와 룸 이름을 공유하여 서로의 AR 공간을 인식하고 상호작용합니다.

```
void CreateGameHost()
{
    isHost = true;
    OnStartSharedSpaceHost?.Invoke();
}
```
이 메서드는 isHost 변수를 true로 설정하여 StartGame 메서드가 NetworkManager.Singleton.StartHost()를 호출하게 합니다. 이로써 호스트가 새로운 AR 세션을 시작하게 됩니다.

```
void JoinGameClient()
{
    isHost = false;
    OnJoinSharedSpaceClient?.Invoke();
}
```
이 메서드는 isHost 변수를 false로 설정하여 StartGame 메서드가 NetworkManager.Singleton.StartClient()를 호출하게 합니다. 이로써 클라이언트가 AR 세션에 참여하게 됩니다.

### 이해를 돕기 위한 비유
- 프로젝트 ID는 마치 집의 주소와 같습니다. 모든 사람들이 이 주소를 알고 있어야 집에 들어올 수 있습니다.
- 룸 이름은 집 안의 방 번호와 같습니다. 같은 집(프로젝트 ID) 안에 여러 방(룸)이 있을 수 있습니다. 각 방에 들어가기 위해서는 방 번호(룸 이름)를 알아야 합니다.