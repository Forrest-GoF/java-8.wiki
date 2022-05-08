# Java 기본 함수형 인터페이스

> java.util.function

### `Function<T,R>`

- T 타입을 입력 받고, R 타입을 리턴
  - `R apply(T t)`
- 함수 조합용 메소드
  - `andThen`: 뒤에 있는 함수 > 앞에 있는 함수에
  - `compose`: 앞에 있는 함수 > 뒤에 있는 함수에

### `BiFunction<T,U,R>`

- 두 개의 타입 (T, U)를 입력 받고, R 타입을 리턴
  - `R apply(T t, U u)`

### `Consumer<T>`

- T 타입을 입력 받고, 리턴 X
  - `void Accept(T t)`
- 함수 조합용 메소드
  - `andThen`

### `Supplier<T>`

- 아무 값도 입력 받지 않고, T 타입 리턴
  - `T get()`

### `Predicate<T>`

- T 타입을 입력 받고, boolean 타입 리턴
  - `boolean test(T t)`
- 함수 조합용 메소드
  - `And`
  - `Or`
  - `Negate`

### `UnaryOperator<T>`

- T 타입을 입력 받고, T 타입을 리턴
  - `T apply(T t)`
  - Function<T, R> 의 특수한 형태.

### `BinaryOperator<T>`

- T 타입 두 개를 입력 받고, T 타입을 리턴
  - T apply(T t1, T t2)
  - BiFunction<T, U, R> 의 특수한 형태.