## Casting

<img src = "https://www.scaler.com/topics/images/upcasting-and-downcasting-in-java-thumbnail.webp" width="30%" height="30%">

### 캐스팅(Casting)이란
> **하나의 데이터 타입을 다른 타입으로 바꾸는 것**

- 대입 연산자 `=` 에서 변수 와 값 서로 양쪽의 타입이 일치하지 않으면 할당이 불가능
- 그래서 다음과 같이 강제적으로 타입을 지정할 수 있음

```c
int i = (int)10.233; // 명시적 형변환
double d = 12; // 묵시적 형변환
```

### 참조변수에서의 형변환
> 사용할 수 있는 멤버의 갯수를 조절

### 업캐스팅(UpCasting)
> 자식 클래스가 부모 클래스 타입으로 캐스팅 되는 것

### 다운캐스팅(DownCasting)
> 부모 클래스가 자식 클래스 타입으로 캐스팅 되는 것

### 참조