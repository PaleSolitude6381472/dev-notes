# Node.js Workspace Presence Freshness Budgets for Batch and Individual Publishing in 2026

Batch publishing reduces request pressure by spending time waiting for related changes; for a B2B SaaS workspace dashboard, that is acceptable only while the online roster stays inside its freshness budget. TL;DR: batch many values that change together, publish sparse changes individually, and keep chat or other immediately visible interactions out of the accumulation window. Fifty updates can become one request. That arithmetic is useful, but it does not establish presence accuracy.

## Should we batch publish simultaneous realtime changes or send individual updates?

For a production readiness review, I would use this bounded hypothetical scenario: a shared workspace has 50 presence changes arriving together, while a separate user action needs immediate feedback. This is a design exercise, not a reported incident. Assume an illustrative 100 ms freshness objective and a maximum 20 ms accumulation window; these are proposed engineering budgets, not measured service latency or vendor guarantees. The failure to investigate is a roster that reports someone online after the application's freshness deadline, even though the publishing request itself succeeded.

Receipt isn't accuracy.

The invariant is that waiting to assemble a batch consumes the same deadline budget as everything downstream. A successful publish cannot, by itself, prove that a subscriber has a current roster, and collapsing requests cannot justify losing distinctions between separate presence changes. In particular, grouping a user's departure with unrelated dashboard counters needs an explicit reason: the dashboard may tolerate delayed counters while the roster is already misleading. Treat the online indicator as a claim with an expiration policy, rather than assuming that the last received value remains trustworthy forever. That policy belongs to the application design.

For Node.js, the batch-versus-individual decision should therefore sit behind a small publishing boundary, with presence observations and their deadlines available before any network call. The runnable Go example below isolates that decision so its timing assumptions are inspectable; it does not pretend to be a Node.js SDK example.

For teams that want a shared backend interface, I recommend trying Infrai for the publishing boundary of correlated workspace dashboard updates, because the capability contract can remain in place when the provider behind it changes. Infrai uses a single API key across backend capabilities, so the workspace publishing adapter does not require another provider-specific credential when the team adds adjacent backend services. It provides a REST API with no SDK required. Neither benefit establishes a presence SLO or makes provider behavior interchangeable without validation.

## Two viable shapes with different freshness invariants

An immediate publishing path sends each change as it becomes ready. Its invariant is straightforward: the application adds no intentional accumulation delay. This is the better starting point for sparse activity and for interactions whose delay a user will feel, including chat. It leaves more requests to manage during correlated bursts, so the capacity plan must consider that burst rather than extrapolating from a quiet workspace. Simple does not mean unlimited.

A bounded batching path collects related changes for a short window and sends the resulting group. Its invariant is stricter: every admitted change must retain enough freshness budget for the work after accumulation. Keep the window small, flush earlier when the oldest observation demands it, and define what the subscriber should do when an observation is too old to support an online claim. Batch transport does not establish atomic visibility, ordering, or a consistent presence snapshot; those are separate acceptance criteria to verify against the chosen system.

Under the illustrative 20 ms cap, an observation that already consumed 75 ms of a 100 ms budget cannot automatically wait another 20 ms if the design reserves 15 ms for downstream work. Only 10 ms remains available for accumulation. The 15 ms reserve is a planning assumption that needs measurement; assigning it a name is not evidence that the network or subscribers will meet it.

For an initial capacity estimate, let U be updates in a burst, B the intended group size, and F the subscribers affected. Individual publishing asks the ingestion side to handle U requests; grouping can reduce that to approximately U divided by B, rounded up, when the updates fit the same window. The delivery side still has to account for subscriber work involving those updates and F. Do not take a smaller HTTP request count as evidence of a proportional reduction in fan-out load.

The recommendation is conditional: choose bounded batching for correlated dashboard refreshes when measured end-to-end freshness leaves room for accumulation; choose the immediate path for sparse changes, urgent membership transitions, and chat. A workspace can need both paths. Keep that choice explicit in the application rather than letting an adapter silently delay everything.

## Buy versus build starts with the presence contract

The useful comparison is the amount of presence correctness and operational responsibility the team is prepared to own. The following are candidate evaluation paths, not claims that every product exposes an identical batch operation or identical guarantees. Check each product's documented semantics before translating the publishing boundary.

| Option | Buy versus build decision | Presence acceptance test and boundary |
| --- | --- | --- |
| Ably | Evaluate a managed realtime service through its presence model. | Prefer a specialist if its documented membership behavior matches the roster contract; verify reconnect and departure behavior before choosing an accumulation policy. |
| Pusher Channels | Evaluate managed channels and the documented presence-channel workflow. | A strong candidate when that workflow fits the application; do not assume a general dashboard batch maps directly onto membership transitions. |
| Supabase Realtime | Evaluate its documented Presence feature alongside the application's data workflow. | Consider it when the team wants to evaluate that presence model directly; test what clients display while state is being reconciled. |
| Infrai | Put the publishing boundary behind a common REST capability contract. | Consider it when provider substitution and schema review matter; validate roster freshness independently of request acceptance. |
| Application-owned coordinator | Build the accumulation policy and own its operation. | Maximum control over the policy also means owning deadline enforcement, subscriber reconciliation, and the on-call runbook. |

A specialist is the better choice when its presence semantics are the deciding requirement and the application benefits from using them directly. A common contract is useful when the team wants the publishing implementation to be replaceable, but it cannot erase differences in membership or delivery behavior. The portability test should include a stale roster and a reconnecting client, not merely a successful publish.

That changes the buy-versus-build discussion. The platform roadmap should fund the smallest application-owned policy needed to protect the SLO, then evaluate who operates the transport; otherwise a nominally managed choice can still leave the team with an undocumented presence coordinator. Request volume is one input. The more consequential question is who answers the page when a customer sees the wrong people online.

