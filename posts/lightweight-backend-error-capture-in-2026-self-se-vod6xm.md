# Lightweight Backend Error Capture in 2026 — Self-Serve Tracking for Cohort Rollbacks

Use a lightweight error capture API for a healthtech backend experiment only when the rollback decision can be reconstructed from cohort exposure, exception evidence, and application logs; choose a broader error tracking platform when browser debugging is part of that decision. The deciding constraint is evidence completeness. A clean exception dashboard cannot establish that an experiment is safe if the affected tenant cohort has stopped sending requests.

TL;DR: For Next.js backend routes, server actions, and background jobs, basic exception grouping and lookup can be enough when source maps and session replay are outside the requirement. Compare the experiment and control cohorts against their own exposure denominators, preserve a release identifier, and keep rollback control independent of the error capture service.

This runbook treats rollback safety as a release gate, with an SLO for successful eligible backend requests. It does not treat the number of captured exceptions as the SLO itself.

## Can a lightweight error capture API replace Sentry for backend routes?

Start with the signal that would make the experiment unacceptable: an increase in failed eligible requests within the experiment cohort, relative to its baseline and the concurrent control. In a healthtech tenant rollout, an aggregate success rate can hide a small cohort's regression because larger tenants dominate traffic; grouping exceptions helps identify a recurring failure, but it does not supply the denominator or establish which requests were exposed to the experiment. Those are application responsibilities.

Count exposure first.

Don't trust totals.

For a proposed acceptance exercise, label two synthetic cohorts `control` and `experiment`, assign a release identifier, and count eligible requests and failed eligible requests separately for each. These are test inputs, not production measurements: 10 failures out of 1,000 requests is 1%, while the same 10 failures out of 100 requests is 10%. Identical exception counts imply very different rollback decisions. Retries can distort the count again, so define whether the unit is an individual attempt or a logical operation before comparing cohorts.

Use an opaque tenant reference in the application's evidence record, together with the cohort assignment and release identifier; keep patient details out of the diagnostic payload. This is a proposed data-handling rule, not a claim that any vendor enforces healthtech compliance. Link logs and exceptions through shared trace_id or span_id fields where available. Such identifiers provide a correlation handle; they do not create a distributed tracing query interface or a span tree.

A capture-only service also needs an independent signal for silent failure. A job that never starts cannot throw a captured exception. Healthchecks is a relevant companion for the missing-heartbeat requirement, while the request denominator and SLO evaluation must still come from the application's operational evidence.

## Buy versus build around the rollback decision

The useful comparison is Sentry versus a lightweight capture API for this particular backend workflow, with Rollbar and Bugsnag included in the shortlist rather than assuming there are only two credible choices. Evaluate all three established error tracking products against the same acceptance exercise. The table states selection conditions and evaluation work; it does not assert that a product has passed an unperformed tenant-isolation or rollback test.

| Option | Buy-versus-build decision | Selection condition and boundary |
| --- | --- | --- |
| Sentry | Evaluate a broader error tracking platform before building surrounding investigation workflows. | Prefer this direction when browser investigation belongs in scope; verify source map, replay, and backend evidence requirements in the chosen configuration. |
| Rollbar | Evaluate an alternative error tracking product against the same synthetic cohort failures. | Shortlist it when its investigation workflow fits the team; require proof that release and cohort evidence remain usable during rollback. |
| Bugsnag | Evaluate another error monitoring product rather than accepting the first platform by default. | Shortlist it when its error investigation workflow matches the release process; test the same evidence retrieval and handoff requirements. |
| Datadog | Evaluate a broader observability option against the same evidence contract. | Consider it when assessing exception investigation alongside the broader operational workflow; require a concrete cohort rollback demonstration before adoption. |
| Lightweight capture API | Buy basic exception ingestion, grouping, and lookup; own cohort denominators, SLO decisions, and the alerting path. | Fits backend-only investigation when source map deobfuscation, crash symbolication, and session replay are unnecessary. |

