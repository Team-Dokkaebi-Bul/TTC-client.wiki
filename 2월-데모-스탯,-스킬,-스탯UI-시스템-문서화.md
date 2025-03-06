# 2월 데모 시스템 문서화

- 담당자: 옥동은(@Noong2)
- 기간: 2025.02.10 ~ 2025.02.28

## 1. 스탯 시스템

### StatDefinitionSO

스탯의 기본 정의를 담당하는 ScriptableObject 클래스입니다.

#### 클래스

```csharp
[CreateAssetMenu(fileName = "NewStatDefinition", menuName = "Stats/Stat Definition")]
public class StatDefinitionSO : ScriptableObject
```

#### 멤버 변수

```csharp
public string statName
```

- 스탯의 이름을 저장합니다.

```csharp
public string description
```

- 스탯의 설명을 저장합니다.

```csharp
public float defaultValue
```

- 스탯의 기본값을 저장합니다.

```csharp
public float minValue
```

- 스탯의 최소값을 저장합니다.

```csharp
public float maxValue
```

- 스탯의 최대값을 저장합니다.

### StatPresetSO

캐릭터나 아이템의 기본 스탯 설정을 정의하는 ScriptableObject입니다.

#### 클래스

```csharp
[CreateAssetMenu(fileName = "NewStatPreset", menuName = "Stats/Stat Preset")]
public class StatPresetSO : ScriptableObject
```

#### 멤버 변수

```csharp
public List<StatValue> stats
```

- 스탯 값들의 리스트입니다.
- 각 항목은 스탯 정의와 초기값을 포함합니다.

#### 내부 클래스

```csharp
[Serializable]
public class StatValue
```

- 스탯의 정의와 초기값을 함께 저장하는 내부 클래스입니다.

##### 멤버 변수

```csharp
public StatDefinitionSO stat
```

- 스탯의 정의 정보입니다.

```csharp
public float value
```

- 스탯의 초기값입니다.

### StatDatabaseSO

게임에서 사용 가능한 모든 스탯을 관리하는 중앙 저장소입니다.

#### 클래스

```csharp
[CreateAssetMenu(fileName = "StatDatabase", menuName = "Stats/Stat Database")]
public class StatDatabaseSO : ScriptableObject
```

#### 멤버 변수

```csharp
public List<StatDefinitionSO> availableStats
```

- 사용 가능한 모든 스탯 정의들의 리스트입니다.

#### 메서드

```csharp
public void Initialize()
```

- 스탯 데이터베이스를 초기화합니다.
- availableStats의 모든 스탯을 딕셔너리에 등록합니다.

```csharp
public StatDefinitionSO GetStatDefinition(string statName)
```

- 지정된 이름의 스탯 정의를 반환합니다.
- 매개변수: statName - 찾을 스탯의 이름
- 기대값: StatDefinitionSO 객체 또는 null

### BasicStat

개별 스탯의 실제 값을 관리하는 클래스입니다.

#### 클래스

```csharp
public class BasicStat
```

#### 메서드

```csharp
public float BaseValue { get; set; }
```

- 스탯의 기본값을 가져오거나 설정합니다.

```csharp
public float CurrentValue { get; }
```

- 스탯의 현재 값을 반환합니다.
- \_definition의 minValue와 maxValue 사이로 제한됩니다.

```csharp
public BasicStat(StatDefinitionSO definition, float initialValue)
```

- 스탯을 초기화합니다.
- 매개변수:
  - definition: 스탯의 정의 정보
  - initialValue: 초기값

### StatContainer

하나의 개체가 가진 여러 스탯들을 관리하는 컨테이너입니다.

#### 클래스

```csharp
public class StatContainer
```

#### 메서드

```csharp
public bool HasStat(string statName)
```

- 지정된 이름의 스탯이 존재하는지 확인합니다.
- 매개변수: statName - 확인할 스탯의 이름
- 기대값: 스탯이 존재하면 true, 없으면 false

```csharp
public float GetStatValue(string statName)
```

- 지정된 이름의 스탯의 현재 값을 반환합니다.
- 매개변수: statName - 찾을 스탯의 이름
- 기대값: 스탯의 현재 값 또는 0f (스탯이 없는 경우)

```csharp
public void SetStatValue(string statName, float value)
```

- 지정된 이름의 스탯의 기본값을 설정합니다.
- 매개변수:
  - statName: 설정할 스탯의 이름
  - value: 설정할 값

```csharp
public void AddStat(StatDefinitionSO statDefinition, float initialValue)
```

- 새로운 스탯을 추가합니다.
- 매개변수:
  - statDefinition: 추가할 스탯의 정의
  - initialValue: 초기값

```csharp
public Dictionary<string, float> GetAllStats()
```

