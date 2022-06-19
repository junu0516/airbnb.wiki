3주차에 접어 들어서, 함께 설계한 구조에 대해 검증을 해보고 싶었습니다.

테스트를 해보아야 비로소 잘 설계 했는지 알 수 있다고 생각했고, 우리는 이번 주차에 테스트에 집중하기로 했습니다. 

<aside>
💡 참고: 
이 프로젝트에서는 ViewModel + UseCase 를 합쳐서 UseCase 라고 명명했습니다

</aside>

## 테스트 계획

테스트 할 대상을 UseCase 로 정했습니다.

**왜 UseCase 로 범위를 한정 했나**

- 비지니스 로직이 들어있는 핵심 계층이기 때문에
- 빠르게 테스트 하기 위함(UITest 제외)

본격적인 테스트 코드 작성전에, 현재 구조를 다시 살펴보았습니다.

![1](https://user-images.githubusercontent.com/12508578/172995198-b3aecc95-ebdb-43eb-a326-11b83ca71daa.png)


View 가 ViewModel 을 소유하고, ViewModel 이 Repository 를 소유하는 구조입니다.

따라서 `ViewModel` 을 테스트 하기 위해서는 가장 안쪽 계층인 `Service` 와 Service(Network) 를 사용하는 `Repository` 또한 필요합니다.

현재 **ViewModel** 에서 사용하고 있는 `Repository` 는 concrete class 로 구현되어 있고, 생성자에서 객체를 주입받고 있습니다.

**Repository** 또한 마찬가지로 `Service` 를 생성자 주입 받습니다.

```swift
class ViewModel {
	private let repository: ConcreteRepository
	init(repository: ConcreteRepository) {
		self.repository = repository
	}
}

class Repository {
	private let service: ConcreteService
	init(service: ConcreteService) {
		self.service = service
	}
}
```

여기서 ViewModel 을 테스트 하기 위해 2가지 방법을 발견했습니다.

1. Repository 를 추상화하여 ViewModel 에서 생성자 주입
2. Service 를 추상화하여 Repository 에서 생성자 주입

![2 추상화방향](https://user-images.githubusercontent.com/12508578/172995300-e74bc1cc-fbd4-4625-bd6d-c13610c55337.png)


### `방법1`. Repository 를 추상화하여 ViewModel 에 주입

UseCase(테스트 대상) 이 데이터를 달라고 요청하는 객체-Repository 를 추상화 하는 방법입니다.

![3-repository추상화](https://user-images.githubusercontent.com/12508578/172995390-8e3ad896-ff0a-4a94-8710-9b1a7972b625.png)


```swift
protocol RepositoryProtocol {
	func fetchAll(@completion: ([Entity]) -> Void)
}

class **MockRepository: RepositoryProtocol** {
	private let factory: MockFactory
	private let dataList: [Entity]

	init(factory: MockFactory) {
		self.factory = factory
	}
	
	func fetch(@completion: ([Entity]) -> Void) {
		return dataList
	}
}
```

Repository 가 추상화를 통해 가짜 객체를 만들어 UseCase 에게 줄 수 있게 됩니다.

Network 레이어를 고려하지 않고 테스트를 할 수 있게 되므로 UseCase 를 테스트하는데 있어 더 빠르게 테스트 할수 있게 됩니다. 

하지만 Network 레이어에 대해 검증하지 않는다는 단점이 있습니다. 

### `방법2`. Service 를 추상화하여 Repository 에서 생성자 주입

![4-service추상화](https://user-images.githubusercontent.com/12508578/172995536-8bff3f27-d0c6-4f32-acc5-d9fc45adb4fe.png)

- 결론부터 현재로서는 Repository가 상태를 지니지 않으므로 Mocking의 범위는 최소화하는 것이 옳다고 생각했습니다.

  - 현재 MVVM 구조에서는 대부분의 기능이 아래와 같은 구조로 API 요청을 보내고 응답을 받습니다.

    ```
    요청 : (View, ViewController) -> (ViewModel) -> (Repository) -> (NetworkHandler)
    응답 : (NetworkHandler) -> (Respository) -> (ViewModel) -> (View, ViewController)
    ```

- 현재 Alamofire을 사용하여 네트워크 요청&응답을 처리하는 __`NetworkHandler`__ 라는 객체를 네트워크 계층으로 사용하고 있으며, 테스트 시에는 Alamofire과 같은 네트워크 라이브러리를 사용하지 않고 __`가짜로 서버처럼 행동하는`__ __`MockNetworkHandler`__ 을 만들어 테스트하고자 했습니다.

  - 위와 같이 접근할 경우, 테스트 시 요청은 아래와 같은 형태가 됩니다.

    ```
    요청 : (View, ViewController) -> (ViewModel) -> (Repository) -> (MockNetworkHandler)
    응답 : (MockNetworkHandler) -> (Respository) -> (ViewModel) -> (View, ViewController)
    ```

- 사실 뷰모델 하나만을 테스트하는 식으로 가면, 뷰모델이 의존하는 __`Repository`__ 계층을 추상타입으로 의존하도록 한 후, __`MockRepository`__ 구현체 인스턴스를 테스트 과정에서 뷰모델에 주입시켜서 테스트하는 방식도 떠올려 볼 수 있습니다.

  ```
  요청 : (View, ViewController) -> (ViewModel) -> (MockRepository) -> (MockNetworkHandler)
  응답 : (MockNetworkHandler) -> (MockRepository) -> (ViewModel) -> (View, ViewController)
  ```
- 하지만 이럴 경우에는 Mocking의 범위가 네트워크 계층과 __`Repository`__ 계층의 2가지 계층으로 늘어나게 된다는 점에서 현재 상황에서는 상대적으로 적합하지 않은 방식이라 생각했습니다.
  - 물론 __`MockRepository`__ 를 가지는 뷰모델을 테스트하고, 부가적으로 실제 서비스에서 사용되는 __`Repository`__ 의 로직을 검증하기 위해 별도로 __`MockNetworkHandler`__ 를 사용해서 테스트를 한번 더 거칠 수도 있습니다.
  - 하지만 현재 클론코딩의 경우 __`Repository`__ 객체는 모든 경우에 __`상태를 지니는 객체가 아닐 뿐더러`__ , __`뷰모델과 네트워크 객체 간의 단순 중개 역할`__ 만을 수행하고 있는 상황이기 때문에 뷰모델의 로직과 독립적으로 테스트를 요하는 메소드는 사실상 없다고 봐도 무방합니다.
  - 따라서 자체적인 캐싱 처리 등이 없는 실제 상황에서 __`Repository`__ 는 뷰모델과 독립적으로 떨어뜨려놓고 생각하지 못하므로 __별도의 테스트 대상으로는 굳이 간주할 필요가 없다고 봅니다.__

- 결국 테스트의 목적은 본질적으로 실제 서비스 상황에서 돌아가는 로직을 최대한 사전에 검증하고자 함에 있다고 봅니다.
- 실 서버로부터의 응답을 받는 로직 등은, 현실적으로 테스트를 하기에 너무 비효율적이다 보니 제외하는 거지 이러한 상황을 뺀 나머지 로직들은 가능하면 테스트를 최대한 거치는 것이 이상적이라고 생각합니다.
- 다시 말해, 뷰모델을 테스트하기로 했지만 Mocking의 범위를 최소화해서 가능하면 뷰모델 로직을 검증하는 범주에 실제 서비스에서 사용되는 __`Repository`__ 구현체의 의존성 주입을 포함시키면 결과적으로 뷰모델 + __`Repository`__ 두 가지 모두 테스트 범위 안에 들어오는 것입니다.


**Repository 가 상태를 가지면:**

- 네트워크에서 가져온 데이터를 캐싱을 하는 경우, 10초마다 캐싱한 데이터를 갱신하는 경우, network 의 연결 확인
- ⇒ ViewModel 과 독립적으로 가지는 속성을 가지는 경우
- Repository 만 테스트해야 하는 경우가 생긴다

**Repository가 상태를 가지지 않으면:**

- 데이터를 가져오는 행동만 정의되어 있으므로 Repository 를 테스트할 이유가 없다.
- Repository 들이 공통으로 사용하는 객체인 Service 를 추상화 하는 방법이 적합

## 결론

![4 2-service추상화](https://user-images.githubusercontent.com/12508578/172995636-41e87c41-0077-4ec1-bc02-88bac66dcbe0.png)


아직은 우리 프로젝트가 Repository 에서 상태를 저장하지 않으므로 Network 계층을 추상화 하는 방법이 적합하다고 판단된다.

**독립적인 계층은 테스트의 대상이 되어야 한다**

> 우리는 결론적으로 모든 계층을 테스트 했다
> 
- `jed`:
    - 이상적인 상황이면 UseCase, Repository를 독립적으로 테스트해야 함
    - 현재상태에서는 Repository가 단순히 데이터의 흐름을 중개하는 역할만 하기 때문에 (Repository 의존성을 주입받은) UseCase 테스트하는 것만으로도 둘을 한꺼번에 테스트할 수 있다고 판단
        - Network 객체는 테스트 과정에서 실서버에 요청하는 행위를 배제해야 하므로 MockNetwork 객체 사용으로만 끝냄
    - 따라서 순수하게 UseCase 자체만을 빠르게 테스트 하기 위해서는 UseCase가 (MockNetowrk 의존성을 주입받은) MockRepository 의존성을 주입받은 상태에서 테스트해야 한다고 봄
    - 또한 순수하게 Repository 자체를 테스트하기 위해서는 마찬가지로 MockNetwork 의존성을 주입받은 상태에서 테스트해야 한다고 봄
- `rosa`:
  - 테스트 대상인 UseCase(=ViewModel) 을 테스트하기 위해서 두가지 방법을 비교해 본 결과, 현재 우리 프로젝트에서는 Network계층(service) 를 추상화 하는 편이 좋다는 것을 알게 되었습니다.
  - Network 계층은 모든 Repository 에서 하나의 객체에게 메시지를 보내기 때문 입니다.
  - Repository 를 추상화 한다면, UseCase(=ViewModel) 은 실제 API 통신하는 Repository 와 가짜 데이터를 가져오는 Repository 를 각각 만들어야 합니다. 즉, 하나의 UseCase를 테스트 하기위해서는 두개의 Concrete Repository 가 필요합니다.
  - 현재 우리의 프로젝트는 Repository 가 상태를 가지고 있지않아 테스트 할 여지가 적으므로, Network 계층을 추상화 하는 방법이 적합했습니다.

