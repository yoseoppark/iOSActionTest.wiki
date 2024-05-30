```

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