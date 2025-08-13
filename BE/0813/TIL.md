# JAVA 5️⃣

### 예외 처리

- 컴파일 시점 예외
- 런타임 시점 예외

```
try {
   예외 발생 코드
} catch (발생된 예외 객체 정의) {
   예외 발생 시 수행되는 블럭
} finally {
   예외 발생 여부와 상관 없이 무조건 수행 블럭
}
```

- 함수형 인터페이스 (value = variance) : 베이버

```
Try.of (예외 발생 코드)
   .onFailure() -> 예외 시 처리
   .getOrElse() -> 실패 시 특정값을 반환
```

---

### DAO (Data Access Object)

- DB와의 작업을 담당하는 클래스
- **CRUD**
  - 입력(**C**reate), 읽기(**R**ead), 수정(**U**pdate), 삭제(**D**elete)
- Structure Query Language (**SQL**)
  - DDL, DML, DCL, Select Query
