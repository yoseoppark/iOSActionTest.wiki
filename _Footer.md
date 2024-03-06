```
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