```
let today = Date()
let nextDate = Calendar.current.date(byAdding: .day, value: 1, to: today)


func add(_ child: UIViewController, frame: CGRect? = nil) {
        addChild(child)

        if let frame = frame {
            child.view.frame = frame
        }

        view.addSubview(child.view)
        child.didMove(toParent: self)
    }

    func remove() {
        willMove(toParent: nil)
        view.removeFromSuperview()
        removeFromParent()
    }
Dev: [https://web-contents-dev.travel-wallet.com/krw-landing-2024](https://web-contents.travel-wallet.com/krw-landing-2024)

운영: https://web-contents.travel-wallet.com/krw-landing-2024

…

전체 UI형태 변경 - 원제님과 확인 후 진행

전부다 cell level로 변환하는 작업

마이페이지 ‘국내 결제 혜택’ 섹션 추가

국내 결제 혜택 버튼 액션 추가 및 랜딩

랜딩 url 필요

해당 지라 티켓이 따로있을경우 대응(@요섭)

remote config 작업으로 진행

프로필 섹션 추가

프로필 보기 버튼 액션 추가

국기뱃지 영역에 ( ‘+ 4’ 와같이 숫자가 사라진듯? 확인 필요)

다른 영역에 터치 액션이 없는지 논의해보기

api 적용

프로필 이미지, 닉네임, 국기뱃지 정보 조회

get user에서 받을지? 따로 api가 추가될지?
 private func setupInputBinding() {
        let panGesture = UIPanGestureRecognizer()
        myView.addGestureRecognizer(panGesture)
        panGesture.rx.event.asDriver { _ in .never() }
            .drive(onNext: { [weak self] sender in
                guard let view = self?.view,
                      let senderView = sender.view else {
                    return
                }

                // view에서 움직인 정보
                let transition = sender.translation(in: view)
                senderView.center = CGPoint(x: senderView.center.x + transition.x, y: senderView.center.y + transition.y)

                sender.setTranslation(.zero, in: view) // 움직인 값을 0으로 초기화
            }).disposed(by: bag)
    }
```