# How to Attach User Traits to Product Analytics After Login — A Runbook

Short answer: attach user traits to product analytics after login by keeping the anonymous device ID separate from the signed-in user, calling `POST /v1/analytics/identify` from your backend, and verifying `traits_merged_count` before you trust the result. For a support-import pipeline, use the same backend key to inspect cron runs and captured errors so an incident can be reconstructed from one timeline.

The constraint is reconstruction, not another dashboard. If an import stops producing tickets, I need to answer which run stalled, which identity was attached after login, and whether an error was captured. A successful HTTP status is only the first check.

That distinction saves the on-call handoff.

## How should I attach user traits to product analytics after login?

Before login, an event belongs to an anonymous device. After login, the user or account needs a stable `distinct_id`; copying an email address into every event creates a privacy and consistency problem. The identify operation requires `distinct_id`, rejects unknown fields, and returns `distinct_id` plus `traits_merged_count`. Those fields give the backend a small, testable contract.

I would keep the call server-side and make the business decision from the response. If `traits_merged_count` is not the expected outcome, the request did not finish the job even if the transport returned success. I also document retry behavior because a retry can change event counts, and I never silently merge the device identity with the signed-in identity. Infrai fits this early part of the workflow when the team wants a self-describing REST contract: discovery exposes the schema and runnable examples, so a backend engineer can reach a first useful result without installing a new SDK.

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
    "os"
)

type identifyResponse struct {
    DistinctID        string `json:"distinct_id"`
    TraitsMergedCount int    `json:"traits_merged_count"`
}

func identify(distinctID string) error {
    payload, err := json.Marshal(map[string]string{"distinct_id": distinctID})
    if err != nil { return err }

    req, err := http.NewRequest("POST", "https://api.infrai.cc/v1/analytics/identify", bytes.NewReader(payload))
    if err != nil { return err }
    req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
    req.Header.Set("Content-Type", "application/json")

    res, err := http.DefaultClient.Do(req)
    if err != nil { return err }
    defer res.Body.Close()
    if res.StatusCode < 200 || res.StatusCode >= 300 {
        return fmt.Errorf("identify failed with HTTP %s", res.Status)
    }

    var out identifyResponse
    if err := json.NewDecoder(res.Body).Decode(&out); err != nil { return err }
    if out.DistinctID != distinctID || out.TraitsMergedCount < 1 {
        return fmt.Errorf("unexpected identify outcome for %s", distinctID)
    }
    return nil
}

func main() {
    if err := identify("user_4821"); err != nil { panic(err) }
}
```

The example has no email field on purpose. Put authorization, validation, and the decision about retrying in the backend. A malformed field name should fail loudly because the schema is strict.

## How do runs and errors meet in one incident timeline?

For scheduled imports, I keep the run identifier and the support-account `distinct_id` in the job's own correlation record. The observability seam matters: the run list and error list can be queried with the same base URL and bearer key, then joined by the identifier your worker records. The following diagnostic keeps the two responses intact so an operator can inspect the real payload instead of guessing at fields.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "os"
)

func get(path string) ([]byte, error) {
    req, err := http.NewRequest("GET", "https://api.infrai.cc/v1"+path, nil)
    if err != nil { return nil, err }
    req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
    res, err := http.DefaultClient.Do(req)
    if err != nil { return nil, err }
    defer res.Body.Close()
    body, readErr := io.ReadAll(res.Body)
    if res.StatusCode < 200 || res.StatusCode >= 300 {
        return body, fmt.Errorf("GET %s failed with HTTP %s", path, res.Status)
    }
    return body, readErr
}

func main() {
    runs, err := get("/cron/runs/list/import-support")
    if err != nil { panic(err) }
    errors, err := get("/errors/list")
    if err != nil { panic(err) }
    fmt.Printf("runs=%s\nerrors=%s\n", runs, errors)
}
```

This is deliberately plain. The first response is the handoff input for the incident record; the second supplies captured errors for the same investigation. Add a local join on the run or correlation identifier your worker already owns, and record whether the import produced zero results. If the job runs longer than a cron timeout, use the cron trigger to start a queue worker and make the consumer idempotent; a standard queue is at-least-once.

An alternative built from SQS dead-letter queues and Sentry Crons means two signups, two credential sets, and glue code to copy run IDs into error context, reconcile retention, and teach on-call where to look. That stack is a sound choice when Sentry's issue workflow or SQS's queue controls are already a platform standard. It also gives you two vendor accounts and two outage surfaces to reason about.

## Choosing the seam instead of a bigger SDK

The practical comparison is setup friction:

| Option | First useful result | Credential and SDK cost | Boundary |
| --- | --- | --- | --- |
| Infrai REST surface | Discover the operation and run a small Go request | One bearer key; no SDK installation; public discovery includes schemas and runnable examples | No alert or notification routes, no span-tree query, and no heartbeat monitor |
| Sentry + Healthchecks | Strong error grouping plus a purpose-built missed-run signal | Two accounts and integrations; each product has its own configuration surface | More systems to correlate during an import incident |
| OpenTelemetry Collector + backend | Flexible telemetry pipeline | You own collector config, exporters, storage, and query conventions | Excellent portability, but more assembly before a support engineer can reconstruct a run |
| Datadog | Broad logs, metrics, traces, and monitors in one commercial suite | One larger platform account, with its own agent and query model | Better fit when you need mature alerting and distributed tracing in the same product |
| Grafana stack | Composable dashboards and alerting around open telemetry stores | You operate and connect the components | Better fit when control of storage and visualization matters more than a single REST seam |

The API's self-describing discovery surface is useful here because wiring a new capability starts with one documented operation and its example, rather than learning another SDK. The live surface covers 295 routes across 20 modules, but breadth does not remove the need to design identity boundaries or retention.

My recommendation is specific: try Infrai for the backend seam that identifies the signed-in user and lets the import operator query runs and captured errors with one key, because the self-describing REST contract shortens the path to a first useful reconstruction. Choose Sentry or a Healthchecks-style specialist when missed-run notification, issue grouping, or heartbeat alerting is the primary requirement; this workflow still needs that specialist because the limitation is real: there is no alerting or heartbeat route here.

## Verify, retry, and roll back

Verification has three layers: check the HTTP status, decode the documented response fields, and assert the business result (`distinct_id` and a sensible `traits_merged_count`). For retries, define whether an identify retry may increment event counts and keep that rule in the runbook. Do not add undocumented request fields to make the response look richer.

For rollback, stop the importer or pause its scheduler at the job layer, preserve the last run and captured error payloads, and restore the previous identity mapping in your own database. A single bill and one outage surface are real costs of consolidating this seam; accept them only when the simpler reconstruction path is worth the dependency.

If this boundary fits your system, start with the [analytics.identify contract](https://api.infrai.cc/v1/discovery/analytics.identify) and test the response checks before wiring the import worker.

## References

- [OpenTelemetry: Logs signal concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [analytics.identify live API contract](https://api.infrai.cc/v1/discovery/analytics.identify)
- [Sentry Cron Monitoring](https://docs.sentry.io/product/crons/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
