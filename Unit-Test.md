3주차에 접어 들어서, jed 와 함께 설계한 구조에 대해 검증을 해보고 싶었습니다.

테스트를 해보아야 비로소 잘 설계 했는지 알 수 있다고 생각했고, 우리는 이번 주차에 테스트에 집중하기로 했습니다. 

<aside>
💡 참고: 
이 프로젝트에서는 ViewModel + UseCase 를 합쳐서 UseCase 라고 명명했습니다

</aside>

## 테스트 계획

테스트 할 대상을 UseCase 로 정했습니다.  ← 왜??

**왜 UseCase 로 범위를 한정 했나**

- 비지니스 로직이 들어있는 핵심 계층이기 때문에
- 빠르게 테스트 하기 위함(UITest 제외)

본격적인 테스트 코드 작성전에, 현재 구조를 다시 살펴보았습니다.

![1.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2537113d-686e-4665-a85e-20d67b79982c/1.png)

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

![Untitled-2022-05-24-1720.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d4a3114c-941b-4bba-83bd-a48cce5c9c9e/Untitled-2022-05-24-1720.png)

### `방법1`. Repository 를 추상화하여 ViewModel 에 주입

UseCase(테스트 대상) 이 데이터를 달라고 요청하는 객체-Repository 를 추상화 하는 방법입니다.

![3-repository추상화.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/824f386e-aa7e-4bc2-a65b-1e2cd9dc5d3f/3-repository추상화.png)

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

Repository 가 데이터를 가져오는 Service 를 추상화 하는 방법입니다.

![4-service추상화.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f531703f-0ba4-4abc-b5b9-52d6caa0cc2c/4-service추상화.png)

`ViewModel` → `Repository` → `Service` 순서로 의존성을 가집니다.

ViewModel 입장에서는 안쪽 계층까지 의존성을 주입받아야, ViewModel 인스턴스를 생성해 온전히 테스트를 할 수 있게 됩니다.

View 를 제외한 모든 계층을 테스트 할 수 있고, 실제로 Service 를 통해 데이터를 가져오는 듯한 인터페이스를 흉내낼 수 있습니다.

하지만 모든 계층을 테스트하는 만큼 시간이 소요되는 점이 단점입니다.

```swift
protocol ServiceProtocol { }

class NetworkService: ServiceProtocol {}
class MockService: ServiceProtocol {
	func load(@completion: (Data) -> Void) {
		// local 에 위치한 MockJson 파일을 읽어서 completion 으로 전달
	}
}

```

![4.2-service추상화.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0dc2ab81-00bb-4531-812e-4292ebc4cbfa/4.2-service추상화.png)

**Repository 가 상태를 가지면:**

- 네트워크에서 가져온 데이터를 캐싱을 하는 경우, 10초마다 캐싱한 데이터를 갱신하는 경우, network 의 연결 확인
- ⇒ ViewModel 과 독립적으로 가지는 속성을 가지는 경우
- Repository 만 테스트해야 하는 경우가 생긴다

**Repository가 상태를 가지지 않으면:**

- 데이터를 가져오는 행동만 정의되어 있으므로 Repository 를 테스트할 이유가 없다.
- Repository 들이 공통으로 사용하는 객체인 Service 를 추상화 하는 방법이 적합

### 결론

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
    - 테스트 대상인 UseCase ~~~~