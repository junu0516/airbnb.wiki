## 01. 화면 전환 시 뷰컨트롤러 및 기타 필요 인스턴스 생성에 대한 책임을 어디에 둘 것인가?
### ⚖️ **문제점 짚기**

```swift
A-ViewController -(present)-> B-ViewController -(present)-> C-ViewController
```

1. A-ViewController 에서 사용하는 데이터를 화면전환시 B-ViewController 에 넘기고
2. B-ViewController 에서 C-ViewController 로 전환시, 같은 데이터를 계속 넘겨줘야 합니다

A,B,C ViewController 가 화면에 뿌려주기 위해 동일한 데이터을 사용합니다. 동일한 API 호출을 줄이기 위해서 이렇게 데이터를 계속 넘기는 형태가 되었습니다.

여기서 문제점은

- 화면전환시 하나의 화면을 만들기 위해 생성해야할 인스턴스 꾸러미들(usecase, service)이 있습니다. 이 생성하는 역할을 ViewController 가 가진다는 문제가 있습니다.
- 결국에는 같은 데이터인데, 이 데이터를 넘기는 코드가 A,B,C-ViewController 에 분산되어 있습니다.

### 🌤 결론

결론적으로 ViewController 의 책임이 많아지는데, 이를 해결하기위해 저희가 도출한 방법이 코디네이터 패턴입니다.이 패턴을 적용한다면, ViewController 는 코디네이터객체에게 어느화면으로 이동할건지 요청만 하면코디네이터 객체가 해당 화면을 생성(usecase,service) 을 하고 화면 전환을 담당하게 될겁니다.

- Coordinator 객체를 사용한다면 해당 화면에 필요한 인스턴스(usecase, service) 생성 및 주입이 용이할 것입니다.
- 하지만, ViewController 가 Coordinator 객체에게 메시지를 보내기 위해  delegate 사용 등으로 보일러 플레이트 코드가 많이 생길 수도 있습니다

## 02. 연쇄적인 비동기적으로 처리되는 로직은 어떻게 순차적으로 처리되도록 관리할 것인가?
- 몇 가지 해당 부분 적용이 필요한 코드가 좀 보이는데.. 일요일에 구체적으로 써볼께요^_ㅠ