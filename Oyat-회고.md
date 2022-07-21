# <고민한 부분>

### CollectionViewCell protocol로 더나은 재사용 식별자 사용하기

cell부분을 protocol로 적용해볼 수도 있다는 피드백을 받고 고민하고 적용해보았습니다.

- 1차원적으로 사용하는 방법 1 : 단순 문자열로 만들기
String으로 받기 때문에 오타라도 난다면... 좋지 못한 방법일 것입니다.

```swift
// in a set up method
collectionView.register(
    CustomCollectionViewCell.self, 
    forCellWithReuseIdentifier: "CustomCollectionViewCell"
)
// in cellForItem(at:)
collectionView.dequeueReusableCell(
    withReuseIdentifier: "CustomCollectionViewCell"
    for: indexPath
)
```

- 좀 더 개선한 방법 2 : 단순 문자열을 static let으로 이동해 만들기
이번 프로젝트에서 사용했고 저번 프로젝트도 이런 식으로 작성을 했었습니다. 근데 찾아보니 이 또한 나중에 문제가 생길 수도 있다고 합니다.

```swift
final class CustomCollectionViewCell: UICollectionViewCell {
    static let reuseIdentifier = "CustomCollectionViewCell"
}
```

- 또 다른 문제 -> 나중에 클래스 이름이 변경된다면?

### 최종 해결 방법
 - 프로토콜로 빼고 extension으로 
```swift
protocol ReuseIdentifying {
    static var reuseIdentifier: String { get }
}

extension ReuseIdentifying {
    static var reuseIdentifier: String {
        return String(describing: Self.self) 
    }
}
```
- 실제 사용 시 extension으로 빼줬긴 때문에 개별적으로 적용할 필요가 사라집니다.

```swift
extension UICollectionViewCell: ReuseIdentifying {}
```

*Self.self
- 문맥에 따라 다른 의미를 갖는다. 
  - protocol 내부에서의 Self 의미: 해당 protocol을 채택한 타입을 의미
  - Class에서의 Self 의미:
    - 해당 인스턴스의 타입 자체를 표현
    - 메소드 시그니처에서 결과값으로만 사용 가능
    - 메소드 몸체에는 사용 불가
- Self는 type그 자체를 의미: 타입을 정의할때 사용
- Self.self는 type object를 의미: 타입을 넘길때 사용

