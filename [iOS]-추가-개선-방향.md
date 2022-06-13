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
- 숙소 리스트를 화면에 보여주기 위해, 서버로부터 응답받는 json의 형식을 아래와 같은 형식으로 정의했습니다.
```javascript
// 응답 바디에 있는 json 데이터 형식(예시)
{
  "roomName" : "roomName",
  "thumbnamilImage" : "http://imageurl.com",
  "location" : "location"
}
```
- String, Integer 등의 타입으로 화면에 보여줄 필요한 데이터를 key-value 형식으로 받아오지만, 이미지 파일의 경우에는 이미지 데이터 자체가 아닌 해당 데이터를 요청하는 url을 응답으로 받게 됩니다.
- 이럴 경우 화면에 모든 데이터를 보여주기 위해서는 필연적으로 __json 데이터 요청 -> 이미지 데이터 요청__ 의 과정을 순차적으로 거쳐야 합니다.
- 하지만 __`UrlSession`__ 이나 , __`Alamofire`__ 와 같은 네트워크 라이브러리는 응답의 처리가 __비동기적으로 발생합니다.__
- 따라서 비동기적인 2개의 요청을 순차적으로 처리하기 위해 중첩 콜백을 아래와 같이 적용해서 처리했습니다.
```swift
//숙소 데이터 요청(Repository에서 네트워크 계층으로 요청)
repository.fetch(roomId: roomId) { [weak self] responseData in
    self?.roomDetail.value = responseData
    
    //응답이 오면 다시 이미지 데이터 요청(콜백) 
    for index in 0..<responseData.images.count {
        self?.repository.fetchImage(imageUrl: responseData.images[index], { [weak self] imageData in
            self?.didSuccessResponseImage?(imageData, index)
        })
    }

    //응답이 오면 다시 이미지 데이터 요청(콜백)    
    self?.repository.fetchImage(imageUrl: responseData.profileOfHost) { [weak self] responseImage in
        self?.profileImage.value = responseImage
    }
}
```
- 비동기적으로 수행되는 응답 처리 클로저 내부에 다시 이미지 데이터를 요청하는 처리를 넣음으로써, 비동기적인 2개의 요청 흐름을 순차적으로 관리할 수 있는 것입니다.
- 하지만 이러한 중첩 콜백은 순차적으로 처리해야 되는 요청의 개수가 많아질수록 가독성이 좋지 않은 코드로 이어질 가능성이 큽니다.
- 현재는 2단계만 거치면 되기 때문에 중첩 클로저의 형태로 코드를 작성해도 이상해보이지 않을 수 있지만, 추후 중첩 클로저의 개수가 많아지면 이해하기 힘든 코드가 될 것입니다.
- 이를 해결하고자, 추후 리팩토링 시에 아래 2가지 대안 중 적절한 것을 적용하면 될 것이라고 판단했습니다.
    - __`DispatchGroup`__ 을 사용하여, 일련의 비동기적으로 실행되는 클로저가 순차적으로 처리되도록 함
    - __`async`__ , __`await`__ 을 통해 비동기로 실행되는 메소드를 따로 정의하여 순차적으로 실행되도록 처리
    
## 03. UILabel, UIButton 등 생성 시, 반복적으로 사용되는 코드 줄이기
- 현재 Property Wrapper을 사용해서 아래와 같은 오토레이아웃 관련 설정 코드가 반복되는 것을 줄이고자 했습니다.
```swift
let someView = UIView()
someView.translatesAutoresizingMaskIntoConstraints = false
```
```swift
@propertyWrapper
struct CodableLayoutView<T: UIView> {
    private var view: T
    var wrappedValue: T {
        get {
            self.view.translatesAutoresizingMaskIntoConstraints = false
            return view
        }
        set { view = newValue }
    }
    
    init(view: T) {
        self.view = view
    }
}

```
- 위와 같이 Property Wrapper을 사용하여 정의한 @CodableLayoutView 어노테이션을 통해, 오토레이아웃의 대상이 되는 모든 뷰 요소에 대해서는 위의 설정이 적용됨을 암시할 수 있게 됩니다.
- 하지만 각종 뷰 관련 코드를 작성하면서 오토레이아웃 설정 외에도 UILabel에 들어가는 텍스트 설정이나 모서리를 약간 둥글게 하는 설정 등 각종 UI 요소들 내부에 반복되는 설정 코드들이 많은 것을 확인할 수 있었습니다.
- 따라서 Property Wrapper을 좀 더 확대하여 적용함으로써 반복되는 UI 설정 관련 코드를 줄이고 Property Wrapper 적용을 통한 재사용 가능한 각종 컴포넌트를 만들 수 있을 것이라고 생각했습니다.