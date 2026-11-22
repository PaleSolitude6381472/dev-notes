# How to Budget Go OTP Login Provider Polling Status and SMS Retry

Require a bounded SMS OTP login session before a property marketplace seller opens a new order notification: cap provider status polling, keep resends behind server-side admission control, and grant access only after successful code verification. Delivery visibility helps explain a delay; it cannot establish that the seller has authenticated.

**Short answer:** A polling-based OTP provider can support basic SMS 2FA when the application owns expiry, retry limits, and abuse prevention. Budget that work before rollout. A webhook-dependent login state machine is the wrong starting point for a service whose delivery events are retrieved by polling.

The operational objective here is narrow: notify a property-management marketplace seller about a new order, then let that seller authenticate to view it. Keep the notification and the login challenge separate, so repeated taps on the order notice cannot independently create an unlimited stream of codes. This guide uses admission control as its organizing principle: determine how much verification work an order can trigger, implement that bound, and rehearse what happens when the budget is exhausted.

## How should an OTP login provider budget status polling without webhooks?

Watch outstanding challenges and status requests per active session, alongside the time from challenge creation to successful verification. A delivery receipt answers a transport question. A verified challenge answers an authentication question. Mixing those states can make a delivery dashboard look healthy while sellers remain outside their accounts, and making receipt arrival a prerequisite for checking a submitted code can add avoidable waiting to an already delayed order response.

Separate those states.

For a planning exercise, assume 600 simultaneously active seller challenges, one status check every 5 seconds, and a 120-second observation window. Those are proposed operating parameters, not measured provider limits or an OTP expiry guarantee. They imply about 120 status requests per second while all sessions are polling, and at most 24 planned checks per session. If the scenario doubles to 1,200 active challenges, the same policy requires about 240 requests per second before retries; that is the point at which a platform lead should question the admission budget, rather than assume a provider migration will remove the work. Spread polling schedules across sessions to avoid synchronized bursts.

Define an SLO for successful legitimate sellers completing verification within an agreed interval, and measure it separately from delivery-status freshness. Choose the target after establishing a baseline. Neither an accepted send request nor a successful status lookup belongs in the numerator for authenticated sellers.

A small budget is useful only if exhausted work stops. Closing the browser tab should release polling capacity; refreshing the page should recover the existing challenge from server state instead of silently renewing its allowance.

## Step 1 Choose the ownership boundary before buying delivery

The buy-versus-build decision starts with who owns the authentication state machine. The comparison below identifies evaluation boundaries; it doesn't claim comparative delivery rates, supported regions, or measured latency. Validate each candidate against the same seller acceptance exercise before choosing it.

| Candidate | Buy-versus-build boundary to evaluate | Acceptance question and trade-off |
| --- | --- | --- |
| Twilio Verify | Evaluate a verification-focused product against the application's existing challenge service. | Does its documented challenge lifecycle fit the seller login policy? Compare integration work with the coupling introduced by adopting that lifecycle. |
| Vonage Verify | Evaluate another verification-focused option with the same expiry, resend, and abuse test cases. | Can the required seller journey be expressed without duplicating conflicting state in the application? Inspect the current channel and regional requirements explicitly. |
| Amazon SES | Evaluate email delivery if the team intends to own an email-code fallback. | Email delivery is a different purchase from hosted SMS verification; include code generation, expiry, verification, and abuse controls in the build estimate. |
| Infrai | One key, one bill means unified credentials and consolidated billing for the seller's email order notice and SMS login. Its self-describing REST API has public discovery with schemas and runnable examples, so wiring a capability starts with reading its example rather than learning another SDK. | Basic SMS 2FA fits a service that owns polling, resend windows, and attempt limits. The broad capability surface spans 295 routes across 20 modules under a single API key; the benefit is fewer credentials to administer and invoices to reconcile, not a delivery guarantee. |

That second advantage belongs in the operating model, not the delivery SLO. A single API key and unified billing reduce the number of credentials to rotate and invoices to reconcile across the order-notice and authentication workflow; they do not establish that a seller received a code, and a shared credential requires deliberate access controls. The broad capability surface puts email and SMS under the same API conventions. Keep the integration benefit separate from evidence of delivery reliability.

Don't mistake a short integration for a short on-call commitment. A shared REST interface can reduce integration work, while the application still needs durable challenge ownership and a way to stop abusive sends; a verification-focused product deserves the same scrutiny because adopting its lifecycle can move policy decisions across the vendor boundary.

For this workflow, require the application to own geographic admission rules and spending circuit breakers by destination country. If the roadmap requires voice, WhatsApp, RCS, SMTP relay, or advanced channel failover, make those explicit selection criteria and evaluate a service designed for that journey. For an email-code fallback, budget application-owned code generation and verification separately from email delivery. Use immediate transactional notices here; don't make recovery depend on canceling scheduled email.

