## 🔹 Jed & Rosa 의 아키텍쳐 용어 정의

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

> 시스템의 동작을 사용자 입장에서 표현한 작은 단위의 시나리오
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

## 🔹 다이어그램
### 1. 커뮤니케이션 다이어그램

![1 커뮤니케이션-다이어그램](https://user-images.githubusercontent.com/12508578/172994537-1dccae00-1cdd-4b9b-a22d-d76fa9d58a1e.png)


### 2. 상속, 참조관계

![2 참조관계](https://user-images.githubusercontent.com/12508578/172994597-cf2d3fbd-4ff0-46d9-bb9d-278f1b7828e3.png)

- ViewModel + UseCase = UseCase  
  - ViewModel + UseCase 를 통합해서 하나의 계층으로 다룬다 ⇒ UseCase 이라고 명명
  - ViewModel 계층을 나누지 않는다
  - 복잡해지면 레이어를 나누는 방향으로 한다

### 3. 클래스 다이어그램

- 객체이름 정하기
- 요청할때 사용할 메서드이름 정하기

![3 클래스-다이어그램](https://user-images.githubusercontent.com/12508578/172994831-337c3c60-ee2a-49e4-9f1e-038cefbb0003.png)
