# JAVA 2️⃣

\*_static keyword_(변수, 메서드, 내부클래스)

- 인스턴스의 소유가 아닌 클래스 소유

\*_final keyword_(변수, 메서드, 클래스)

- 변수에 선언하면 상수가 되어버림
- ex) public static final int CONSTVAR = 10; <= 상수

---

## 제어 구문

- A 또는 B의 행위를 기대할 수 있는것

### if 문

```java
if(조건식) {
  [- 조건에 대한 값이 true일 때 수행하는 블럭]
  [- 중첩될 수 있다. ]
  if(조건식) {
    }
} else {
  [조건에 대한 값이 false일 때 수행하는 블럭]
}
```

### switch 문

```java
switch(값) {
  case 값 :
      [수행]
      break;
  default :
      [수행]
}
```

### 삼항연자

```java
(조건식) ? [true일 때] : [false일 때]
```

---

## 반복문 (배열 또는 Collection(List, Set, Map))

### for 문

- 반복 횟수가 정의되어 있을때 주로 사용

```java
for([초기식] ; [조건식] ; [증감식]) {
  [실행 구문]
}

//////////////////
// example
//////////////////

for (int idx=0; idx <= 10; idx++) {
  sum += idx;
}
```

### while 문

- 반복 횟수가 정의되어 있지 않고 어떤 상황이 올 때까지 반복해야할 때 주로 사용
- 한 번도 반복 구문을 수행하지 않을 수 있는 상황 O

```java
[초기식];
while([조건식]) {
  statement;
  [증감식];
}

//////////////////
// example
//////////////////

int idx = 0 ;
int sum = 0;
while(idx <= 10) {
  sum += idx;
  idx++;
}
```

### do ~ while 문

- 반복 횟수가 정의되어 있지 않고 어떤 상황이 올 때까지 반복해야할 때 주로 사용
- 무조건 한번은 반복 구문을 수행

```java
[초기식]
do {
  statement;
  [증감식];
} while([조건식])
```

### Stream API

- lambda expression 사용
- 4가지 함수형 (Supplier, Consumer, Function, Predicate) 인터페이스