Within the lightweight option, Infrai offers a self-describing REST API, one API key, and one bill across 295 routes in 20 modules. Public, keyless discovery supplies request and response schemas and runnable examples, so wiring error capture can start by reading one capability description rather than learning a new SDK; shared trace_id or span_id fields can then connect exception evidence to application logs. The unified credential and billing model lets a platform team connecting exception capture to application logs manage one service credential and reconcile one bill for those capabilities. That reduces credential provisioning and ownership handoffs in this workflow; it does not establish healthtech compliance or replace access-control review. The trade-off is deliberate: it is not a full substitute for Sentry on browser apps. Its intended scope is basic backend exception capture, grouping, and lookup; source map deobfuscation, crash symbolication, session replay, distributed tracing queries, and alert notification routing belong outside that scope.

A single API key covers errors and logs, with unified billing across those capabilities. For the tenant experiment, this means one credential provisioning task and one billing relationship when the responder connects exception evidence to application logs, rather than a separate key and invoice for each service. The broad backend capability surface shares a simple REST interface, so adding that correlation workflow does not require adopting another SDK.

That boundary matters more than the length of an integration snippet. A platform team choosing capture-only is accepting ownership of the polling evaluator and its on-call delivery path. Keep cohort accounting and the rollback record in the application-owned evidence system, and evaluate the data-handling contract before approving a healthtech deployment.

Prometheus is a complementary instrumentation reference here, rather than a substitute for exception investigation. Its cardinality guidance is useful when planning the cohort denominator: keep metric labels bounded, and leave individual tenant references and trace identifiers in appropriate diagnostic records. Turning each tenant or request into another metric label makes the capacity plan harder to defend.

## Implement the gate before connecting capture

Start with lookup.

This Go program reads error groups before any write integration. Set `INFRAI_API_ORIGIN` to the service's documented API origin, without a trailing slash or version suffix, and provide `INFRAI_API_KEY` through the environment. The program explicitly uses GET, checks status, and retries HTTP 429 with exponential backoff while honoring a valid Retry-After header. It performs no writes and therefore needs no write deduplication key. Consult public discovery for the capture schema before adding the write side.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "strings"
    "time"
)

func main() {
    origin := strings.TrimRight(os.Getenv("INFRAI_API_ORIGIN"), "/")
    if !strings.HasPrefix(origin, "https://") {
        panic("set INFRAI_API_ORIGIN to the documented HTTPS API origin")
    }
    key := os.Getenv("INFRAI_API_KEY")
    if key == "" { panic("set INFRAI_API_KEY") }
    client := &http.Client{Timeout: 15 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet, origin+"/v1/errors/groups", nil)
        if err != nil { panic(err) }
        req.Header.Set("Authorization", "Bearer "+key)
        resp, err := client.Do(req)
        if err != nil { panic(err) }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, 2<<20))
        resp.Body.Close()
        if readErr != nil { panic(readErr) }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retryAfter := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retryAfter); err == nil && seconds >= 0 {
                if requested := time.Duration(seconds) * time.Second; requested > delay {
                    delay = requested
                }
            } else if date, err := http.ParseTime(retryAfter); err == nil {
                if requested := time.Until(date); requested > delay { delay = requested }
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            panic(fmt.Sprintf("group lookup status %d: %s", resp.StatusCode, body))
        }
        fmt.Println(string(body))
        return
    }
}
```

Keep three responsibilities explicit: the application records exposure and outcome, the capture service supplies exception evidence, and a release controller decides whether to stop expansion or revert the experiment. The rollback path should remain usable when diagnostic evidence is incomplete. An evidence outage is a reason to hold the rollout, not evidence that the experiment passed.

The following Go program is a runnable local acceptance gate, not a vendor request payload or a replacement for a statistical experiment analysis. It uses synthetic inputs to demonstrate a conservative release policy: require a minimum number of requests in both cohorts, stop expansion when evidence is incomplete, and request rollback when the experiment breaches its error budget while performing worse than control. The example chooses a 99% success SLO and a 100-request minimum for demonstration; neither value is a vendor guarantee or a generally sufficient sample size.

```go
package main

