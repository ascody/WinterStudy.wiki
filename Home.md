## Error & Exception

### 오류 (Error)
> 시스템이 종료되어야 할 수준과 같이 수습할 수 없는 심각한 문제

ex) `StackOverflowError`, `OutOfMemoryError`

### 예외 (Exception)
> 개발자가 구현한 로직에서 발생한 실수나 사용자의 영향에 의해 발생하는 문제

- 개발자가 미리 예측하여 방지할 수 있다.

ex) `NullPointerException`, `IllegalAccessException`

<br>

![](https://madplay.github.io/img/post/2019-03-02-java-checked-unchecked-exceptions-1.png)

#### Checked Exception
> RuntimeException을 상속하지 않는 예외
- 컴파일 시점에서 체크
- 발생하면 컴파일되지 않음 <br>-> 반드시 예외처리
ex) `IOException`, `SQLException`

#### Unchecked Exception
> RuntimeException을 상속받는 예외
- 런타임 시점에서 체크
- 예외 발생 시 롤백해야 함
ex) `NullPointerException`, `IndexOutOfBoundException`