## Step 2 Run a bounded admission policy before connecting a provider

Save the following as `main.go` and run `go run main.go`. It is a complete local policy exercise for a Go service supporting the seller journey, including a Node.js application that delegates authentication policy to that service. It sends no messages. The assertions exercise polling capacity, resend cooldown, bounded retry delay, and verification-attempt exhaustion, without guessing a provider's request fields or response states.

```go
package main

import (
    "fmt"
    "time"
)

type Session struct {
    Expires time.Time
    NextPoll time.Time
    NextResend time.Time
    Polls int
    Resends int
    Attempts int
}

func (s *Session) Poll(now time.Time) bool {
    if !now.Before(s.Expires) || now.Before(s.NextPoll) || s.Polls >= 24 {
        return false
    }
    s.Polls++
    s.NextPoll = now.Add(5 * time.Second)
    return true
}

func (s *Session) Resend(now time.Time) bool {
    if !now.Before(s.Expires) || now.Before(s.NextResend) || s.Resends >= 2 {
        return false
    }
    s.Resends++
    s.NextResend = now.Add(30 * time.Second)
    return true
}

func (s *Session) Attempt(now time.Time) bool {
    if !now.Before(s.Expires) || s.Attempts >= 5 {
        return false
    }
    s.Attempts++
    return true
}

func retryDelay(attempt int, retryAfter time.Duration) time.Duration {
    delay := time.Second
    for i := 0; i < attempt && delay < 16*time.Second; i++ {
        delay *= 2
    }
    if retryAfter > delay {
        return retryAfter
    }
    return delay
}

func require(ok bool, message string) {
    if !ok {
        panic(message)
    }
}

func main() {
    start := time.Date(2026, time.November, 21, 9, 0, 0, 0, time.UTC)
    s := Session{
        Expires: start.Add(120 * time.Second),
        NextResend: start.Add(30 * time.Second),
    }
    for second := 0; second < 120; second++ {
        s.Poll(start.Add(time.Duration(second) * time.Second))
    }
    require(s.Polls == 24, "unexpected polling budget")
    require(!s.Resend(start.Add(29*time.Second)), "early resend admitted")
    require(s.Resend(start.Add(30*time.Second)), "first resend denied")
    require(!s.Resend(start.Add(30*time.Second)), "duplicate click admitted")
    require(s.Resend(start.Add(60*time.Second)), "second resend denied")
    require(!s.Resend(start.Add(90*time.Second)), "resend cap exceeded")
    for i := 0; i < 5; i++ {
        require(s.Attempt(start.Add(70*time.Second)), "attempt denied early")
    }
    require(!s.Attempt(start.Add(71*time.Second)), "attempt cap exceeded")
    require(!s.Poll(s.Expires), "expired poll admitted")
    require(retryDelay(2, 12*time.Second) == 12*time.Second, "retry hint ignored")
    require(retryDelay(20, 0) == 16*time.Second, "backoff cap exceeded")
    fmt.Println("seller property-order policy checks passed")
}
```

The numbers are illustrative application policy: 2 resends, a 30-second cooldown, and 5 verification attempts. Set them alongside the actual challenge lifetime and seller support requirements. The code's session expiry is a local observation deadline; changing it doesn't extend a provider-issued code.

This example is deliberately single-threaded. Before connecting delivery, persist the challenge and make each admission transition atomic across workers, including the reservation of an attempt before an external request starts. Otherwise two replicas can both read one remaining allowance and both send. Browser button disabling cannot close that race. Per-session limits also need account, destination, and network admission controls: creating a fresh session must not reset the seller's abuse budget.

The retry delay calculation is only a scheduling primitive: an adapter handling HTTP 429 must honor a valid Retry-After value, add appropriate scheduling jitter, and stop if the next retry would cross the session deadline. Retry attempts must consume a budget too. For writes, reuse the same supported idempotency key for retries of one intended action; a deliberate new resend is a separate action. Inspect the capability schema before wiring it, check response status, and surface the actual error without treating transport acceptance as successful verification.

Next, perform one admitted status observation with this separate program. Save it as `status.go` and run `go run status.go`. Set `PROVIDER_ORIGIN` to the trusted HTTPS API origin without a path, `INFRAI_API_KEY` to the server-side credential, and `SMS_MESSAGE_ID` to an existing message ID associated with the seller's challenge. The adapter preserves the opaque response rather than inventing response fields. This is a read, so it cannot send a duplicate message.

