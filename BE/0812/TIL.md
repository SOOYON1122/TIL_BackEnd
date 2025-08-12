# JAVA 4️⃣

## 추상화 (abstraction)

- MVC (**M**odel, **V**iew, **C**ontroller)
- WAS (Web Application Service)

### 구현 방법

- 인터페이스 (Interface)

  - 객체 생성 불가
  - 구성 요소 : 추상 메서드(구현부를 가지지 않는 메서드) + 상수
  - implement 키워드 이용해서 상속받을 수 있음 (상속보다는 구현에 더 가까움)

- 추상 클래스 (Abstraction Class)
  - 일반 클래스와 동일한데, 추상메서드를 하나라도 포함한다면 추상클래스
  - 객체 생성 불가
  - extends를 사용하여 상속받을 수 있음
  - abstract 키워드 사용

**➡️ 인터페이스나 추상클래스를 상속받는 서브 클래스는 반드시 모든 추상메서드를 오버라이딩해야함!!**

---

## 은닉화 (Encapsulation)

- `private String name;` ⬅️ 은닉화 x
- 객체의 타입을 숨길 수 있어야 함

**Pattern**

- Singleton : 인스턴스를 하나로 유지
- Factory : 인스턴스를 생성하는 공장

---

## 상수

- ex ) `public static final int STU = 1;`
- enum
  - 상수의 집합
  - 가독성 ⬆️
  - 타입의 안정성 : 컴파일 시점에 잘못된 값을 입력하는 것 방지