- 모든 스탯의 현재 값을 반환합니다.
- 기대값: 스탯 이름과 현재 값을 담은 딕셔너리

### StatComponent

스탯을 관리하는 컴포넌트입니다.

#### 클래스

```csharp
public class StatComponent : MonoBehaviour
```

#### 메서드

```csharp
public bool HasStat(string statName)
```

- 지정된 이름의 스탯이 존재하는지 확인합니다.
- 매개변수: statName - 확인할 스탯의 이름
- 기대값: 스탯이 존재하면 true, 없으면 false

```csharp
public float GetStatValue(string statName)
```

- 지정된 이름의 스탯의 현재 값을 반환합니다.
- 매개변수: statName - 찾을 스탯의 이름
- 기대값: 스탯의 현재 값

```csharp
public void SetStatValue(string statName, float value)
```

- 지정된 이름의 스탯의 값을 설정합니다.
- 매개변수:
  - statName: 설정할 스탯의 이름
  - value: 설정할 값
- 스탯이 없는 경우 경고 로그를 출력합니다.

```csharp
public StatPresetSO GetStatPreset()
```

- 현재 설정된 StatPreset을 반환합니다.
- 기대값: StatPresetSO 객체

```csharp
public void SetStatPreset(StatPresetSO preset)
```

- 새로운 StatPreset을 설정하고 스탯을 초기화합니다.
- 매개변수: preset - 설정할 StatPreset

```csharp
public Dictionary<string, float> GetAllStats()
```

- 모든 스탯의 현재 값을 반환합니다.
- 기대값: 스탯 이름과 현재 값을 담은 딕셔너리

### StatModifier

스탯 수정자를 관리하는 클래스입니다.

#### 클래스

```csharp
public class StatModifier
```

#### 메서드

```csharp
public StatModifier(StatModifierPresetSO preset, StatComponent target)
```

- 스탯 수정자를 초기화합니다.
- 매개변수:
  - preset: 수정자 설정
  - target: 수정자를 적용할 대상

```csharp
public void Apply()
```

- 수정자를 대상에게 적용합니다.
- 지속시간이나 반복 적용이 설정된 경우 코루틴을 시작합니다.

```csharp
public void Remove()
```

- 수정자를 제거하고 스탯 값을 원래대로 되돌립니다.

### StatModifierPresetSO

버프, 디버프, 장비 효과 등의 스탯 수정자를 정의하는 ScriptableObject입니다.

#### 클래스

```csharp
[CreateAssetMenu(fileName = "NewModifierPreset", menuName = "Stats/Modifier Preset")]
public class StatModifierPresetSO : ScriptableObject
```

#### 멤버 변수

```csharp
public string modifierName
```

- 수정자의 이름입니다.

```csharp
public List<ModifierData> modifiers
```

- 적용할 수정자들의 리스트입니다.

```csharp
public float duration
```

- 수정자의 지속 시간입니다.
- 0: 영구 지속

```csharp
public float interval
```

- 반복 적용 간격(초)입니다.
- 기본값: 1f

```csharp
public bool isRepeatable
```

- 반복 적용 여부입니다.
- 기본값: false

#### 내부 클래스

```csharp
[Serializable]
public class ModifierData
```

- 스탯 수정자의 상세 정보를 담는 내부 클래스입니다.

##### 멤버 변수

```csharp
public StatDefinitionSO targetStat
```

- 수정자가 적용될 대상 스탯입니다.

```csharp
public ModifierType type
```

- 수정자의 타입입니다.

```csharp
public float value
```

- 수정자가 적용할 값입니다.

```csharp
public int order
```

- 수정자의 적용 순서입니다.

## 2. 스킬 시스템

### ISkill

모든 스킬이 구현해야 하는 기본 인터페이스입니다.

#### 인터페이스

```csharp
public interface ISkill
```

### BaseSkill

모든 스킬의 기본 클래스입니다.

#### 클래스

```csharp
public abstract class BaseSkill : MonoBehaviour, ISkill
```

#### 메서드

```csharp
public bool CanUse { get; }
```

- 스킬을 사용할 수 있는지 여부를 반환합니다.
- 재사용 대기 시간이 0이고 실행 중이 아닐 때 true를 반환합니다.

```csharp
public float Cooldown { get; }
```

- 현재 남은 재사용 대기 시간을 반환합니다.

```csharp
public virtual void UpdateCooldown()
```

- 스킬의 재사용 대기 시간을 업데이트합니다.
- 매 프레임마다 호출되어야 합니다.

```csharp
public abstract void Execute()
```

- 스킬을 실행합니다.
- 하위 클래스에서 반드시 구현해야 합니다.

### AttackSkill

기본 공격 스킬을 구현하는 클래스입니다.

#### 클래스

```csharp
public class AttackSkill : BaseSkill
```

