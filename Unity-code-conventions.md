# 1. 필드 및 변수
- 변수 명은 기본적으로 Camel case를 따릅니다.
- 상수 명은 기본적으로 Screaming Snake case를 따릅니다.
- 일반적으로 변수 명은 변수의 목적을 명확하게 전달하기 위해, 명사로 시작합니다.
- 과도하게 단어를 줄이는 것은 지양합니다.
- 부울 변수의 경우, 예외적으로 상태를 나타낼 수 있는 동사로 시작합니다.
- 수학 표현식에 사용하는 변수 명은 한 글자 변수를 사용해도 괜찮습니다.
- `private` 멤버 변수의 경우, 접두사 `_`를 붙여 사용합니다.
- 정적 변수의 경우, 접두사 `s`를 붙여 사용합니다.
```C#
int healthPoints;
const int MAX_SPEED = 10;
int score;
int damage;
bool isJump;
private int _playerPosition;
public int playerSpeed;
private static int s_score;
public static int sScore;
```
# 2. 열거형
- 열거형의 이름과 값은 모두 Pascal case를 따릅니다.
- 열거형의 값은 한 줄에 작성하지 않고 여러 줄에 걸쳐 작성합니다.
- `[Flag]`를 사용한다면, 모든 값에 상수를 지정해 주어야 합니다.
```C#
public enum PlayerState
{
	Idle,
	Move,
	Jump 
}

[Flag]
public enum Debuff
{
	None = 0,
	Poision = 1 << 0,
	Burn = 1 << 1,
	Freeze = 1 << 2,
	Stun = 1 << 3
}
```
# 3. 클래스
## 클래스 및 인터페이스 
- 클래스의 이름은 기본적으로 Pascal case를 따릅니다.
- 인터페이스의 경우 이름 앞에 접두사 `I`를 붙여 사용합니다.
- 추상클래스의 경우 이름 앞에 접두사  `A`를 붙여 사용합니다.
- 클래스의 구조는 다음과 같은 순서로 작성합니다. (구분은 빈 줄로 구분합니다.)
	- `private` 멤버 변수
	- `static private` 멤버 변수
	- `public` 멤버 변수
	- `static public` 멤버 변수
	- `const` 상수
	- `private` 메서드
	- `public` 메서드
- 접근 제한자는 멤버 변수이든 메서드이든 반드시 명시해야 합니다.
## 함수 및 메서드
- 함수의 이름은 기본적으로 Pascal case를 따릅니다.
- 함수는 단 하나의 기능만 포함되어 있어야 합니다.
- 함수의 기능을 명확하게 파악하기 위해 함수의 이름은 동사로 시작합니다.
	- 만일 반환 값이 부울 값이라면 부울 변수와 동일하게 상태를 나타내는 동사로 시작합니다.
	- 이벤트를 호출하는 함수의 경우 `On`으로 시작합니다.
- 메서드에 대한 설명이 필요하다면 `///`를 사용합니다.
```C#
public class Player
{
	private Rigidbody _playerRigidbody;
	private Vector _playerSpeed;
	
	public string playerName;
	public int healthPoints;
	public int actionPoints;
	public int experience;

	const int MAX_SPEED = 10;
	const int MAX_HEALTH_POINTS = 100;
	const int MAX_ACTION_POINTS = 50;

	private void Awake()
	{
		...
	}

	private void Update()
	{
		...
	}

	public void SetPlayerName(string playerName)
	{
		...
	}

	/// <summary>
	/// 플레이어의 상태를 확인하고, 상태에 따라 죽었는지 판단합니다.
	/// </summary>
	public bool IsDead()
	{
		bool isDead;

		...
		return isDead;
	}
}

public interface IDamageable<T>
{
	void Damage(T damageTaken);
}
```
# 5. 이벤트 및 이벤트 핸들러
- 이벤트의 이름은 이벤트의 이전과 이후의 상태를 구분해서 명시합니다.
- 이전 상태에 대한 이벤트는 현재 분사로 시작합니다.
- 이후 상태에 대한 이벤트는 명사 + 과거 분사의 조합으로 명시합니다.
- 이벤트 처리 과정에서, 관찰자의 메서드에는 주체의 이름과 `_`를 접두사로 붙입니다.
```C#
public event Action OpeningDoor; // 문을 열기 전
public event Action DoorOpened;  // 문을 열고난 뒤

public void Player_OpeningDoor();
public void Player_DoorOpended();
```
# 6. 네임스페이스
- 네임스페이스는 Pascal case를 사용합니다.
```C#
namespace Enemy
{
	...
}
```
# 7. 코드 포매팅
- 중괄호는 다음 줄에서 시작합니다.
- scope 내에서 사용할 변수들은 모두 상단에 있어야 하고, 빈 줄로 구분합니다.
- 수식은 각 연산자(괄호 제외) 마다 공백으로 구분해 줍니다.
```C#
bool isDead;
int score = playerScore * 10;

while (true)
{
	if (isDead)
	{
		...
	}
}
```