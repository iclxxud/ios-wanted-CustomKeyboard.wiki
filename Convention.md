- Overall Rule
  - 줄임말을 사용하지 않는다. Ex) 5sec -> 5second
  - 데시벨은 dB로 작성한다. camelCase와 무관
  - 같은 역할을 하는 기능은 용어를 통일한다. Ex) go, skip 중 택 1

- ViewController UI Convention
  - extension
  - 작성 방법

- func Convention
  - 첫줄과 마지막 줄에 줄바꿈

```swift
 
func testExample(input: String, with: Int) -> Void {
    
    //some code start in this line
    //ing....
    //some code end in this line
}

```

- Mark Convention

```swift

    // MARK: - Properties //위와 아랫 줄을 비운다.
    
```


- Init Convention

```swift

    let viewController = UIViewController() // .init을 지양함.
    
```