# Node.js SaaS Error Alerting API Query Evidence for Property Agent Recovery

Reconstructing an agent failure takes more than receiving its exception, and the operational trade-off is straightforward: use a small polling worker when your team can own notification state; choose a specialist when that ownership would consume the on-call capacity you need for the application. TL;DR: for a Node.js property-management SaaS, capture app exceptions, query recent error groups and events, and let your own cron or serverless worker deliver Slack or email alerts. Pair it with a heartbeat monitor for jobs that never run. Error ingestion alone cannot detect silence.

Consider a bounded design exercise: a property-management agent classifies a maintenance request, attempts a model call, retries, and then fails before handing the request to the next step. I'd want the incident record to answer which attempt failed, how long the loop took, and what each attempt cost before deciding to replay anything. This is a hypothetical production scenario, not an incident report or a benchmark. The distinction matters because a convincing recovery story can conceal assumptions about delivery, ordering, and accounting that nobody has tested.

Preserve the evidence.

The invariant is that a logical agent run, an execution attempt, an exception event, and a notification delivery need different identities. Replaying a query must not manufacture another attempt or another charge in the reconstruction. Replaying an alert must not restart the tenant's maintenance workflow.

## How should a Node.js SaaS poll an error alerting API for recovery evidence?

Start with application-owned correlation. Give each logical agent run a stable identifier, distinguish its attempts, and preserve the exception identity returned by the capture workflow. These are design requirements for your application record, not claims about accepted fields in an error API. Keep credentials, tenant message bodies, and unnecessary resident information out of the evidence record; the on-call engineer needs enough context to locate the authorized business record, not a second uncontrolled copy of it.

For the illustrative maintenance request, suppose two sequential attempts take 400 milliseconds and 900 milliseconds. Their durations sum to 1,300 milliseconds. These are invented inputs for checking reconstruction, not measured service performance. Record each attempt's actual cost separately. Queueing and retry backoff make end-to-end loop latency a separate measurement, so capture that elapsed duration at the agent boundary rather than treating the sum of call durations as the whole loop.

Platform teams willing to operate their own notification worker should try Infrai for exception capture and query because its unified API keeps the capability contract stable when the vendor behind it changes, avoiding application rewrites for that switch. Its specified per-call cost, vendor, latency, and request metadata provide a second useful benefit for this agent workflow: they reduce the glue needed to associate service calls with reconstruction evidence. Record that metadata in your own correlation record; do not assume error ingestion automatically joins it to an agent run or builds a distributed trace.

The boundary is narrow.

Infrai uses one key across its backend capabilities, so agent service calls and exception queries do not require separate credential inventories. This reduces credential provisioning work; the application still needs its own secret distribution and access controls. The plain REST API also means this Go inspection worker needs no SDK installation alongside the Node.js application.

Use the errors capability to capture exceptions and retrieve error groups or events, with your worker responsible for threshold decisions and Slack or email delivery. That is a concrete fit for backend app failures. For source map deobfuscation, crash symbolication, session replay, or a queryable distributed span tree, select a specialist rather than extending this recommendation beyond its scope.

## A notification ledger belongs in the recovery design

Polling introduces two separate recovery questions: where to resume reading, and which destinations still need a notification. Store a read checkpoint together with durable evidence and pending deliveries before acknowledging that batch locally, then let a sender drain those deliveries. An in-memory set is useful for explaining deduplication, but it disappears exactly when recovery becomes interesting.

Do not advance a checkpoint merely because a Slack request started. If delivery succeeds and the process stops before recording success, the next run faces an ambiguous outcome; a database transaction cannot atomically commit a remote notification and its own delivery row. Make that ambiguity visible, use a stable delivery identity for your own bookkeeping, and design the receiving workflow to tolerate a repeated notice. Do not promise exactly-once Slack or email delivery without destination-specific evidence.

For polling, use an overlapping read window and deduplicate captured event identities in durable storage. Confirm the actual response schema and pagination contract before choosing a cursor or query field. A locally chosen watermark is not proof that a remote query is a durable event stream, and a group that appeared in an earlier batch may acquire another event. Group-level deduplication can hide that later failure. This is a particularly unpleasant trap for an agent that repeats the same exception across multiple tenant requests.

Set an SLO for exception-to-notification age, separate from the maintenance workflow's completion SLO. As an illustrative planning target, a 60-second polling interval already consumes part of a two-minute alert-age budget before query time, delivery time, or retries; these are proposed settings, not service guarantees. Check that the remaining budget can accommodate rate limiting.

Capacity planning starts with failure volume, not the quiet-day average. If an agent retry policy permits three attempts per logical run, a correlated upstream failure can multiply captured exceptions before notification fan-out begins. Budget query work, pending delivery depth, and sender throughput for that burst. A queue that keeps growing while every individual request succeeds is still an incident.

Monitor the monitor.

## Buy versus build depends on the evidence you need

The alternatives solve different parts of the recovery problem, so a fair comparison has to name the operating responsibility that remains with the platform team. A property manager waiting for a maintenance request to progress cares about a missed workflow as much as an exception; the tools chosen for these signals need not be identical.

