## 01. View 의 중복 코드 제거하기

### ⚖️ **문제점 짚기**

코드로 뷰의 레이아웃을 잡기 위해 모든 view에`translatesAutoresizingMaskIntoConstraints = false` 를 해 줘야 하는 문제가 있습니다. 이 중복 코드를 일괄적으로 처리하기 위해 property wrapper 를 사용하기로 했습니다.

```swift
let headerView = SearchResultRoomsHeaderView()
headerView.translatesAutoresizingMaskIntoConstraints = false
```

### ⏳ 적용하기

property wrapper 를 사용하면 중복코드를 한번 감싸서 숨길 수 있습니다.

property wrapper 의 정의는 아래처럼 할 수 있습니다:

```swift
@propertyWrapper
struct CodableLayoutView<T: UIView> {
    private var view: T = T()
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

initializer 의 `view` 를 인자로 받아 `view` property 를 초기화합니다. 

wrapper 를 사용하게 되면, 이제 wrappedValue 를 통해서만 값에 접근할 수 있게 됩니다.

wrappedValue 에 get 할때 공통적으로 사용해야 하는 코드를 넣어줬습니다.

이 property wrapper 를 이용하는 코드는 다음과 같습니다:

```swift
@LayoutCodable(view: stackView) var layoutStackView
self.addSubview(stackView)

NSLayoutConstraint.activate([
    layoutStackView.topAnchor.constraint(equalTo: topAnchor),
    layoutStackView.leadingAnchor.constraint(equalTo: leadingAnchor),
    layoutStackView.trailingAnchor.constraint(equalTo: trailingAnchor),
    layoutStackView.bottomAnchor.constraint(equalTo: bottomAnchor),
])
```

커스텀 뷰인 stackView 를 property wrapper 로 정의한 `@CodableLayoutView`로 한번 감싸서 선언했습니다. 

이렇게 함으로써 `myView.translatesAutoresizingMaskIntoConstraints = false`를 사용자가 직접 적용하지 않아도 해당 속성이 적용된 뷰를 이용해 코드로 뷰를 배치할 수 있게 되었습니다.

### 🌤 **고민과 해결**

중복코드인 `myView.translatesAutoresizingMaskIntoConstraints = false` 를 줄이기 위해 사용 했습니다.하지만 사실상 property wrapper 를 사용했을때나, 사용하지 않았을때나 같은 코드 한줄

- 적용 전 사용 코드: `myView.translatesAutoresizingMaskIntoConstraints = false`
- 적용 후 사용 코드: `@LayoutCodable(view: stackView) var layoutStackView`로 처리가 가능하여 property wrapper 를 사용하는게 현재 상황에서 적합한가 궁금증이 일었습니다.

⇒ 하나의 중복된 속성을 줄이기 위해 적용했지만, 오히려 코드의 복잡도가 증가한다고 생각이 들었습니다.

View 에 조금 더 복잡한 처리가 필요하다면, 그때 다시 사용해 봐도 좋을 것 같습니다.
    
## 02. 기존의 Entity 객체 내부에 존재하던 비즈니스 로직을 Proeprty Wrapper을 통해 객체 바깥으로 이동시키기

