# Getting Started

This page walks you from zero to a first authenticated call against the Cryptohopper API in Swift.

## Install

The SDK ships via Swift Package Manager. Add it as a dependency in `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/cryptohopper/cryptohopper-swift-sdk", from: "0.1.0-alpha.1"),
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "Cryptohopper", package: "cryptohopper-swift-sdk"),
        ],
    ),
]
```

In Xcode: **File → Add Packages…** and paste `https://github.com/cryptohopper/cryptohopper-swift-sdk`.

Pre-release versions need an exact match: pin `from: "0.1.0-alpha.1"` and bump deliberately.

## Platform support

| Platform | Minimum |
|----------|---------|
| iOS | 13.0 |
| macOS | 10.15 |
| tvOS | 13.0 |
| watchOS | 6.0 |
| Linux | Swift 5.9 (e.g. `swift:5.9-jammy`) |

Apple platforms use the system `URLSession`; Linux uses the open-source [swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation) port.

## Your first call

```swift
import Cryptohopper
import Foundation

@main
struct App {
    static func main() async throws {
        let token = ProcessInfo.processInfo.environment["CRYPTOHOPPER_TOKEN"]!
        let client = try Client(apiKey: token)

        if let me = try await client.user.get() as? [String: Any] {
            print("Logged in as \(me["email"] ?? "")")
        }

        if let ticker = try await client.exchange.ticker(exchange: "binance", market: "BTC/USDT") as? [String: Any] {
            print("BTC/USDT last: \(ticker["last"] ?? "?")")
        }
    }
}
```

Run with:

```bash
export CRYPTOHOPPER_TOKEN=your-40-char-bearer
swift run
```

## Common pitfalls

- **`Any?` returns** — every resource method returns `Any?` (decoded JSON), so cast to `[String: Any]` or `[Any]` per endpoint. The README and the per-resource doc comments tell you what to expect.
- **`URLSession` on Linux** — `URLSession.shared.data(for:)` is iOS 15+/macOS 12+ on Apple but Swift 6+ on Linux. The SDK works around this with a `dataTask`-based shim, so it works on Swift 5.9+ everywhere.
- **Concurrent-access on `URLComponents`** — when assembling query strings the SDK reads `components.queryItems` into a local before mutating it. If you copy that pattern in your own code, follow the same rule (Swift's exclusive-access checker rejects read-while-write on the same property).
- **`URLSession.shared` resource timeout** — `URLSession.shared` defaults `timeoutIntervalForResource` to 7 days. The SDK uses its own `URLSessionHTTPClient.withTotalTimeout(_:)` factory that sets *both* `timeoutIntervalForRequest` and `timeoutIntervalForResource` to the SDK timeout. If you inject a custom `URLSession`, configure both fields yourself.

## Next steps

- [[Authentication]] — token handling, env vars, mobile token storage
- [[Error Handling|Error-Handling]] — `CryptohopperError.Code` enum and `if case` patterns
- [[Rate Limits|Rate-Limits]] — what 429 means and how the SDK handles it
- [[Recipes]] — copyable patterns: backtest polling, TaskGroup fan-out, custom URLSession, XCTest mocking
