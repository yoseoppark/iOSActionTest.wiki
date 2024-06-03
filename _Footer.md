```


원화 이용 약관 동의가 필요합니다.
    서비스 이용을 위해 약관 동의가 필요합니다.
    리뷰 작성을 위해 약관 동의가 필요합니다.
    소셜페이 이용 시 약관 동의가 필요합니다.

private static var formatter: DateComponentsFormatter = {
        let formatter = DateComponentsFormatter()
        formatter.unitsStyle = .positional
        formatter.allowedUnits = [ .hour, .minute, .second ]
        formatter.zeroFormattingBehavior = [ .pad ]
        formatter.allowsFractionalUnits = true
        return formatter
    }()

class Stopwatch {
    private var startTime: Date?
    private var accumulatedTime:TimeInterval = 0
    func start() -> Void {
        self.startTime = Date()
    }
    func stop() -> Void {
        self.accumulatedTime = self.elapsedTime()
        self.startTime = nil
    }
    func reset() -> Void {
        self.accumulatedTime = 0
        self.startTime = nil
    }
    func elapsedTime() -> TimeInterval {
        return -(self.startTime?.timeIntervalSinceNow ??     0)+self.accumulatedTime
    }
}

•


원화 이용 약관 동의가 필요합니다.
    서비스 이용을 위해 약관 동의가 필요합니다.
    리뷰 작성을 위해 약관 동의가 필요합니다.
    소셜페이 이용 시 약관 동의가 필요합니다.

private static var formatter: DateComponentsFormatter = {
        let formatter = DateComponentsFormatter()
        formatter.unitsStyle = .positional
        formatter.allowedUnits = [ .hour, .minute, .second ]
        formatter.zeroFormattingBehavior = [ .pad ]
        formatter.allowsFractionalUnits = true
        return formatter
    }()

class Stopwatch {
    private var startTime: Date?
    private var accumulatedTime:TimeInterval = 0
    func start() -> Void {
        self.startTime = Date()
    }
    func stop() -> Void {
        self.accumulatedTime = self.elapsedTime()
        self.startTime = nil
    }
    func reset() -> Void {
        self.accumulatedTime = 0
        self.startTime = nil
    }
    func elapsedTime() -> TimeInterval {
        return -(self.startTime?.timeIntervalSinceNow ??     0)+self.accumulatedTime
    }
}

•

```