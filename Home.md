## Java 고유 락 (Intrinsic Lock)

### 락(Lock)
> 멀티스레딩 환경에서 동기화를 진행하기 위한 기초적인 장치

### 고유 락 (Intrinsic Lock)

> Java의 모든 객체는 lock을 갖고 있어 이를 고유 락이라고 부름

- 모니터 락(monitor lock) 혹은 그냥 모니터(monitor)라고도 함

- Synchronized 블록은 Intrinsic Lock을 이용해서, Thread의 접근을 제어함.<br>
   -> Synchronized 블록은 객체 단위로 Lock을 다룸

### Thread-safe Case

- 아래와 같은 연산은 서로 다른 쓰레드에서 동시에 변수에 접근 가능함

```java
public class Counter {
    private int count;
 
    public int increase() {
        return ++count;		// Thread-safe 하지 않은 연산
    }
}
```

- lock이라는 Object의 instance를 사용하여 스레드가 동시에 count 변수에 접근하지 못하도록 제어함

```java
 public class Counter {
   private Object lock = new Object();
   private int count;

   public int increase() {
     synchronized(lock) {
       return ++count;
     }
   }
 }
```

- synchronized 키워드를 붙여주는 것으로 대신할 수 있음

```java
public class Counter {
  private int count;

  public synchronized int increase() {
    return ++count;
  }
}
```

### 재진입성 (Reentrancy)

> 둘 이상의 스레드에 의해 호출되었을 때 호출된 순서에 상관없이 제대로 된 결과를 반환하는 것

> Lock을 획득한 Thread가 같은 Lock을 얻기 위해 대기할 필요가 없는 것<br>
  -> Lock의 획득이 호출 단위가 아닌 **Thread 단위**로 일어남

```java
public class Reentrancy {
    public synchronized void a() {
        System.out.println("a");
        b();
    }

    public synchronized void b() {
        System.out.println("b");
    }

    public static void main (String[] args) {
        new Reentrancy().a();
    }
}
```
- 만약 자바의 고유 락이 재진입 가능하지 않다면 위 코드는 a 메서드 내부의 b를 호출하는 지점에서 데드락이 발생함

### 구조적인 락(structured lock)

> 고유 락을 이용한 동기화

- synchronized 블록 단위로 락의 획득/해제가 일어나므로 구조적이라 함

- synchronized 블록을 **진입**할 때 락의 **획득**이 일어나고, 블록을 **벗어날 때** 락의 **해제**가 일어남

- A 획득 -> B 획득 -> B 해제 -> A 해제는 가능

- A 획득 -> B 획득 -> A 해제 -> B 해제는 불가능

- 위 순서대로 락을 사용하려면 명시적인 락(ReentrantLock)을 사용해야함