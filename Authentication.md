# Authentication

Every SDK request requires an OAuth2 bearer token (the AWS API Gateway in front of the production API rejects every unauthenticated call as of today, including conceptually-"public" market-data routes).

## Getting a token

1. Sign in at [cryptohopper.com](https://www.cryptohopper.com) and open the developer dashboard.
2. **Create an OAuth application** — you'll receive a `client_id` (40 chars) and a `client_secret`.
3. **Drive the OAuth consent flow** to receive a 40-character bearer token scoped to the permissions you requested:
   ```
   https://www.cryptohopper.com/oauth-consent?app_id=<client_id>&redirect_uri=<your_uri>&state=<csrf>
   ```
4. **Exchange the auth code** at `POST https://api.cryptohopper.com/v1/oauth/token` (the SDK does not handle this exchange — it's a one-time setup step).

Pass the resulting bearer token as `apiKey` to the SDK:

```swift
let client = try Client(apiKey: "your-40-char-oauth-token")
```

## Optional `appKey`

If you have a `client_id` (the OAuth app ID), pass it as `appKey`. The SDK sends it as the `x-api-app-key` header so the server can attribute traffic to your app and apply per-app rate limits separately from per-user limits.

```swift
let client = try Client(
    apiKey: ProcessInfo.processInfo.environment["CRYPTOHOPPER_TOKEN"]!,
    appKey: ProcessInfo.processInfo.environment["CRYPTOHOPPER_APP_KEY"]
)
```

This is optional but recommended for production traffic — without it you share rate-limit budget with every other unattributed caller.

## Reading tokens from the environment

Standard CLI / server pattern:

```swift
import Foundation

guard let token = ProcessInfo.processInfo.environment["CRYPTOHOPPER_TOKEN"], !token.isEmpty else {
    FileHandle.standardError.write(Data("Set CRYPTOHOPPER_TOKEN to a 40-char OAuth bearer first.\n".utf8))
    exit(1)
}
let client = try Client(apiKey: token)
```

For mobile (iOS / macOS) apps, **never** hard-code the token — store it in the Keychain and read it at app launch:

```swift
import Security

func tokenFromKeychain() -> String? {
    let query: [CFString: Any] = [
        kSecClass: kSecClassGenericPassword,
        kSecAttrService: "com.example.app.cryptohopper",
        kSecAttrAccount: "oauth_bearer",
        kSecReturnData: true,
        kSecMatchLimit: kSecMatchLimitOne,
    ]
    var item: AnyObject?
    guard SecItemCopyMatching(query as CFDictionary, &item) == errSecSuccess,
          let data = item as? Data,
          let token = String(data: data, encoding: .utf8) else {
        return nil
    }
    return token
}
```

## Empty token guard

Passing an empty `apiKey` raises a `CryptohopperError` with `code == .validationError` *at construction time* — it's a fail-fast guard so you don't silently issue unauthenticated requests:

```swift
do {
    _ = try Client(apiKey: "")
} catch let e as CryptohopperError where e.code == .validationError {
    // "apiKey must not be empty"
}
```

## Token rotation

OAuth tokens don't auto-refresh in the SDK — there's no refresh-token plumbing on the public client. When a long-lived token expires you'll get a `CryptohopperError` with `code == .unauthorized`. Your app is responsible for re-running the consent flow (or retrieving a freshly-minted token from your backend) and constructing a new `Client`.

Because `Client` is a `struct` with `let` properties, swap atomically by replacing the binding:

```swift
actor TokenStore {
    private(set) var client: Client

    init(initialToken: String) throws {
        self.client = try Client(apiKey: initialToken)
    }

    func rotate(to newToken: String) throws {
        self.client = try Client(apiKey: newToken)
    }
}
```

## Per-IP authorization

If your OAuth app has IP whitelisting enabled, the server returns `403 FORBIDDEN` from any other IP. The error includes the IP the server saw, which is the easiest way to debug:

```swift
} catch let e as CryptohopperError where e.code == .forbidden {
    if let ip = e.ipAddress {
        print("Server saw your IP as \(ip). Add it to the OAuth app's whitelist on cryptohopper.com.")
    }
}
```

## Next steps

- [[Error Handling|Error-Handling]] — `unauthorized` vs `forbidden` vs `deviceUnauthorized` and how to recover
- [[Rate Limits|Rate-Limits]] — per-app vs per-user buckets and what `appKey` buys you
- [[Recipes]] — copyable patterns including retry wrappers that respect auth errors
