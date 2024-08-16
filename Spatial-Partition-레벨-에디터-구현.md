## 공간 분할 개념이란
**Spatial Partition** 위치에 따라 정렬된 데이터 구조에서 객체를 대조하여 객체를 배치하는 가장 효율적인 방법 제공
- 렌더링 기술인 Ray Tracing 구현에서 자주 사용되는 공간 분할 과정에서 유래
- **바이너리 공간 분할binary space partitioning(BSP) 트리** 공간 분할 데이터 구조에 객체를 저장하여 가상 공간에서 객체를 구성하는 데 사용
  - 일련의 초평면을 사용하여 공간을 볼록 쌍으로 재귀적 세분화하는 3D 프로그래밍 기술
  - 존 카맥Jhon Carmeck이 이를 통해 <Doom>, <Quake> 개발
- 대규모 3차원 객체 집합에 대한 지오메트리geometry 쿼리 처리 향상  

### 1. 공간 분할 개념
- **분할 없이 적Enamy의 위치 조회** Raycasting으로 적의 위치 조회 → 적의 수가 늘어날 수록 비효율적    
![image](https://github.com/user-attachments/assets/3446a8ac-05cc-41cc-a465-1e22afb28dd6)
- **공간 분할에서 적Enamy의 위치 조회** 적이 포함된 Cell과 플레이어Player가 있는 Cell 위치를 비교하여 빠르게 조회 가능   
![image](https://github.com/user-attachments/assets/d7c5758d-361d-4255-80e5-0b8195a3a6d3)

### 2. 사용시기
- 한 씬Scene에서 많은 객체 집합을 구성하는 솔루션
- 공간적 관계를 추적하며면서 씬Scene의 광범위한 객체 모음 쿼리 고속화

## 공간 분할 예제 구현 
### 1. 구현 UML
![image](https://github.com/user-attachments/assets/9b661a8e-e020-4ad5-b2df-d677421bc79b)

### 2. 구현 시 고려사항
- 프로그래머는 (개발 초기 단계에서) 팀의 레벨 디자이너Level Designer를 위한 커스텀 레벨 에디터Custom Level Editor 구현 필요
- 레벨 디자이너는 각 레이스 트랙의 레이아웃을 직접 디자인
- 오토바이는 3D 세계를 직선으로 빠르게 주행
  - 분 단위의 레이스에서 메모리에 막대한 양의 에셋 필요
  - 디자이너는 방대한 레벨 편집   
  > 편집 단계나 런타임에서 매우 비효율적
- 단일 레이스 트랙을 세그먼트로 분리
  - 각 세그먼트는 개별적으로 편집
  - 하나의 트랙은 각 세그먼트의 특정한 조합   
![image](https://github.com/user-attachments/assets/5accf254-7d31-4f20-9af0-a472041d9367)
    - 레벨 디자이너틑 새로운 세그먼트 생성 & 다양한 시퀀심으로 새로운 트랙 작성 가능
    - 메모리에 트랙 전체 내용을 로드할 필요X
      - 플레이어의 현재 위치에서 적절한 세그먼트만 생성   
- **고려할 게임 특성**    
![image](https://github.com/user-attachments/assets/5f6ecb31-091c-45e6-9eae-e9fe51f5c6b0)
  - 실제로는 오토바이의 transform은 고정
    - 플레이어를 향해 트랙 세그먼트가 이동
    - 속도감/움직임을 시뮬레이션 하여 시각적 착시 제공
  - 플레이어는 앞만 볼 수 있음
    - 옆면 창이나 후방 카메라X
    - 트랙 세그먼트가 플레이어 시야 뒤로 갈 때 즉시 언로드 가능  