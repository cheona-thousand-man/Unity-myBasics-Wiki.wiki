## async / await 개요
### async
- 메서드를 비동기적으로 실행할 수 있도록 표시하는 키워드
- async로 표시된 메서드는 Task 또는 Task<T> 반환
- 메서드 내부에서 await 사용 가능

### await
- 비동기 작업의 완료를 기다리면서 현재 스레드를 블로킹하지 않고 다른 작업을 수행할 수 있도록 해주는 키워드
- await는 async로 표시된 메서드 내에서만 사용 가능

> 이 두 키워드는 C# 5.0부터 도입된 기능으로, Unity에서는 C# 7.0 이상을 사용하여 비동기 작업을 처리할 때 유용합니다.

## Unity에서 async / await 사용
- Unity에서는 비동기 작업을 처리할 때 async와 await를 사용하여 
  - 게임의 프레임률 유지
  - 네트워크 요청  
  - 파일 I/O
  - 데이터베이스 쿼리 등 시간이 걸리는 작업 효율적으로 처리
  
### 1. 비동기 메서드 정의
- 비동기 메서드는 async 키워드로 정의하고, Task 반환
- 예를 들어, 웹에서 데이터를 비동기적으로 가져오는 메서드는 다음과 같이 작성
```C#
using System.Threading.Tasks;
using UnityEngine;
using UnityEngine.Networking;

public class Example : MonoBehaviour
{
    private async void Start()
    {
        string data = await FetchDataAsync("https://api.example.com/data");
        Debug.Log(data);
    }

    private async Task<string> FetchDataAsync(string url)
    {
        using (UnityWebRequest webRequest = UnityWebRequest.Get(url))
        {
            await webRequest.SendWebRequest();
            if (webRequest.result == UnityWebRequest.Result.Success)
            {
                return webRequest.downloadHandler.text;
            }
            else
            {
                Debug.LogError("Error: " + webRequest.error);
                return null;
            }
        }
    }
}
```

### 2. await를 사용하여 비동기 작업 기다리기
- await는 비동기 작업이 완료될 때까지 기다리며, 메서드의 실행 블로킹X 
- 위 예제에서 await webRequest.SendWebRequest()는 네트워크 요청이 완료될 때까지 기다리지만, Unity의 메인 스레드는 계속해서 다른 작업을 처리 가능

### 3. Unity의 메인 스레드와 비동기 작업
- Unity에서는 대부분의 Unity API가 메인 스레드에서만 실행될 수 있으므로, 비동기 작업의 결과를 메인 스레드에서 처리
- async와 await를 사용하여 비동기 작업을 실행한 후, 결과를 메인 스레드에서 안전하게 처리

## 비동기 프로그래밍의 장점
### 1. 성능 향상
- 비동기 작업을 통해 긴 시간 동안 블로킹이 발생하지 않으므로, 게임 성능 유지에 도움
- 특히 네트워크 요청이나 파일 I/O 같은 작업에서 유용

### 2. 자원 활용 최적화
- async와 await를 사용하면 CPU 자원을 보다 효율적으로 사용
- I/O 작업이나 네트워크 요청을 비동기적으로 처리하면, CPU가 다른 작업을 처리할 수 있는 시간 확보 가능

### 3. 코드 가독성
- 비동기 작업을 async와 await로 구현하면, 콜백 기반의 복잡한 코드 구조 회피 
- 코드가 보다 직관적이고 가독성 좋음