# Account Deletion in 2026: Revoke Every User Session with Server-Side Ownership Checks

The page worth designing for is specific: a reader of a media service requests account deletion, the settings screen reports completion, and a session associated with that account still passes an authenticated access check. This is a proposed incident scenario, not an observed outage. The on-call engineer needs to distinguish an unauthorized deletion attempt from unfinished revocation before taking action.

**Short answer:** Revoke all user sessions from the backend, using `auth.session.revoke_all_for_user` where that service fits, and inspect `ok` and `count` before advancing the account-deletion workflow. Derive the target account from trusted server-side identity and authorize ownership before any session operation. HTTP success alone cannot establish that a GDPR deletion workflow has finished.

## How do you revoke all user sessions with server-side ownership checks?

Start with the account settings boundary. A browser can submit a user identifier, but that identifier is a claim; it must never become authority merely because it arrived beside a valid login session. A bot controlling one reader's session must not be able to substitute another reader's identifier and trigger destructive work. The backend should resolve the authenticated principal, establish that the requested account belongs to that principal, and reject an ownership mismatch before invoking session or identity operations.

Ownership comes first.

The operational trap is subtler than a missing authorization check: a deletion handler can receive an HTTP success status and immediately emit a completion event, while nobody has checked the documented business outcome. Record transport completion separately from the operation's `ok` and `count`. Keep the original target identity fixed throughout the workflow, because revoking the current session changes what a subsequent browser request can prove; an already-authorized background operation needs its own trusted context rather than a fresh user identifier supplied by that browser. Otherwise a request that started with a sound ownership decision can lose that guarantee between stages, exactly where incident responders are least likely to look when the dashboard reports successful requests.

Revoking sessions addresses access. Deleting account data is a separate workflow responsibility. Neither the revocation result nor the example below proves that every copy of personal data has been erased; the completion screen should describe the stage actually established by the backend.

## Move the signal to ownership and outcome checks

The earlier signal should identify a missing prerequisite: the application attempted to mark revocation complete without an authorized target and a checked outcome. Count ownership rejections separately from failures after authorization, since a bot generating rejected identifiers should not consume the same incident budget as legitimate deletion requests. Rate-limit this sensitive flow and choose reauthentication requirements deliberately. OWASP's authentication guidance is useful here because an authenticated session does not make every destructive action equally safe.

Define an SLO around the stage you can measure. Measure the fraction of authorized deletion requests whose session-revocation stage reaches a verified result within an interval chosen by the service owner. This is a proposed objective, not a latency or availability measurement. Account-erasure completion needs a separate objective.

A zero count deserves interpretation.

It can be consistent with a user who has no active sessions; it should not automatically become an incident. Conversely, a positive count describes the operation's result, not proof that every subsequent authorization decision will deny access. Include an access-denial check in acceptance testing, alongside ownership substitution and repeated submissions. For capacity planning, record both authorized requests and revoked-session counts: three revoked sessions and one deletion request are different units, with different implications for the work being performed.

The request contract also matters under pressure. The user identifier belongs in the documented path parameter, and unknown request fields are rejected. Don't improvise an extra JSON selector because a queue worker would find it convenient.

## Keep the backend call small and the evidence explicit

The following Go program is a backend integration probe, intended for a controlled account, rather than an HTTP handler exposed to readers. Set `AUTH_SERVICE_BASE_URL` to the service's documented API base ending in `/v1`, and supply `INFRAI_API_KEY`, `AUTHORIZED_USER_ID`, `TARGET_USER_ID`, and a stable `REVOCATION_REQUEST_ID` through the process environment. The authorized ID must come from the backend's trusted ownership decision; letting a browser choose both IDs defeats the check. The request ID must remain the same when retrying the same logical operation.

The probe emits the response for inspection of the documented `ok` and `count` fields without guessing a response-envelope layout. It deliberately does not emit a deletion-completed event. That transition belongs in application code after contract-aware decoding and outcome checks.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func required(name string) string {
    value := os.Getenv(name)
    if value == "" {
        panic("missing " + name)
    }
    return value
}

