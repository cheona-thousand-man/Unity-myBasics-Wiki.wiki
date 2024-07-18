## Unity Netcode 네트워크 작동 원리
Unity Netcode를 사용하여 **호스트(윈도우 PC)** 와 클라이언트(안드로이드/아이폰) 간의 네트워킹을 설정하려면 호스트의 IP 주소와 포트 번호를 클라이언트가 알아야 합니다. 이 정보를 클라이언트가 사용하여 호스트와 연결할 수 있습니다.

### Unity Netcode에서의 네트워킹 기본 원리
Unity Netcode는 서버-클라이언트 아키텍처를 기반으로 하며, 네트워크 통신을 위해 IP 주소와 포트 번호를 사용하여 클라이언트와 서버 간의 연결을 설정합니다.

#### 1. 호스트와 클라이언트의 개념
- 호스트 (Host): 서버와 클라이언트 역할을 모두 수행하며, 게임의 상태를 관리하고 클라이언트의 요청을 처리합니다.
- 클라이언트 (Client): 호스트에 연결되어 게임 상태를 동기화하고, 게임의 동작을 요청합니다.
#### 2. 호스트의 IP 주소와 포트 설정
- 호스트의 IP 주소와 포트는 클라이언트가 호스트에 연결하기 위해 알아야 하는 정보입니다.
- 포트는 네트워크 통신의 접속 지점을 정의하며, 호스트가 클라이언트의 요청을 수신하는 포트를 설정합니다.

### 호스트와 클라이언트 연결 방법
#### 1. 호스트 시작 코드
호스트는 NetworkManager의 StartHost() 메서드를 호출하여 시작합니다. 이때 자동으로 IP 주소와 포트가 설정됩니다.

```
public void StartHost()
{
    NetworkManager.Singleton.StartHost();
}
```
StartHost() 메서드 호출 시, 호스트는 기본적으로 127.0.0.1 (로컬 호스트 IP)와 7777 포트를 사용합니다. 이러한 기본 값은 필요에 따라 변경할 수 있습니다.

#### 2. 클라이언트 연결 코드
클라이언트는 NetworkManager의 StartClient() 메서드를 호출하여 호스트에 연결합니다. 이때 호스트의 IP 주소와 포트를 지정합니다.

```
public void ConnectToHost(string hostIpAddress, ushort port)
{
    NetworkManager.Singleton.NetworkConfig.NetworkTransport = new UnityTransport
    {
        ConnectionData = new UnityTransport.ConnectionData
        {
            Address = hostIpAddress,
            Port = port
        }
    };
    
    NetworkManager.Singleton.StartClient();
}
```
클라이언트가 호스트의 IP 주소와 포트를 알고 있어야 연결할 수 있습니다. 이 정보는 게임의 설정 화면에서 입력 받을 수 있습니다.

### 호스트와 클라이언트 연결 과정
#### 1. 호스트 설정
- 호스트는 StartHost() 메서드를 호출하여 네트워크 서버를 시작합니다.
- 기본적으로 127.0.0.1 IP 주소와 7777 포트를 사용하여 클라이언트의 연결 요청을 수신합니다.

#### 2.클라이언트 설정
- 클라이언트는 NetworkManager.Singleton.NetworkConfig.NetworkTransport를 사용하여 호스트의 IP 주소와 포트를 설정합니다.
- StartClient() 메서드를 호출하여 호스트에 연결합니다.

### 호스트와 클라이언트의 연결 예시
다음은 호스트와 클라이언트 간의 연결을 설정하는 전체 코드 예시입니다.

```
// Host Setup
public void StartHost()
{
    NetworkManager.Singleton.StartHost();
}

// Client Setup
public void ConnectToHost(string hostIpAddress, ushort port)
{
    var transport = NetworkManager.Singleton.GetComponent<UnityTransport>();
    transport.SetConnectionData(hostIpAddress, port, null);

    NetworkManager.Singleton.StartClient();
}
```

### 다양한 플랫폼에서의 IP 주소와 포트 설정
각 플랫폼에서의 IP 주소와 포트 설정은 기본적으로 Unity에서 제공하는 NetworkManager를 사용하여 자동으로 처리됩니다. 하지만, 디버깅이나 테스트 목적으로는 수동으로 설정할 수 있습니다.

#### 윈도우 PC에서의 호스트 설정
IP 주소를 확인하여 클라이언트에 전달합니다.
포트는 기본적으로 7777이지만, 다른 포트를 사용할 수도 있습니다.
#### 안드로이드 및 iOS에서의 클라이언트 설정
호스트의 IP 주소와 포트 번호를 입력하여 클라이언트가 호스트에 연결되도록 설정합니다
