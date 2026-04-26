# Error Handling

Every non-2xx response and every transport failure throws a `CryptohopperError`. Same shape across every SDK in every language.

## The error type

```swift
public struct CryptohopperError: Error, CustomStringConvertible, Equatable {
    public let code: Code               // .unauthorized, .rateLimited, .other("X"), …
    public let status: Int              // HTTP status; 0 for transport failures
    public let message: String          // Server-provided human-readable description
    public let serverCode: Int?         // Numeric `code` from the JSON envelope
    public let ipAddress: String?       // IP the server saw the request from
    public let retryAfterMs: Int?       // Parsed Retry-After header (only on 429)
}
```

Catch it with the standard `do { ... } catch let e as CryptohopperError { ... }` pattern.

## Error codes

```swift
public enum CryptohopperError.Code: Equatable, Hashable {
    case validationError
    case unauthorized
    case forbidden
    case notFound
    case conflict
    case rateLimited
    case serverError
    case serviceUnavailable
    case deviceUnauthorized
    case networkError
    case timeout
    case unknown
    case other(String)   // server returned a code we don't know yet
}
```

| `Code` | HTTP | Meaning |
|---|---|---|
| `.validationError` | 400 / 422 | Invalid parameters |
| `.unauthorized` | 401 | Token missing or invalid |
| `.deviceUnauthorized` | 402 | Mobile device not authorized (internal flow) |
| `.forbidden` | 403 | Missing scope or IP whitelist mismatch |
| `.notFound` | 404 | Resource or endpoint not found |
| `.conflict` | 409 | State conflict (e.g. duplicate create) |
| `.rateLimited` | 429 | Rate limit exceeded — SDK auto-retries by default |
| `.serverError` | 500 / 502 / 504 | Upstream error |
| `.serviceUnavailable` | 503 | Server in maintenance |
| `.networkError` | — | Transport failure (DNS, connection refused) |
| `.timeout` | — | Total request deadline exceeded |
| `.unknown` | — | Anything else |
| `.other(String)` | — | Server returned a code the SDK doesn't recognise yet |

## Pattern matching

Three idiomatic ways to handle a typed error in Swift.

### `if case` for one specific code

```swift
do {
    _ = try await client.hoppers.get("999999999")
} catch let e as CryptohopperError {
    if case .notFound = e.code {
        print("no such hopper")
    } else {
        throw e
    }
}
```

### `switch` for many codes

```swift
do {
    _ = try await client.hoppers.list()
} catch let e as CryptohopperError {
    switch e.code {
    case .notFound:
        print("no such hopper")
    case .unauthorized, .forbidden:
        print("auth problem; IP we sent: \(e.ipAddress ?? "unknown")")
    case .rateLimited:
        print("rate limited; retry after \(e.retryAfterMs ?? 0)ms")
    case .other(let raw):
        print("unknown server code: \(raw)")
    default:
        throw e
    }
}
```

### `catch` with where-clause

```swift
do {
    _ = try await client.user.get()
} catch let e as CryptohopperError where e.code == .unauthorized {
    // re-run OAuth, retry…
}
```

`Code` conforms to `Equatable`/`Hashable`, so `==` works (yes, even on `.other(String)` — values match).

## Forward compatibility

If the server adds a new error code the SDK doesn't know about, it surfaces as `.other(String)`:

```swift
} catch let e as CryptohopperError {
    if case .other(let raw) = e.code {
        // raw is the literal server string, e.g. "MAINTENANCE_WINDOW"
        log.warning("unknown server code: \(raw)")
    }
}
```

Compare with `code.rawValue` if you'd rather string-compare:

```swift
if e.code.rawValue == "MAINTENANCE_WINDOW" { ... }
```

`rawValue` is stable and matches what the server sends — never substring-match.

## What `serverCode` is

The `serverCode` field is the *numeric* `code` integer from the JSON envelope. Cryptohopper uses this to identify rate-limit buckets and other server-side diagnostic codes. You usually don't need it — `code` (the string enum) is the right level of abstraction. It's exposed for advanced cases.

## Transport vs server errors

`status == 0` means no response was received — the request never made it to the server, or the response wasn't HTTP. This happens for:

- **`networkError`** — DNS failure, connection refused, TLS handshake error, etc.
- **`timeout`** — total request deadline exceeded (see [URLSession idle vs total timeout](#urlsession-quirk-idle-vs-total-timeout) below)

For both, `status == 0` and `retryAfterMs == nil`. The `message` field carries the underlying transport error.

## URLSession quirk: idle vs total timeout

`URLRequest.timeoutInterval` on Apple platforms is an **idle** timeout — it resets every time bytes flow. A slow server that dribbles bytes can keep a connection open arbitrarily long. The SDK uses `URLSessionHTTPClient.withTotalTimeout(_:)` which sets *both* `timeoutIntervalForRequest` and `timeoutIntervalForResource` so the deadline is total, not idle.

If you bring your own `URLSession`, configure both fields yourself — `URLSession.shared` defaults `timeoutIntervalForResource` to **7 days**, which is rarely what you want.

## Next steps

- [[Rate Limits|Rate-Limits]] — what `.rateLimited` and `retryAfterMs` actually mean
- [[Recipes#fail-fast-on-auth-errors-retry-on-transient-ones|Recipes — Fail-fast retry wrapper]] — copyable retry pattern
- [[Authentication]] — debugging `unauthorized` vs `forbidden`