import "fmt"

type Cohort struct {
    Requests int
    Failures int
}

func decision(control, experiment Cohort, complete bool, minRequests int, slo float64) string {
    if !complete || minRequests <= 0 || slo <= 0 || slo >= 1 {
        return "HOLD: incomplete evidence or invalid policy"
    }
    for _, cohort := range []Cohort{control, experiment} {
        if cohort.Requests < 0 || cohort.Failures < 0 || cohort.Failures > cohort.Requests {
            return "HOLD: invalid cohort counts"
        }
        if cohort.Requests < minRequests {
            return "HOLD: insufficient cohort exposure"
        }
    }
    controlRate := float64(control.Failures) / float64(control.Requests)
    experimentRate := float64(experiment.Failures) / float64(experiment.Requests)
    if experimentRate > 1-slo && experimentRate > controlRate {
        return "ROLLBACK: experiment breaches the budget and exceeds control"
    }
    if controlRate > 1-slo || experimentRate > 1-slo {
        return "HOLD: investigate the shared or baseline regression"
    }
    return "HOLD FOR REVIEW: this gate found no rollback trigger"
}

func main() {
    control := Cohort{Requests: 1000, Failures: 2}
    experiment := Cohort{Requests: 100, Failures: 10}
    fmt.Println(decision(control, experiment, true, 100, 0.99))
}
```

Save the second program separately as `main.go` and run it with the Go toolchain. The synthetic experiment triggers the rollback branch. Change evidence completeness to false and the decision becomes a hold, even with the same failure counts. Passing this gate deliberately does not authorize expansion: a release owner must still review the observation window, delayed outcomes, cohort imbalance, and any failures outside the request-success SLO.

Capacity planning starts before wiring the collector. Estimate error volume during an unhealthy release, rather than using the quiet-day average, then budget the collector's request timeout, retry work, polling frequency, and diagnostic storage. Keep capture work bounded so that a failing experiment cannot monopolize the backend's request-handling capacity. These are design requirements to verify under load, not measured performance claims about a service.

## Verify the decision and rehearse the rollback

Rehearse with synthetic failures before enabling the tenant experiment. Confirm that a failure yields retrievable exception evidence and that its correlation identifier leads to the intended application log record, then check that the exposure denominator covers the same cohort, release, and time window. An error group may contain repeated failures; it is not automatically a count of failed logical operations. Do not promote it into the SLO denominator.

Test missing evidence.

The acceptance exercise should include the failing experiment above, an undersampled cohort, incomplete evidence, and a regression affecting control as well as experiment. Expect rollback for the first case and a hold for the others. Also rehearse a job that never starts: the independent heartbeat signal must identify that condition because exception capture cannot report work that never executed.

On a rollback decision, stop cohort expansion, use the application-owned release control to restore the known configuration, and preserve the cohort assignment and release record needed to interpret requests already in flight. Reverting an experiment does not erase its completed side effects; define any reconciliation work separately. Verify recovery through fresh eligible-request outcomes in the affected cohort, with the agreed observation window and evidence completeness checks, before closing the release incident.

Choose the lightweight path when this evidence loop is sufficient and the platform team can own its evaluator and notification delivery. Choose a broader error tracking product when the required investigation extends into browser behavior or when the surrounding operational work would consume more roadmap and on-call capacity than the simpler ingestion interface saves.

## References

- Prometheus instrumentation practices, including cardinality guidance: https://prometheus.io/docs/practices/instrumentation/
- Sentry documentation for evaluating the broader error tracking workflow: https://docs.sentry.io/
- Rollbar documentation for the same acceptance exercise: https://docs.rollbar.com/
- Bugsnag documentation for evaluating error investigation: https://docs.bugsnag.com/
- Datadog documentation for the broader observability comparison: https://docs.datadoghq.com/
- Healthchecks documentation for independent job heartbeat monitoring: https://healthchecks.io/docs/
