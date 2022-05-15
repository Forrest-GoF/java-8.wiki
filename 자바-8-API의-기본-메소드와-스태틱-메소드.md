## 자주 쓰이는 기본 메소드
### forEach
```java
for (String n : names)
    System.out.println(n);
```
#### 1. 가장 기본적인 구현 방법
```java
names.forEach(new Consumer<String>() {
    @Override
    public void accept(String s) {
        System.out.println(s);
    }
});
```
#### 2. 람다 적용
```java
names.forEach(s -> System.out.println(s));
```
#### 3. 메소드 레퍼런스 사용 (스태틱 메소드 참조 방식)
```java
names.forEach(System.out::println);
```

### spliterator
쪼갤 수 있는 기능을 가진 Iterator
```java
// spliterator(Consumer<T>)
Spliterator<String> spliterator = names.spliterator();
while (spliterator.tryAdvance(System.out::println));
```

### remove
```java
// removeIf(Predicate<T>)
names.removeIf(s -> s.startsWith("k"));
```

### Comparator
```java
// sort(Comparator<T>)
names.sort(String::compareToIgnoreCase);
```

## Default Methods를 통한 간결화
아래 인터페이스의 구현체에서`void a()`만 구현하고 싶다면 어떻게 해야 할까?
```java
interface Interface {
    void a();
    void b();
    void c();
}
```
### 자바 8 이전
- 인터페이스를 상속받는 **추상 클래스**를 정의하여 모든 메소드를 구현하되, 구현부를 비워둔다.
- 해당 추상클래스를 상속받는 구현체는 원하는 메소드만 재정의한다.
```java
abstract class Abstract implements Interface {
    public void a() {}
    public void b() {}
    public void c() {}
}

class ImplA extends Abstract {
    @Override
    public void a() {
        System.out.println("a");
    }
}
```
### 자바 8 이후
인터페이스에서 **기본 메소드**로 선언하면 구현체에서 원하는 부분만 구현이 가능하다.
```java
interface Interface {
    default void a() {}
    default void b() {}
    default void c() {}
}

class ImplA implements Interface {
    @Override
    public void a() {
        System.out.println("a");
    }
}
```

