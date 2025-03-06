담당자 : 김민경
기간 : 2025.02.10 ~ 2025.02.28 (고정)
- 담당자 : 
- 기간 : 2025.02.10 ~ 2025.02.28 (고정)

## 클래스
- BinaryTreeMapGenerator : 이진 트리를 기반으로 그리드로 나눈 맵에 랜덤하게 타일맵을 생성

### 멤버변수
```C#
public SerializedDictionary<int, List<Node>> levels = new SerializedDictionary<int, List<Node>>(); // int : 층(y), List<Node> : 노드
public SerializedDictionary<int, int> floorWidthPair = new SerializedDictionary<int, int>();
```
- levels는 층별 노드 목록을 정리해놓은 dictionary입니다
- floorWidthPair는 층별 공간 수용량을 정리해놓은 dictionary입니다
### 메서드
- public 메서드 없음
***
## 클래스
- Node : 이진 트리를 노드입니다

### 멤버변수
```C#
public int x; // X 좌표 (가로 위치)
public int y; // Y 좌표 (세로 위치)
public int length; // 길이
public Node parent;
public Node left;
public Node right;
public Vector3 mapSpawnPoint;
```
- 노드의 필수 요소가 들어가 있습니다
- mapSpawnPoint 는 노드로 생성되는 방의 스폰 포지션을 저장해두는 목적입니다.
### 메서드
```C#
    public Node(int x, int y)
    {
        this.x = x;
        this.y = y;
        this.length = 0; // 초기값
    }
```
- 노드 생성시 초기화됩니다.
***