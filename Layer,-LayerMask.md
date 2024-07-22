## Layer와 LayerMask 개념
### Layer
- Unity에서 Layer는 게임 오브젝트를 분류하는 데 사용
  - 예를 들어, "Player", "Enemy", "Ground" 등의 레이어를 만들어 특정 그룹에 속하는 오브젝트 쉽게 관리
- 각 게임 오브젝트는 하나의 레이어에 할당될 수 있으며, Inspector 창에서 설정

### LayerMask
- LayerMask는 여러 레이어를 비트마스크로 표현
  - 특정 레이어들의 조합
  - 여러 레이어를 동시에 선택하거나 제외할 수 있게 지원
  - **비트마스트(bitmask)** 비트 연산을 통해 특정 비트 위치를 선택하거나 조작하는 데 사용되는 값
- LayerMask는 주로 물리 연산(예: Raycasting, 충돌 감지)에서 특정 레이어만 고려하거나 무시하기 위해 사용

## LayerMask 사용 예시
### 1. 특정 레이어의 오브젝트만 감지하기 (Raycast)
```C#
void Update() {
    int layerMask = LayerMask.GetMask("Enemy");

    RaycastHit hit;
    if (Physics.Raycast(transform.position, transform.forward, out hit, 100f, layerMask)) {
        Debug.Log("Hit an enemy!");
    }
}
```
위 예제에서 LayerMask.GetMask("Enemy")는 "Enemy" 레이어에 해당하는 오브젝트만 Raycast의 타겟으로 고려

### 2. 여러 레이어를 포함하는 레이어마스크 생성
```C#
void Update() {
    int layerMask = LayerMask.GetMask("Enemy", "Ground");

    RaycastHit hit;
    if (Physics.Raycast(transform.position, transform.forward, out hit, 100f, layerMask)) {
        Debug.Log("Hit an enemy or the ground!");
    }
}
```
이 예제는 "Enemy"와 "Ground" 레이어에 속하는 오브젝트를 Raycast 타겟으로 설정

### 3. LayerMask 필터링 (비트 연산)
```C#
void Start() {
    int enemyLayer = LayerMask.NameToLayer("Enemy");
    int groundLayer = LayerMask.NameToLayer("Ground");

    int layerMask = (1 << enemyLayer) | (1 << groundLayer);

    Debug.Log("LayerMask: " + layerMask);
}
```
위 코드는 LayerMask.NameToLayer를 사용해 레이어 인덱스를 얻은 후, 비트 연산을 통해 여러 레이어를 포함하는 LayerMask 생성

## Inspector에서 Layer 설정
### Layer 추가
- Unity Editor 상단 메뉴에서 Edit > Project Settings > Tags and Layers 선택
- Layers 섹션에서 빈 슬롯에 새로운 레이어 이름 입력

### 게임 오브젝트에 레이어 할당
- 게임 오브젝트를 선택한 후, Inspector 창 상단의 Layer 드롭다운 메뉴를 사용해 해당 오브젝트에 레이어 할당

### 주의사항
- Unity 프로젝트에서는 최대 32개의 레이어(0~31) 사용 가능
- 기본적으로 제공되는 레이어(예: Default, TransparentFX, Ignore Raycast 등)는 프로젝트에 따라 필요에 맞게 사용하거나 커스터마이즈 가능