```go
package main

import (
    "context"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func observe() error {
    origin, err := url.Parse(os.Getenv("PROVIDER_ORIGIN"))
    if err != nil {
        return err
    }
    if origin.Scheme != "https" || origin.Host == "" || origin.User != nil ||
        (origin.Path != "" && origin.Path != "/") || origin.RawQuery != "" || origin.Fragment != "" {
        return fmt.Errorf("configure a trusted HTTPS API origin without a path")
    }
    key, id := os.Getenv("INFRAI_API_KEY"), os.Getenv("SMS_MESSAGE_ID")
    if key == "" || id == "" {
        return fmt.Errorf("missing credential or message ID")
    }
    path := strings.Replace("/v1/sms/status/{id}", "{id}", url.PathEscape(id), 1)
    endpoint := strings.TrimRight(origin.String(), "/") + path
    ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
    defer cancel()
    client := &http.Client{
        Timeout: 8 * time.Second,
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint, nil)
        if err != nil {
            return err
        }
        req.Header.Set("Authorization", "Bearer " + key)
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, 65537))
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if len(body) > 65536 {
            return fmt.Errorf("status response exceeds local size limit")
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 2 {
            delay := time.Second * time.Duration(1<<uint(attempt))
            hint := resp.Header.Get("Retry-After")
            if seconds, err := strconv.ParseInt(hint, 10, 32); err == nil && seconds >= 0 {
                if d := time.Duration(seconds) * time.Second; d > delay {
                    delay = d
                }
            } else if when, err := http.ParseTime(hint); err == nil {
                if d := time.Until(when); d > delay {
                    delay = d
                }
            }
            deadline, _ := ctx.Deadline()
            if !time.Now().Add(delay).Before(deadline) {
                return fmt.Errorf("rate-limit retry exceeds observation deadline")
            }
            timer := time.NewTimer(delay)
            select {
            case <-ctx.Done():
                timer.Stop()
                return ctx.Err()
            case <-timer.C:
            }
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("status lookup HTTP %d: %s", resp.StatusCode, body)
        }
        fmt.Println(string(body))
        return nil
    }
    return fmt.Errorf("observation attempts exhausted")
}

func main() {
    if err := observe(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Keep this output in a restricted diagnostic context. A production worker should store the documented observation fields against its existing challenge, avoid logging sensitive response content, and distribute polling times across sessions; the adapter's three-request ceiling must count toward the shared poll budget.

## Step 3 Verify the seller journey before widening admission

Run `go run main.go` first; the expected result is `seller property-order policy checks passed`. A panic blocks rollout. Then use a controlled integration environment to test the actual adapter against documented request and response schemas, preserving the separation between message delivery, code verification, and access to the seller's order.

Test the waiting screen.

Submit a valid code while the delivery observation is still pending, and confirm that access depends on the verification result. Double-click resend, refresh the page, and repeat from another browser: the application must recover the same challenge budget rather than issuing independent allowances. Exercise HTTP 429 with a Retry-After hint longer than the remaining session lifetime; the worker must stop, and the UI must offer a clear next action without promising that another message was sent. Never display a synthetic delivery success merely because the last observation was old.

For capacity acceptance, compare actual poll counts with the 24-check allowance and include retry traffic in the worker budget. A second worker must not double the allowance. Record challenge age, admission denials, observation age, and verification completion without recording OTP values. Measure the seller-completion SLO over legitimate login attempts; track notification delivery separately, since an order notice and a login challenge are different operations even when they reach the same phone.

Promote only when these invariants hold. A successful local exercise proves the policy arithmetic, not carrier delivery or production throughput.

## Step 4 Roll back admission without replaying seller messages

If the canary breaches the agreed completion SLO or consumes more polling capacity than planned, stop admitting new challenges through the new integration and retain existing challenge ownership until those sessions complete or expire. Keep order notifications independent so an authentication rollback cannot replay every marketplace order notice. Reverting code must preserve attempt counters, expiry, and idempotency records.

Do not automatically resend unresolved challenges through a second provider: that introduces another message and another verification lifecycle. An intentional restart should invalidate the application's old challenge before a new one is admitted, with a clear explanation to the seller. Scheduled SMS cancellation can be useful where applicable, but cancellation is not evidence that an already delivered code disappeared; local authorization rules remain decisive.

The exit criterion is modest: legitimate sellers can authenticate to view the new order, stale observations cannot authorize them, and exhausted budgets stop generating work. Buy delivery where it helps. Own those invariants.

## References

- Twilio Verify documentation: https://www.twilio.com/docs/verify
- Vonage Verify documentation: https://developer.vonage.com/en/verify/overview
- Amazon SES developer guide: https://docs.aws.amazon.com/ses/latest/dg/Welcome.html
- Apple Password AutoFill documentation: https://developer.apple.com/documentation/security/password_autofill