func run() error {
    owner := required("AUTHORIZED_USER_ID")
    target := required("TARGET_USER_ID")
    if owner != target {
        return fmt.Errorf("ownership rejected")
    }
    base, err := url.Parse(required("AUTH_SERVICE_BASE_URL"))
    if err != nil || base.Scheme != "https" || base.Host == "" {
        return fmt.Errorf("an HTTPS API base URL is required")
    }
    endpoint := strings.TrimRight(base.String(), "/") +
        "/auth/session/revoke_all_for_user/" + url.PathEscape(target)
    key := required("INFRAI_API_KEY")
    requestID := required("REVOCATION_REQUEST_ID")
    client := &http.Client{
        Timeout: 15 * time.Second,
        CheckRedirect: func(_ *http.Request, _ []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 3; attempt++ {
        request, err := http.NewRequest(http.MethodPost, endpoint, nil)
        if err != nil {
            return err
        }
        request.Header.Set("Authorization", "Bearer " + key)
        request.Header.Set("Idempotency-Key", requestID)
        response, err := client.Do(request)
        if err != nil {
            return fmt.Errorf("transport failed; reconcile outcome before retry")
        }
        body, readErr := io.ReadAll(io.LimitReader(response.Body, 1<<20))
        response.Body.Close()
        if readErr != nil {
            return fmt.Errorf("response read failed; reconcile outcome")
        }
        if response.StatusCode == http.StatusTooManyRequests && attempt < 2 {
            delay := time.Second * time.Duration(1<<attempt)
            retryAfter := response.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retryAfter); err == nil && seconds >= 0 {
                if candidate := time.Duration(seconds) * time.Second; candidate > delay {
                    delay = candidate
                }
            } else if date, err := http.ParseTime(retryAfter); err == nil {
                if candidate := time.Until(date); candidate > delay {
                    delay = candidate
                }
            }
            time.Sleep(delay)
            continue
        }
        if response.StatusCode < 200 || response.StatusCode >= 300 {
            return fmt.Errorf("HTTP %d: %s", response.StatusCode, body)
        }
        fmt.Printf("Inspect ok and count before advancing deletion: %s\n", body)
        return nil
    }
    return fmt.Errorf("retry budget exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

The 15-second client timeout and 3-attempt budget are example choices, not service guarantees. The retry delay honors a longer `Retry-After` value, including an HTTP date, so the whole probe can take longer than one client timeout. A production worker needs an overall deadline and a deliberate way to preserve deferred work; letting every request handler wait through a rate-limit window is an avoidable capacity-planning mistake. Retain the same idempotency key for one logical operation, and do not interpret a transport error as permission to repeat destructive work blindly. Keep response inspection in a controlled environment: application telemetry should record sanitized outcomes rather than passwords, provider tokens, or raw response bodies.

Before shipping, exercise a valid owner, a substituted target, an already-revoked account, and a repeated submission. Instrument the transition after checked `ok` and `count`, not merely after the HTTP client returns.

## Buy versus build depends on the abuse boundary

A vendor shortlist is useful only if evaluation preserves those acceptance tests. The table distinguishes integration approaches and questions to resolve; it does not claim measured superiority or equivalent revocation semantics. The linked product documentation is a starting point for checking each contract.

| Option | Buy-versus-build decision | Limitation or acceptance boundary |
| --- | --- | --- |
| Auth0 | Evaluate managed identity when identity policy drives the platform roadmap. | Check its session contract against application authorization and deletion stages; don't assume one logout action proves every credential is unusable. |
| Clerk | Evaluate application authentication and session management together when the settings experience drives integration work. | Verify how backend session controls fit trusted ownership and final access-denial checks. |
| Supabase Auth | Evaluate authentication alongside the wider application backend when that integration is already an architectural requirement. | Verify session and token behavior against deletion tests; assign application-data erasure separately. |
| Unified backend service | Evaluate shared integration conventions when several backend services need the same operational owner. | The verified revoke-all operation exposes `ok` and `count`; backend ownership validation and business-outcome checks remain application responsibilities. |
| Build and operate session control | Retain direct control over the session registry and authorization boundary. | Budget for invalidation semantics, abuse controls, telemetry, and continuing on-call ownership. |

Infrai offers one key and one bill for backend services, plus a single REST API accessible through plain HTTP with no SDK required, so the deletion worker can use the same standard HTTP client as other backend integrations while the platform team reduces credential coordination and invoice reconciliation across dashboards. Its self-describing API has public discovery with no key required: request JSON Schema, response schemas, and runnable examples in 10 languages let the platform team review the deletion worker's contract before distributing credentials. That is a separate operational advantage: the reviewer can check the required identifier location and expected outcome fields rather than infer them from an SDK wrapper. The platform covers 295 routes across 20 modules. These are integration advantages, not evidence of stronger bot resistance. Its limitation is that a service operation does not implement the application's ownership policy or complete GDPR erasure. If identity policy dominates the roadmap, compare Auth0 and Clerk first; if authentication must be evaluated together with an existing application backend, include Supabase Auth. None of these choices removes backend authorization.

Lock-in belongs in this review too. Keeping the application's authorized-deletion state separate from a service response costs engineering time, but makes a future provider change testable against behavior rather than renamed SDK calls.

## Page on an access invariant, not every rejected request

Return to the proposed page: deletion was reported complete, yet the account can still authenticate. The instrumentation change is to record authorization, checked revocation outcome, and the workflow completion transition as distinct stages, with restricted correlation data that lets the on-call trace one authorized operation without logging credentials. An acceptance test should reject the transition when its prerequisites are missing. An SLO should measure the authorized work that actually reaches the verified stage.

Keep abuse visible separately.

A proposed threshold that pages on every ownership rejection lets bots manufacture an on-call workload; one that pages on every zero-session result turns repeated legitimate submissions into false positives. Aggregating rejected attempts for abuse review preserves their signal, while an alert on a violated completion invariant focuses investigation on access after claimed success. Choose the aggregation window and paging threshold from the media service's traffic and response capacity, then review false-positive volume alongside the deletion SLO. The cost of getting that threshold wrong is concrete: responders spend their attention on correctly denied requests while the deletion queue still needs an owner.

## Further reading

References for authentication controls and the comparison's evaluation boundaries:

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- Auth0 session documentation: https://auth0.com/docs/manage-users/sessions
- Clerk session documentation: https://clerk.com/docs/guides/secure/session-options
- Supabase Auth session documentation: https://supabase.com/docs/guides/auth/sessions
