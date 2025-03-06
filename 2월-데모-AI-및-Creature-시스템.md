- 당담자 : 이주현(@griiim134)
- 기간 : 2025.02.10 ~ 2025.02.28

## BehaviourComponent
- 생성한 Creature의 행동을 FSM 기반으로 실행하는 클래스입니다.
- 델리게이트인 CreatureBehave를 등록해서, 실행하고 변경하는 역할을 합니다.
- CreatureBehave의 선언은 다음과 같습니다.
```C#
public delegate void CreatureBehave();
```
- 이때 CreatureBehave는 ECreatureStatus enum 값과 1대1로 매칭됩니다.
- ECreatureStatus는 아래와 같이 구성되어 있으며, 새로운 상태가 필요한 경우 추가해 줍니다.
```C#
public enum ECreatureStatus
{
    Start, Idle, Air, Jump, Attack, Stop, Charming, Damaged, Dead
}
```

### 메서드
#### AddBehaviour
```C#
public void AddBehaviour(ECreatureStatus status, CreatureBehave behaviour);
```
- 상태에 맞는 행동 정의를 등록합니다.
- 매개변수
    - `status` : ECreatureStatus 값이 들어갑니다.
    - `behaviour` : 델리게이트 함수가 들어가며, null이 입력될 수 없습니다.
- 기대값
    - 동일한 status가 없다면, 해당 status에 대한 behaviour가 등록됩니다.
    - 동일한 status가 있다면, 무시됩니다.
- 예시
```C#
BehaviourComponent _behaviour;
private void OnIdle() { ... }
private void OnJump() { ... }

void Awake()
{
    _behaviour.AddBehaviour(ECreatureStatus.Idle, OnIdle); // Idle 등록
    _behaviour.AddBehaviour(ECreatureStatus.Jump, OnJump); // Jump 등록
}
```

#### InitBehaviour
```C#
public void InitBehaviour(ECreatureStatus status);
```
- 초기상태를 설정합니다.
- 매개변수
    - `status` : 초기화할 상태를 입력합니다. 만일 해당 상태가 등록되어 있지 않은 경우, 무시됩니다.
- 기대값
    - 지정한 상태로 초기 설정이 됩니다.
- 예시
```C#
void Awake()
{
    _behaviour.InitBehaviour(ECreatureStatus.Idle); // Idle 상태에서 시작
}
```

#### GetStatus
```C#
public ECreatureStatus GetStatus();
```
- 현재 상태를 반환합니다.
- 기대값
    - 현재 실행되고 있는 상태가 무엇인지 알려줍니다.
- 예시
```C#
var status = GetStatus();
switch(status)
{
   ...
}
```

#### ChangeStatus
```C#
public void ChangeStatus(ECreatureStatus status);
```
- 현재 상태를 지정한 상태로 변경합니다.
- 매개변수
    - `status` : 변경할 상태를 입력합니다.
- 기대값
    - 지정한 상태로 변경합니다.
    - 만일 지정한 상태가 등록되어 있지 않은 경우, 아무런 행동도 하지 않습니다.
- 예시
```C#
if (!IsGroundForward()) // 전방에 땅이 없는 경우
    _behaviour.ChangeStatus(ECreatureStatus.Jump); // Jump상태로 변경합니다.
```

#### Behave()
```C#
public void Behave();
```
- 현재 상태에 해당하는 델리게이트를 실행합니다.
- FixedUpdate에서 실행되어야 합니다.
```C#
void FixedUpdate()
{
    _behaviour.Behave();
    ...   
}
```

---

## ACreature
- 생성될 모든 Creature의 부모 (추상)클래스입니다.
- Creature가 가지고 있어야 할 것들을 모두 가지고 있습니다.

### 맴버 변수
```C#
public float damage;
```
- 공격력 수치를 설정하는 값입니다.
```C#
public float attackRange;
```
- 공격 범위를 설정하는 값입니다.
```C#
public bool isAttack;
```
- 현재 공격중인지 판단하는 값입니다.
- 초기 값은 `false` 입니다.
```C#
public StatPresetSO preset;
```
- 스탯 시스템의 프리셋을 설정하는 값입니다.
- 해당 오브젝트에 따라 몬스터의 스탯이 변경됩니다.
```C#
public StatModifierPresetSO modifierPreset;
```
- 스탯 시스템의 수정자를 설정하는 값입니다.
- 해당 오브젝트에 따라 버프와 너프 상태가 결정됩니다.
```C#
public StatModifier currentModifier;
```
- 읽기 전용 수정자입니다.
- 버프 상태에 따른 수정자로 변경됩니다.

### 메서드
#### OnCollider
```C#
public Collider2D OnCollider(Vector2 position);
```
- 공격 범위 내에 플레이어가 있는지 확인합니다.
- 매개변수
    - `position` : Creature의 위치 값을 넣어줍니다.
- 기대값
    - 공격 범위에 플레이어가 있다면, null 이 아닌 Collider2D 값이 반환됩니다.
- 예시
```C#
var collider = OnCollider(transform.position);
if (collider != null)
{
    if (collider.gameObject.TryGetComponent<Player>(out var player))
    {
        player.Attack(damage);
    }
}
```

#### BeAttacked
```C#
abstract public void BeAttacked(in float point, in StatModifier modifier);
```
- 공격을 받았을 때 외부에서 실행되는 함수입니다.
- 추상 메서드이며, 반드시 자식 클래스에서 구현되어야 합니다.
- 매개변수
    - `point` : 얼마만큼의 데미지를 받았는지 입력합니다.
    - `modifier` : 수정자를 입력하며, null 값 역시 유효합니다.
- 기대값
    - 입력값에 맞는 데미지를 받고, 체력이 내려갑니다.
- 예시
```C#
if (collider.gameObject.TryGetComponent<ACreature>(out var creature))
{
    creature.BeAttaced(damage, null); // 데미지만 들어갑니다.
}
```