#### 멤버 변수

```csharp
[SerializeField] private float _attackDuration
```

- 공격 지속 시간입니다.
- 기본값: 0.5f

```csharp
[SerializeField] private float _attackRange
```

- 공격 범위입니다.
- 기본값: 1f

```csharp
[SerializeField] private int _attackDamage
```

- 공격 데미지입니다.
- 기본값: 10

```csharp
[SerializeField] private LayerMask _enemyLayer
```

- 적 레이어 마스크입니다.

#### 메서드

```csharp
public override void Execute()
```

- 공격 스킬을 실행합니다.
- 범위 내의 적에게 데미지를 입힙니다.
- 재사용 대기 시간을 체크하고 적용합니다.

### DashSkill

대시 스킬을 구현하는 클래스입니다.

#### 클래스

```csharp
public class DashSkill : BaseSkill
```

#### 멤버 변수

```csharp
[SerializeField] private float _dashSpeed
```

- 대시 시 이동 속도입니다.
- 기본값: 30f

```csharp
[SerializeField] private float _dashDistance
```

- 대시할 최대 거리입니다.
- 기본값: 5f

#### 메서드

```csharp
public override void Execute()
```

- 대시 스킬을 실행합니다.
- 지정된 방향으로 빠르게 이동합니다.
- 벽에 부딪히면 대시가 중단됩니다.
- 재사용 대기 시간을 체크하고 적용합니다.

### SlideSkill

슬라이드 스킬을 구현하는 클래스입니다.

#### 클래스

```csharp
public class SlideSkill : BaseSkill
```

#### 멤버 변수

```csharp
[SerializeField] private float _slideSpeed
```

- 슬라이드 시 이동 속도입니다.
- 기본값: 15f

```csharp
[SerializeField] private float _slideDistance
```

- 슬라이드할 최대 거리입니다.
- 기본값: 5f

```csharp
[SerializeField] private float _groundCheckDistance
```

- 지면 체크를 위한 레이캐스트 거리입니다.
- 기본값: 2f

```csharp
[SerializeField] private LayerMask _groundLayer
```

- 지면 레이어 마스크입니다.

#### 메서드

```csharp
public override void Execute()
```

- 슬라이드 스킬을 실행합니다.
- 캐릭터를 낮은 자세로 이동시킵니다.
- 벽에 부딪히면 슬라이딩이 중단됩니다.
- 재사용 대기 시간을 체크하고 적용합니다.

## 3. UI 시스템

### UIManager

게임의 모든 UI를 관리하는 매니저 클래스입니다.

#### 메서드

```csharp
public void Init()
```

- UI 매니저를 초기화합니다.
- Canvas를 생성하고 UI 프리팹들을 로드합니다.

```csharp
public void InitializeStatWindow(StatComponent statComponent)
```

- 스탯창 UI를 초기화합니다.
- 매개변수: statComponent - 플레이어의 스탯 컴포넌트

```csharp
public void UpdateHealthBar(float currentHealth, float maxHealth)
```

- 체력바 UI를 업데이트합니다.
- 매개변수:
  - currentHealth: 현재 체력
  - maxHealth: 최대 체력

```csharp
public void RefreshStatWindow()
```

- 스탯창 UI를 새로고침합니다.
- 현재 스탯 정보를 반영합니다.

```csharp
public void OnUpdate()
```

- 매 프레임마다 UI 상태를 업데이트합니다.
- 스탯창 토글 입력을 처리합니다.

### HealthBarUI

플레이어의 체력을 표시하는 UI 컴포넌트입니다.

#### 멤버 변수

```csharp
[SerializeField] private Image _backgroundImage
```

- 체력바의 배경 이미지입니다.

```csharp
[SerializeField] private Image _fillImage
```

- 체력 게이지를 표시하는 이미지입니다.

#### 메서드

```csharp
public void UpdateHealth(float currentHealth, float maxHealth)
```

- 체력바 UI를 업데이트합니다.
- 매개변수:
  - currentHealth: 현재 체력
  - maxHealth: 최대 체력
- 기대값: fillImage의 fillAmount가 0~1 사이의 값으로 업데이트됩니다.

### StatElementUI

개별 스탯 항목을 표시하는 UI 컴포넌트입니다.

#### 멤버 변수

```csharp
[SerializeField] private TextMeshProUGUI _statNameText
```

- 스탯의 이름을 표시하는 텍스트입니다.

```csharp
[SerializeField] private TextMeshProUGUI _statValueText
```

- 스탯의 값을 표시하는 텍스트입니다.

#### 메서드

```csharp
public void Initialize(string statName, float value)
```

- 스탯 요소 UI를 초기화합니다.
- 매개변수:
  - statName: 표시할 스탯의 이름
  - value: 표시할 스탯의 값