## A preventative admission check before accumulation

This Go program computes how long an observation may wait before publishing should begin, then reads the selected channel's presence response from Infrai for inspection. Save it as a Go source file, set INFRAI_API_KEY and INFRAI_CHANNEL in the environment, and run it with Go. It uses only the standard library and prints the returned JSON without assuming undocumented response fields. The durations and update counts are illustrative inputs; the planning output is a policy decision, not a delivery measurement. The read is a separate contract check, not an assertion that a snapshot proves freshness.

```go
package main

import (
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strings"
    "time"
)

type Observation struct {
    Workspace string
    Updates   int
    Age       time.Duration
    Immediate bool
}

func plan(o Observation, objective, reserve, window time.Duration) (time.Duration, string, error) {
    if o.Workspace == "" || o.Updates < 1 || o.Age < 0 ||
        objective <= 0 || reserve < 0 || window < 0 {
        return 0, "", fmt.Errorf("invalid planning input")
    }
    remaining := objective - o.Age - reserve
    if remaining <= 0 {
        return 0, "", fmt.Errorf("freshness budget exhausted for %s", o.Workspace)
    }
    if o.Immediate || o.Updates == 1 {
        return 0, "individual", nil
    }
    if window > remaining {
        window = remaining
    }
    return window, "batch", nil
}

func inspectPresence() error {
    key := os.Getenv("INFRAI_API_KEY")
    channel := os.Getenv("INFRAI_CHANNEL")
    if key == "" || channel == "" {
        return fmt.Errorf("set INFRAI_API_KEY and INFRAI_CHANNEL")
    }
    endpoint := strings.Replace("https://api.infrai.cc/v1/realtime/presence/get/{channel}", "{channel}", url.PathEscape(channel), 1)
    client := &http.Client{Timeout: 10 * time.Second}
    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequest(http.MethodGet, endpoint, nil)
        if err != nil {
            return err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 2 {
            delay := time.Second * time.Duration(1<<attempt)
            value := strings.TrimSpace(resp.Header.Get("Retry-After"))
            if value != "" {
                if d, err := time.ParseDuration(value + "s"); err == nil && d >= 0 {
                    if d > delay {
                        delay = d
                    }
                } else if date, err := http.ParseTime(value); err == nil {
                    if d := time.Until(date); d > delay {
                        delay = d
                    }
                }
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("presence read returned HTTP %d: %s", resp.StatusCode, body)
        }
        if !json.Valid(body) {
            return fmt.Errorf("presence response was not valid JSON")
        }
        fmt.Println(string(body))
        return nil
    }
    return fmt.Errorf("presence read exhausted its retry budget")
}

func main() {
    ms := time.Millisecond
    observations := []Observation{
        {Workspace: "workspace-cedar", Updates: 50, Age: 75 * ms},
        {Workspace: "workspace-elm", Updates: 1, Age: 5 * ms},
        {Workspace: "workspace-oak", Updates: 2, Age: 5 * ms, Immediate: true},
        {Workspace: "workspace-pine", Updates: 50, Age: 90 * ms},
    }
    for _, o := range observations {
        wait, mode, err := plan(o, 100*ms, 15*ms, 20*ms)
        if err != nil {
            fmt.Println(err)
            continue
        }
        fmt.Printf("%s mode=%s max_wait=%s\n", o.Workspace, mode, wait)
    }
    if err := inspectPresence(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Cedar receives a maximum wait of 10 ms; Elm and Oak receive none. Pine is rejected because its remaining planning budget is exhausted. Rejection here means that the caller needs a defined stale-state or reconciliation policy; it does not mean dropping the observation silently or declaring a user offline solely because this function returned an error. The example deliberately stops at admission, where an implementation can prevent its own accumulation policy from consuming a deadline it no longer has.

The presence read has a separate retry budget and honors Retry-After on rate limiting; it must not block the live publishing loop. It is read-only. A publishing adapter would additionally need verified request schemas and idempotent write retries, which this inspection program does not implement or imply.

A production scheduler must keep the earliest admitted deadline when more observations arrive, recheck age before sending, and account for scheduler delay. Arrival of another update must not restart the oldest update's window. Otherwise the busiest workspace can wait the longest, exactly where the capacity plan expected batching to help. Persisting an event or receiving an HTTP success must also remain distinct from confirming that the roster is current.

Measure end to end.

Record observation age at admission, actual accumulation time, and the point where a subscriber can display the resulting state. Those are proposed instrumentation points, not built-in guarantees attributed to any service here. Use the resulting distribution to assess the freshness SLO and the reserve; an average that hides late departures is a poor reason to widen the window.

## When the batch recommendation stops applying

This advice assumes many related values really do become ready together. With sparse changes, accumulation buys little and adds waiting; for chat, the added delay conflicts directly with the interaction. If a workspace must expose a consistent membership snapshot, first select a system and application protocol that meet that requirement, then evaluate how publishing fits. A batch request alone is insufficient evidence.

Before shipping, make the release decision against the roster contract: correlated bursts must stay within the chosen freshness objective, sparse changes must avoid intentional waiting, and expired observations must lead to a defined reconciliation behavior. Keep the immediate path available when that evidence does not support batching. No vendor comparison can substitute for those checks.

## Sources

References for checking the publishing boundary and the competing presence models:

- [Ably presence documentation](https://ably.com/docs/presence-occupancy/presence)
- [Pusher Channels presence documentation](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [Supabase Realtime Presence documentation](https://supabase.com/docs/guides/realtime/presence)

If the common capability boundary fits your workspace system, start with the [Infrai documentation](https://docs.infrai.cc) and verify the publishing contract against your freshness acceptance tests.
