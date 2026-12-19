# Qwen International Deep Link Allows a Third-Party Page to Obtain an Access Token Through JSBridge

[中文](REPORT.zh.md)

## Summary

In Android app `com.tongyi.intl` 2.2.0, the `web` deep link can load an external page in a WebView that has `QwenChatAndroid` injected. Sensitive bridge calls are dispatched without checking the current page origin. Testing with my own account confirmed that a third-party page received an access token from `getAccessToken`. The token is redacted in the public screenshot.

## Overview

| Field | Value |
|---|---|
| Reporter | tyldx (tyldx@proton.me) |
| Report date | 2026-12-19 |
| Affected version | `com.tongyi.intl` 2.2.0, versionCode 2020000; minSdk 28, targetSdk 36; APK SHA-256: `1ca659d32a442056572a0f6fde148e721d66434f1e04ed8dcee92dbc70ff43b1` |
| Type | Missing origin validation for a deep-link URL exposes sensitive JSBridge methods to third-party pages (CWE-346; related CWE-749) |
| CVSS 3.1 | **7.1 (High)**, `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:L/A:N` |
| Vendor notification status | Submitted to Aliyun Xianzhi, then rejected during platform review; vendor receipt unconfirmed |

## Verification and limits

**Dynamically verified:** On Android 2.2.0, a non-first-party page opened through the `web` deep link invoked `getAccessToken` while my own account was signed in. The bridge returned `SUCCESS` with a nonempty `accessToken`. The screenshot shows the third-party page notice and bridge result; the token and other personal information are redacted.

<img src="evidence/01-bridge-output.png" alt="Dynamic verification with my own account; token redacted" width="240">

**Supported by static code analysis:** Decompiled code shows that the returned string comes from `TokenManager`'s valid-token retrieval path. The app uses the token in Bearer authorization headers for REST and SSE requests. The client also contains account-content write APIs and bridge methods that write local data. The next section identifies the relevant code locations.

**Not verified:** I did not use the exposed token to perform backend reads or writes, and did not determine whether specific server endpoints require additional authorization. Other sensitive bridge methods were not individually verified at runtime. Testing involved only my own account and the Android version above; iOS, other versions, and third-party accounts were not tested.

## Root cause and code evidence

| Stage | Observation | Static location |
|---|---|---|
| External page reaches the WebView | The exported deep-link entry supports a `web` route and passes the supplied URL to the web screen without restricting its origin at that point | `MainActivity` deep-link handling |
| Bridge exposure | `QXWebView` injects `QwenChatAndroid`. A host allowlist flag is set after a page loads, but the sensitive-method dispatch in `QXJSBridge.postMessage` does not use that flag as a gate | `QXWebView.java:224`; `QwenChatWebViewClient.java:326`; `QXJSBridge.java:658` |
| Token returned | `getAccessToken` calls `TokenManager.y()` through `GetAccessTokenKt`. It reports an error if no token is available and otherwise returns the nonempty token to the page callback | `GetAccessToken.java:84–100`; `GetAccessTokenKt.java:44`; `TokenManager.java:1587–1616` |
| Token use | The app's network layer places the token in an `Authorization: Bearer` header | `NetworkModuleKt.java:73`; `SseAuthHeaderFactory.java:100` |

These code locations refer to local APK decompilation; the decompiled sources are not included in this repository. The runtime screenshot establishes that a third-party page obtained the token. Static code explains that result and how the client uses the token. Client code alone does not establish the server's final authorization decision for every endpoint.

## Impact and CVSS 3.1 assessment

A third-party page obtains an account access token across the app's intended web-origin boundary. The client uses that token for backend Bearer authentication, creating a risk of reading account data and performing actions as that account. The exact backend read and write scope still needs server-side verification.

| Metric | Value | Rationale |
|---|---|---|
| `AV:N / AC:L / PR:N / UI:R` | Network, low complexity, no prior attacker privilege, user interaction required | An external page enters through the deep link; runtime verification involved user action |
| `S:U` | Unchanged | The app and its account service are assessed under the same security authority |
| `C:H` | High | An account-level access token was demonstrably exposed to a third-party page, and static code shows its use for request authentication. This is a direct, serious confidentiality impact; it does not require proof that every account resource was read |
| `I:L` | Low | Static code shows write capabilities in the bridge and client, but the range and consequences of backend writes using the exposed token were not dynamically verified. A limited integrity impact is used conservatively |
| `A:N` | None | No service availability impact was observed or verified |

The rating follows the [FIRST CVSS 3.1 specification](https://www.first.org/cvss/v3.1/specification-document). If testing with my own account later establishes that the token can modify critical account data, `I` should be reassessed. Static reachability is not presented as a completed backend operation.

## Remediation

1. Validate the target URL scheme and origin at the deep-link entry, and apply the same checks to subsequent page navigation.
2. Use a WebView without sensitive JSBridge methods for third-party pages. Check the current page origin on each sensitive bridge call in trusted pages.
3. Enforce the existing allowlist flag during bridge authorization and apply separate controls to token, storage, and other sensitive methods.
4. Add regression tests for external pages, navigation, and origin changes before bridge callbacks.

## Disclosure timeline

| Date | Event |
|---|---|
| 2026-12-20 | Submitted to the Aliyun Xianzhi platform (xianzhi.aliyun.com). |
| 2026-12-21 | Rejected during Xianzhi platform review. Platform comment: “AI生成的报告，请确保您理解报告中提到的所有问题和危害，并提供人工评估和验证结果” (AI-generated report; please ensure you understand all issues and harms described in it, and provide a human assessment and verification results). |