[참고자료](https://medium.com/bleeding-edge/nicer-reuse-identifiers-with-protocols-in-swift-97d18de1b2df)

### Data(contentsOf:)를 사용하면 안되는 이유

ReviewListView의 API로 부터 받아온 이미지 데이터를 로드하기 위해서 초반에 extension으로 아래와 같이 작성했었습니다. 물론 작동은 정상적으로 작동하지만 멘토링으로 `Data(contentOf:)`의 사용하지 않는 것이 되도록 좋고 그대로 사용한다면 사용하는 이유가 있는지 피드백을 받게 되었다.

- 정상적으로 작동하는데 왜 사용하면 안될까? 
`DispatchQueue.global().async`로 감싸주어 스레드 문제는 해결되었지만 권장하지 않는다.
먼저 main스레드를 멈추는 문제는 해결했지만 여전히 GCD의 제한된 작업 스레드 중 하나를 묶는 셈이 된다.
이는 직접적이진 않아도 간접적으로 성능에 영향을 준다.
또한 URLSession과 달리 작업에 대한 의미 있는 진단을 수행할 수 없다.
URLSession에서는 오류가 네트워크 오류인지, HTTP오류인지, Contents오류인지 등을 판별할 수 있지만 Data(contentsOf:)는 이를 확인이 불가하다.

애플 공식문서에서는 `contentsOf: url` 자체가 동기식이고 네트워크 기반 URL의 경우 느린 네트워크에서 수십 초 당안 현재 스레드를 차단해 사용자 경험을 저하시키고 iOS에서는 앱이 종료될 수 있음으로 파일이 아닌 URL의 경우 URLSession 클래스의 dataTask(with:completionHandler:) 메서드를 사용하는 것을 권장합니다.

핵심은 `Data(contentOf: url)`는 기본적으로 동기적으로 즉 순차적으로 작동하는 아이임으로 억지로 `DispatchQueue.global().async`를 감싸서 백그라운드 스레드에서 비동기로 작동 시키는 것을 애플에서는 dataTask(with:completionHandler:) 메서드로 `contentOf: url` 메서드를 대체하길 바라는 거죠. dataTask를 씀으로 1.간접적인 성능 문제 해결과 2.오류 판별의 이점을 확보할 수 있게 됩니다.

```swift
//변경 전
extension UIImageView {
    func load(url: URL) {
        DispatchQueue.global().async { [weak self] in
            if let data = try? Data(contentsOf: url) {
                if let image = UIImage(data: data) {
                    DispatchQueue.main.async {
                        self?.image = image
                    }
                }
            }
        }
    }
}
```

```swift
//변경 후
extension UIImageView {
    func load(url: URL) {
        URLSession.shared.dataTask(with: url) { data, response, error in
            guard
                let data = data, error == nil,
                let image = UIImage(data: data)
                else { return }
            DispatchQueue.main.async() { [weak self] in
                self?.image = image
            }
        }.resume()
    }
}
```

[참고자료1](https://developer.apple.com/documentation/foundation/nsdata/1413892-init)
[참고자료2](https://inuplace.tistory.com/1230)

## < 회고 >

1. 전체회고

두번째 팀 프로젝트이자 원티드 프리온보딩 기간 중 마지막 팀프로젝트를 진행하며 아직 많이 부족하고 배울 게 정말 많구나 라는 생각이 들었습니다.
이번 프로젝트로 더 많이 배우고 노력해야겠다는 생각을 했고 한편으로는 멘탈적으로 많이 부셔졌던 첫번째 팀 프로젝트에 비해 여유를 갖고 진행할 수 있었던 것 같습니다.
사용해보지 못했던 기술들을 사용해보고 익숙하지 않던 개념들에 대해 알게 되고 정리가 더 필요하지만 정말 짧은 시간 많은 성장을 하게 되지 않았나 생각하게 됩니다.
아마도 혼자서 했다면 이렇게까지 해보는 건 쉽지 않았을 거란 생각이 듭니다. 물론 현재도 많이 부족해 힘들지만 아직 제대로 한 건 한달 정도이니 너무 기죽지 말고
욕심 부리지 말고 남과 비교하지 말고 어제보다 더 성장하는 오늘의 내가 되기 위해 노력해야겠습니다.

2. 기술

MVC를 MVVM으로 라이브로 리팩토링해보고 컴포지셔널 레이아웃도 구현해보고 물론 컴포지셔널에 경우 조금은 사용하면서도 굳이 라는 생각도 들었지만 사용해보지 않던 기술에 개념에 대해 어느정도 확립할 수 있어 좋은 시간이 되었던 것 같습니다. 키보드 구현의 경우 알고리즘적으로 초반에 리스트뷰를 너무 신경쓴 나머지 프로젝트 중간부터 이해하게 되었는데 나름 처음 해보는 유닛테스트도 해보고 알고리즘적으로도 이해하고 넘어갈 수 있어서 다행이라고 생각한다. 구현에 있어서 좀 더 어떻게 하면 효율적으로 구현할 수 있을까에 대한 부분은 좀 더 봐야겠지만 팀원 덕분에 많은 것을 배울 수 있었다.

3. 협업

깃 사용은 매번 새롭게 헷갈리지만 나름 문제 없이 진행되었고 코드 컨벤션에 대한 걸 나름 초반에 정했음에도 완벽히 이행하지 않은 부분이 마지막쯤 가서 진행하게 되었더니 파일들도 확장됨에 따라 많은 시간을 할애하게 되었습니다. 다시 한번 코드 컨벤션의 중요성을 깨달았고 이런 실수를 최대한 줄이기 위해 노력해야겠다고 생각했습니다. 시작할 때쯤엔 코드리뷰도 진행해보면 어떨까 싶었는데 이 부분도 실행하지 못해서 아쉬움이 남지만 그래도 이슈를 세분화해서 커밋하는 습관을 해보면서 나름 체계적으로 개발할 수 있었던 것 같습니다. 이슈 작성에 좀 노력을 하게 되면 현재 내가 무엇을 해야하고 어디 위치에 있는가에 대해 논리적으로 한 번 생각해볼 수 있어 협업에 있어서는 이슈와 컨벤션을 위해서라도 팀원과의 많은 소통이 초반에 있어야 한다는 것을 깨달았고 좀 더 성장할 수 있는 시간이 되었던 것 같습니다.