## Jed & Rosa 의 아키텍쳐 용어 정의

### Entity

> 사전정의: 독립체
> 
- 로직은 없고 데이터만 있다
- 앱의 중심 로직에서 사용되는 데이터

### Repository

> 사전정의: 저장소
> 
- (어디서 가져오는 지는 모르지만) 데이터를 가져오는 역할
- 어디서 데이터를 가져올지는 Service 를 무엇으로 주입했는지에 따라 달라진다

### Service

- 실제로 데이터를 들고 오는 역할을 수행
- 서버에서 데이터를 들고올수도, 가짜데이터를 만들어서 들고올수도 있다

### UseCase

> 시스템의 동작을 사용자 입장에서 표현한 시나리오
> 
- 단순히 값을 들고오고 하는 동작만 있는게 아니라, 요구사항을 반영하기 위해 일련의 시나리오에 따라서 로직을 수행하는 것이 UseCase
- 내부에 Entity 를 가지며 관리한다
- 비지니스 로직을 가진다

### ViewModel

> 화면에 보여질 데이터를 관리.
> 

View 가 ViewModel 을 바라보고 있다가, ViewModel 의 값이 바뀌면 View 를 갱신

### Model

> 사전정의: 상품의 모델(디자인)
> 
- 현실의 개념을 프로그래밍에 적용하기 위해 설계한 객체 (객체 모델링)
- MVVM, MVC 에서 데이터와 로직을 가지고 있는 객체
- UseCase 와 유사하지만, 조금 더 포괄적인 용도로 사용

```
View <---> Model <---> Repository
```

## 다이어그램
### 1. 커뮤니케이션 다이어그램

[[참고자료](https://thinking-jmini.tistory.com/26)](https://thinking-jmini.tistory.com/26)

[[참고자료2](https://www.nextree.co.kr/p6753/)](https://www.nextree.co.kr/p6753/)

![스크린샷 2022-05-31 오후 4.14.14.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ec9188a6-06d8-4834-a84b-59475e5533b6/스크린샷_2022-05-31_오후_4.14.14.png)

### 2. 상속, 참조관계

![스크린샷 2022-05-31 오후 4.20.31.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3ea1de72-66d8-4478-abf3-f87e5a455ae5/스크린샷_2022-05-31_오후_4.20.31.png)

- UseCase 계층을 나누지 않는다
    - ViewModel + UseCase 를 통합해서 하나의 계층으로 다룬다 ⇒ Model 이라고 명명
    - 복잡해지면 레이어를 나누는 방향으로 한다

### 3. 클래스 다이어그램

- 객체이름 정하기
- 요청할때 사용할 메서드이름 정하기

![스크린샷 2022-05-31 오후 4.22.47.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/39feeffc-6b4b-4d69-80ea-5223c781600d/스크린샷_2022-05-31_오후_4.22.47.png)