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
## 클래스
- Portal : 맵내의 이동 포탈 클래스입니다

### 멤버변수

### 메서드
```C#
    public PortalState State => _state;
```
- 포탈 상태값 반환
```C#
    public void SetState(PortalState state, Node node)
    {
        _state = state;
        _node = node;

        switch (state)
        {
            case PortalState.Up:
                _portal.color = Color.red;
                break;
            case PortalState.Down:
                _portal.color = Color.blue;
                break;
            case PortalState.All:
                _portal.color = Color.white;
                break;
            default:
                break;
        }
    }
```
- 포탈 상태 설정
```C#
    /// <summary>
    /// 방향키 위 : PortalState.Up, 방향키 아래 : PortalState.Down 으로 전달
    /// </summary>
    /// <param name="state">이동 State</param>
    /// <returns>목적지 position, null일경우 이동하지 말기</returns>
    public Vector3? Teleport(PortalState state)
    {
        Vector3? destination = null;
        switch (state)
        {
            case PortalState.Up:
                // move
                if (_node.left != null)
                    destination = _node.left.mapSpawnPoint;
                break;
            case PortalState.Down:
                // move
                if (_node.right != null)
                    destination = _node.right.mapSpawnPoint;
                break;
            case PortalState.All:
                break;
            default:
                break;
        }

        return destination;
    }
```
- 이동 position 반환
***