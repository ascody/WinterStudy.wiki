## Garbage Collection

### Garbage Collection(가비지 컬렉션)이란
> 사용하지 않는 객체를 자동으로 해제하는 기능<br>
  -> 힙(Heap) 영역의 메모리를 정리

### 가비지 컬렉션의 대상

1. 객체가 NULL인 경우 (ex. String str = null)

2. 블럭 실행 종료 후, 블럭 안에서 생성된 객체

3. 부모 객체가 NULL인 경우, 포함하는 자식 객체

### 약한 세대 가설(Weak Generational Hypothesis)

> JVM의 Heap영역이 처음 설계될 때 설정한 2가지 전제

1. 대부분의 객체는 금방 접근 불가능한 상태(Unreachable)가 된다.

2. 오래된 객체에서 새로운 객체로의 참조는 아주 적게 존재한다.

   => **객체는 대부분 일회성되며, 메모리에 오랫동안 남아있는 경우는 드물다**

**객체의 생존 기간에 따라 물리적인 Heap 영역을 나누게 되었고 Young, Old 총 2가지 영역으로 설계**