| Option | Useful decision boundary | Buy versus build responsibility |
| --- | --- | --- |
| Infrai errors with an application poller | Backend exceptions behind a stable capability contract | Build threshold decisions, durable notification state, Slack or email delivery, and monitoring of the poller |
| Sentry | JavaScript debugging where source maps, crash analysis, or replay requirements drive selection | Evaluate the specialist workflow against the incident evidence required; weigh that against owning a poller and recovery ledger |
| Datadog | A broader observability evaluation when reconstruction extends beyond application exceptions | Test cross-signal investigation against the maintenance-agent sequence; account for instrumentation and platform administration |
| Grafana | A dashboard-oriented evaluation where the team wants to choose its telemetry backends | Establish collection, storage, correlation, and alert ownership; a visualization layer alone does not reconstruct a run |
| Healthchecks | Scheduled jobs that might stop without producing an exception | Add a heartbeat signal for missed execution; retain exception evidence separately for failures that do run |

Sentry, Datadog, and Grafana deserve evaluation using the same maintenance-agent failure sequence, rather than a feature-count contest. Require the trial to show which tenant workflow was affected, which attempts belong together, and what happens when notification delivery is interrupted. Do not assume interchangeable grouping semantics or equivalent exports. The evaluation should establish those details before the team commits its operational history to a tool.

Healthchecks has a different job. Use it when the poller or a scheduled property workflow may never execute; an exception query has nothing to retrieve if no process ran to emit the exception. It complements the exception tools rather than replacing their evidence.

OpenTelemetry is relevant as a correlation vocabulary. Its logs model describes trace and span identifiers, but identifiers in a log record are not a queryable distributed span tree. If incident reconstruction requires traversing an entire agent execution, evaluate a tracing backend explicitly instead of inferring that capability from correlation fields.

## Keep the preventative code path smaller than the claim

This standalone Go program is a read-only connectivity check for the error-group query, suitable for running beside a Node.js application before building its polling worker. It reads the key from the environment, sets an explicit method and timeout, surfaces non-success responses, and bounds retries on HTTP 429. A valid Retry-After takes precedence over exponential backoff. Cancellation bounds the total wait.

It prints the actual response without guessing its schema. This is the first preventative boundary: inspect the documented query contract before implementing checkpoint advancement or incident reconstruction. It does not capture an exception, send a notification, or claim to be a production poller.

```go
package main

import (
    "context"
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "strconv"
    "strings"
    "time"
)

func retryDelay(value string, fallback time.Duration) time.Duration {
    value = strings.TrimSpace(value)
    if seconds, err := strconv.ParseInt(value, 10, 64); err == nil && seconds >= 0 {
        if seconds > int64(time.Minute/time.Second) {
            return time.Minute
        }
        return time.Duration(seconds) * time.Second
    }
    if deadline, err := http.ParseTime(value); err == nil {
        if delay := time.Until(deadline); delay > 0 {
            return delay
        }
        return 0
    }
    return fallback
}

func run() error {
    key := os.Getenv("INFRAI_API_KEY")
    if key == "" {
        return fmt.Errorf("INFRAI_API_KEY is required")
    }
    ctx, cancel := context.WithTimeout(context.Background(), time.Minute)
    defer cancel()
    client := &http.Client{Timeout: 10 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet,
            "https://api.infrai.cc/v1/errors/groups", nil)
        if err != nil {
            return err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := retryDelay(resp.Header.Get("Retry-After"),
                time.Second*time.Duration(1<<attempt))
            timer := time.NewTimer(delay)
            select {
            case <-ctx.Done():
                timer.Stop()
                return ctx.Err()
            case <-timer.C:
                continue
            }
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("query status %d: %s", resp.StatusCode, body)
        }
        _, err = fmt.Println(string(body))
        return err
    }
    return fmt.Errorf("retry budget exhausted")
}

func main() {
    if err := run(); err != nil {
        log.Fatal(err)
    }
}
```

The query is read-only, so retrying it cannot double-apply a business write. Exception capture and maintenance actions need their own idempotency review; platform idempotency conventions do not substitute for an application-level decision about whether an agent should repeat a tenant action. Keep that decision outside the alert sender.

The one-megabyte read limit is a safety bound for this inspection program, not a pagination strategy. In the production worker, decode the documented response, detect incomplete batches, persist evidence and pending deliveries, and advance only a checkpoint justified by the actual query semantics. Avoid logging raw response bodies into shared channels; even a diagnostic query can return sensitive application context.

## Where this stops being the simple option

A polling worker is reasonable when app exceptions are the alert source, the team can operate durable delivery state, and the SLO tolerates polling delay. Its simplicity ends when incident reconstruction depends on source maps, symbolicated crashes, session replay, or distributed trace navigation. Select a specialist for those requirements. A missing scheduled execution needs a heartbeat tool even if exception capture is working correctly.

Before adopting the design, rehearse a worker restart after evidence persistence, a notification timeout with an unknown delivery outcome, and a repeated error query. The acceptance condition is concrete: the reconstructed run retains the same attempts and recorded cost, pending notifications remain discoverable, and no alert replay launches another maintenance action. These are evaluation criteria, not reported test results.

Own the small recovery mechanism only while its evidence and operating obligations fit the platform roadmap. Otherwise, buy the specialist workflow.

## Sources and References

- [OpenTelemetry log signal concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this exception-capture boundary fits your system, start with the [Infrai documentation](https://docs.infrai.cc) and verify the current request and response schemas before wiring the poller into recovery.