### StatWindowUI

캐릭터의 전체 스탯을 표시하는 창 UI입니다.

#### 멤버 변수

```csharp
[SerializeField] private CanvasGroup _canvasGroup
```

- UI 요소의 그룹을 관리하는 CanvasGroup입니다.

```csharp
[SerializeField] private Transform _statContainer
```

- 스탯 요소들의 부모 Transform입니다.

```csharp
[SerializeField] private StatElementUI _statElementPrefab
```

- 개별 스탯 요소의 프리팹입니다.

#### 메서드

```csharp
public void Toggle()
```

- 스탯창의 표시/숨김을 토글합니다.

```csharp
public void UpdateStats(StatComponent statComponent)
```

- 스탯창의 내용을 업데이트합니다.
- 매개변수: statComponent - 업데이트할 스탯 컴포넌트

## 4. 기타 시스템

### Managers

게임의 핵심 매니저들을 관리하는 싱글톤 클래스입니다.

#### 메서드

```csharp
public static Managers Instance { get; }
```

- 싱글톤 인스턴스를 반환하는 프로퍼티입니다.
- 초기화되지 않은 경우 자동으로 초기화합니다.

```csharp
public static InputManager Input { get; }
```

- 입력 관리를 담당하는 InputManager 인스턴스를 반환합니다.

```csharp
public static UIManager UI { get; }
```

- UI 관리를 담당하는 UIManager 인스턴스를 반환합니다.

### InputManager

게임의 모든 입력을 처리하는 매니저 클래스입니다.

#### 멤버 변수

```csharp
public Action KeyAction
```

- 키 입력이 발생할 때마다 호출되는 이벤트입니다.

#### 메서드

```csharp
public float MoveInput { get; }
```

- 좌우 이동 입력값을 반환합니다.
- -1: 왼쪽, 0: 정지, 1: 오른쪽

```csharp
public bool IsJumpPressed { get; }
```

- 점프 키가 눌렸는지 여부를 반환합니다.

```csharp
public void OnUpdate()
```

- 매 프레임마다 입력을 처리합니다.
- 이동, 점프, 스킬 입력을 감지합니다.

```csharp
public bool IsAttackPressed()
```

- 공격 키(A)가 눌렸는지 확인합니다.
- 기대값: true(눌림) 또는 false(안눌림)

```csharp
public bool IsDashPressed()
```

- 대시 키(S)가 눌렸는지 확인합니다.
- 기대값: true(눌림) 또는 false(안눌림)

```csharp
public bool IsSlidePressed()
```

- 슬라이드 키(D)가 눌렸는지 확인합니다.
- 기대값: true(눌림) 또는 false(안눌림)

```csharp
public bool IsStatWindowTogglePressed()
```

- 스탯창 토글 키(Tab)가 눌렸는지 확인합니다.
- 기대값: true(눌림) 또는 false(안눌림)

### CameraController

게임의 카메라를 제어하는 클래스입니다.

#### 멤버 변수

```csharp
[SerializeField] private Transform _target
```

- 카메라가 따라갈 대상의 Transform입니다.
- 기본값: null (Start에서 "Player" 태그를 가진 오브젝트를 찾아 할당)

```csharp
[SerializeField] private float _smoothSpeed
```

- 카메라 이동의 부드러움을 조절하는 값입니다.
- 기본값: 5f

```csharp
[SerializeField] private Vector3 _offset
```

- 카메라와 대상 사이의 거리와 높이를 설정하는 값입니다.
- 기본값: new Vector3(0f, 2f, -10f)

### TestController

플레이어의 기본적인 움직임과 스킬을 제어하는 클래스입니다.

#### 멤버 변수

```csharp
[SerializeField] private float maxSpeed
```

- 플레이어의 최대 이동 속도입니다.
- 기본값: 8f

```csharp
[SerializeField] private float acceleration
```

- 플레이어의 가속도입니다.
- 기본값: 50f

```csharp
[SerializeField] private float deceleration
```

- 플레이어의 감속도입니다.
- 기본값: 50f

```csharp
[SerializeField] private float jumpForce
```

- 점프 시 적용되는 힘의 크기입니다.
- 기본값: 15f

```csharp
[SerializeField] private float jumpBufferTime
```

- 점프 입력을 버퍼링하는 시간입니다.
- 기본값: 0.2f

```csharp
[SerializeField] private float coyoteTime
```

- 지면에서 떨어지기 전까지 점프가 가능한 시간입니다.
- 기본값: 0.2f

```csharp
[SerializeField] private float fallMultiplier
```

- 낙하 시 적용되는 중력 배율입니다.
- 기본값: 2.5f

```csharp
[SerializeField] private float rayLength
```

- 지면 감지를 위한 레이캐스트의 길이입니다.
- 기본값: 2f
