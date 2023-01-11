## Java 고유 락 (Intrinsic Lock)

### 락(Lock)
> 멀티스레딩 환경에서 동기화를 진행하기 위한 기초적인 장치

<br>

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

### 