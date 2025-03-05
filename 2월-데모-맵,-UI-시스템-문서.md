담당자 : 김민경
기간 : 2025.02.10 ~ 2025.02.28 (고정)
- 담당자 : 
- 기간 : 2025.02.10 ~ 2025.02.28 (고정)

## 클래스
- 어떤 역할을 하는, 어떤 기능을 하는 클래스인지 설명

### 멤버변수
```C#
public string name; // public 접근자인 메서드만 작성합니다.
```
- 어떤 의미를 가지는지 설명(ex, 이름을 저장합니다.)
### 메서드
```C#
public int forTest(int a); // 함수 시그니처를 작성합니다.
```
- public 접근자인 메서드만 작성합니다.
- 어떤 작업을 수행하는지 설명
- 입력할 수 있는 매개변수의 값이 무엇인지 (ex, `weight` : 양의 정수만 들어올 수 있습니다.)
- 출력값의 기대값이 무엇인지 (ex, `float` : BMI 지수로 퍼센테이지 값이 나옵니다.)

클래스
-- manager류
GameManager : 게임상태 관리, 초기화 시점 관리, 하위 manager 생성
GlobalUIManager : always on top으로 띄워야하는 글로벌 UI를 관리
SceneController : 씬 이동
-- Utility류
SingletonBehaviour : 
-- Map 관련
BSPMapGenerator : 사용안함! 시도했던 내용
BinaryTreeMapGenerator : 랜덤 방 생성 클래스, 타일맵까지 
멤버변수
public string name; // public 접근자인 메서드만 작성합니다.
어떤 의미를 가지는지 설명(ex, 이름을 저장합니다.)
메서드
public int forTest(int a); // 함수 시그니처를 작성합니다.
public 접근자인 메서드만 작성합니다.
어떤 작업을 수행하는지 설명
입력할 수 있는 매개변수의 값이 무엇인지 (ex, weight : 양의 정수만 들어올 수 있습니다.)
출력값의 기대값이 무엇인지 (ex, float : BMI 지수로 퍼센테이지 값이 나옵니다.)