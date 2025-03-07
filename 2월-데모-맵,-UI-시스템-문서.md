- 담당자 : 
- 기간 : 2025.02.10 ~ 2025.02.28 (고정)

## BinaryTreeMapGenerator
### 클래스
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
## Node
### 클래스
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
## Portal
### 클래스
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
## TileMapController
### 클래스
- TileMapController : 타일맵을 생성하고 데이터를 저장합니다

### 멤버변수

### 메서드
```C#
    public void SetTilemap(Tilemap map)
    {
        _map = map;
    }
```
- 타일맵 생성
```C#
    public void AdjustGridSizeToFitScreen(Vector2 position, Vector2 gridSize, Vector2 gridCellRatio)
    {
        _map.layoutGrid.transform.position = position;
        _map.layoutGrid.cellSize = new Vector3(gridSize.x / gridCellRatio.x, gridSize.y / gridCellRatio.y, 1);
    }
```
- 그리드 사이즈 조정
```C#
    public void SetTile(MapTile type, Vector3 position)
    {
        if(_tiles == null || _tiles.Count == 0)
        {
            CustomLogger.Log("preset tile is empty");
            return;
        }

        Vector3Int pos = _map.WorldToCell(position);
        _map.SetTile(pos, _tiles[type]);
    }
```
- 타일설정
- Maptile type : 타일의 타입
- Vector3 position : 타일생성 위치
```C#
    public void SetTileXArea(MapTile type, Vector3 startPos, float width, bool isFlip = false)
    {
        Vector3Int startCell = _map.WorldToCell(startPos);

        // 지정된 크기만큼 타일을 SetTile()로 채우기
        for (int x = 0; x < width; x++)
        {
            Vector3Int tilePos = new Vector3Int(startCell.x + x, startCell.y, 0);
            _map.SetTile(tilePos, _tiles[type]);
        }
    }
```
- 가로로 여러개의 타일을 생성합니다
- Maptile type : 타일의 타입
- Vector3 startPos: 타일생성 위치
- float width: 가로길이
- bool isFlip : 타일 플립 여부, 기본값 false
```C#
    public void SetTileYArea(MapTile type, Vector3 startPos, float height, bool isFlip = false)
    {
        Vector3Int startCell = _map.WorldToCell(startPos);

        // 지정된 크기만큼 타일을 SetTile()로 채우기
        for (int y = 0; y < height; y++)
        {
            Vector3Int tilePos = new Vector3Int(startCell.x, startCell.y + y, 0);
            _map.SetTile(tilePos, _tiles[type]);
        }
    }
```
- 세로로 여러개의 타일을 생성합니다
- Maptile type : 타일의 타입
- Vector3 startPos: 타일생성 위치
- float height: 세로길이
- bool isFlip : 타일 플립 여부, 기본값 false
```C#
    public void SetTileArea(MapTile type, Vector3 startPos, float width, float height, bool enableCollider = true)
    {
        Vector3Int startCell = _map.WorldToCell(startPos);

        // 지정된 크기만큼 타일을 SetTile()로 채우기
        for (int x = 0; x < width; x++)
        {
            for (int y = 0; y < height; y++)
            {
                Vector3Int tilePos = new Vector3Int(startCell.x + x, startCell.y + y, 0);
                _map.SetTile(tilePos, _tiles[type]);
                if(!enableCollider)
                {
                    _map.SetColliderType(tilePos, Tile.ColliderType.None);
                }
            }
        }
    }
```
- 범위로 여러개의 타일을 생성합니다
- Maptile type : 타일의 타입
- Vector3 startPos: 타일생성 위치
- float width: 가로길이
- float height: 세로길이
- bool isFlip : 타일 플립 여부, 기본값 false
***
## GameManager
### 클래스
- 게임 상태를 관리하고 초기화 시점을 관리합니다. 
- 하위의 매니저 클래스를 생성합니다.

### 멤버변수
```C#
    public static Action OnGameLateInitAction;
    public static Action OnGameResetAction;
    public static Action<GameState> ChangeGameState;
```
- 순서대로 씬 로드 이후 초기화액션, 게임리셋액션, 상태변화액션입니다
### 메서드
***
## GlobalUIManager
### 클래스
- always on top이 되는 ui를 관리하는 클래스입니다.

### 멤버변수

### 메서드
```C#
    public GU_ProcessBar ProcessBar => _ProcessBar;
    public GU_GameOver GameOver => _GameOver;
```
- 글로벌 ui 요소인 클래스의 게터입니다.
## SceneController
### 클래스
- 씬이동을 관리하는 클래스입니다.

### 멤버변수

### 메서드
```C#
    public void StartScene(SceneName scene)
    {
        if(_loadedScene != null)
        {
            StopScene();
        }

        // Set State
        switch (scene)
        {
            case SceneName.Home:
                GameManager.ChangeGameState(GameState.Idle);
                break;
            case SceneName.Game:
                GameManager.ChangeGameState(GameState.Play);
                break;
            default:
                break;
        }

        _loadedSceneName = GameConstants.SCENE_NAMES[(int)scene];
        _loadedScene = StartCoroutine(LoadSceneAsync(_loadedSceneName));
    }
```
- 씬타입을 받아 실행시킵니다.
```C#
    public void StopScene()
    {
        if (_loadedScene != null)
        {
            CustomLogger.LogWarning($"완료되지 않은 씬({_loadedSceneName}) 로딩을 중지하였습니다.");
            StopCoroutine(_loadedScene);
        }
    }
```
- 진행중이던 씬 로딩을 멈춥니다.