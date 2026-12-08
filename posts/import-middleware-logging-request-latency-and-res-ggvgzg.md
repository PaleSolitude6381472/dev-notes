# Import Middleware Logging: Request Latency and Response Status Code Before Rollback

Use structured middleware logging to connect request latency and response status code to the overdue marketplace import that pages the on-call; the least complex useful design pairs those logs with a durable completion timestamp checked against the expected schedule. Consider an illustrative page: “Catalog import overdue; expected window closed; no committed result.” The responder should see the schedule window, last durable completion, and release identity before opening a log search.

Short answer: Express middleware with Pino in Node.js can produce structured request and response logs containing latency and status code, but those records describe the HTTP exchange. To alert when scheduled imports stop producing results, connect that exchange to an explicit import completion event and a freshness signal. Gate rollback on compatibility with queued work and committed data, rather than treating a successful response as proof that the marketplace catalog changed.

Silence needs evidence.

## What should have fired before the catalog went stale?

Work backward from the page. A request was accepted, an import was expected to run, and a result was due; the missing observation is whether that scheduled unit of work reached its durable completion boundary. A response log cannot establish that boundary when processing continues after the response, and an empty error search cannot establish it either. The operational question is how long the marketplace can tolerate an overdue result before stale inventory becomes an unacceptable service outcome.

Define the boundary before choosing a threshold. A completed import might mean that a catalog snapshot was committed and made available to its intended readers. That is a proposed contract, not a universal definition: if publishing the snapshot is a separate operation, logging completion at download time would move the signal earlier than the outcome being protected. The completion event belongs after the operation that satisfies the contract. An illustrative schedule makes the distinction concrete. Suppose a feed is due every 15 minutes and the team allows 5 minutes after its scheduled boundary for a durable result. Those are design inputs, not measured performance. The overdue check compares the current window with its deadline and accepted completion; it should not merely ask whether any request arrived in the last 20 minutes, because an unrelated retry could keep that weaker signal green indefinitely.

Zero rows needs a policy.

If an unchanged feed is a legitimate result, record a completed validation with its result count and window identity. If an empty feed violates the import contract, emit a rejected outcome instead. Otherwise, the same zero becomes “healthy” in one dashboard and “missing” in another, leaving the responder to invent business semantics during a page.

## How should middleware ship structured request and response logs?

For the reader implementing Express request logging, the useful middleware boundary is response completion: capture elapsed time and the final response status there, while preserving the identifier assigned when the request entered the application. A handler-entry log has neither the completed duration nor the final outcome. Treat a connection that closes before completion as a distinct outcome; do not synthesize a successful response status for it.

With Pino, use a structured object for those fields rather than embedding them in a formatted sentence. The request event should carry a stable event name, request identifier, normalized route, response status code, elapsed duration with an explicit unit, and release identity. An import trigger should also carry its schedule window and import identifier so the worker can preserve that relationship. Keep feed payloads, credentials, and unrestricted request bodies out of the logging contract.

Acceptance isn't completion.

The worker then emits a separate completion event after the durable boundary. That event needs the import identifier, window identity, release identity, completion time, and accepted result count. Keep request duration and import duration distinct: the former helps explain API behavior; the latter accounts for work performed after acceptance. Neither substitutes for the deadline check.

The following Go example models the event-construction boundary for completed responses. It is intentionally a small, compilable logging component, rather than an alternative implementation of the application's middleware. Its caller supplies the final status after response completion and passes the resulting JSON records to the application's log collector.

```go
package importlog

import (
	"io"
	"log/slog"
	"time"
)

type Recorder struct {
	logger *slog.Logger
}

func New(dst io.Writer) *Recorder {
	return &Recorder{
		logger: slog.New(slog.NewJSONHandler(dst, nil)),
	}
}

func (r *Recorder) ResponseFinished(
	requestID, importID, windowID, route, release string,
	statusCode int,
	started time.Time,
) {
	r.logger.Info("request_finished",
		"request_id", requestID,
		"import_id", importID,
		"window_id", windowID,
		"route", route,
		"release", release,
		"status_code", statusCode,
		"duration_ms", time.Since(started).Seconds()*1000,
	)
}

// Call only after the durable result satisfies the import contract.
func (r *Recorder) ImportCommitted(
	importID, windowID, release string,
	rows int64,
	committedAt time.Time,
) {
	r.logger.Info("import_committed",
		"import_id", importID,
		"window_id", windowID,
		"release", release,
		"rows", rows,
		"committed_at", committedAt.UTC().Format(time.RFC3339Nano),
	)
}
```

The code emits evidence. It does not implement durable delivery, validate the completion contract, or decide whether an overdue window should page. Calling the second method before committing the result would invalidate the entire design, however attractive the JSON looks.

This approach is not suitable for proving delivery to a log backend: the local event alone cannot establish remote receipt. The trade-off is explicit: use a durable delivery protocol when audit completeness is required, accepting additional storage and recovery work; use bounded diagnostic shipping when application availability takes priority over retaining every request record.

RFC 5424 provides severity semantics for syslog. A severity value classifies a message; it does not prove that an expected event occurred. Keep an ordinary completion record at an appropriate informational level and let the deadline evaluation establish the alert condition, rather than making every scheduled run emit an error to attract attention.

## Make the freshness signal survive missing logs

Logs explain a missed window, but a deadline evaluator needs an authoritative account of expected work and accepted completion. Prefer checking durable completion state when that state already exists. Deriving freshness solely from delivered logs adds a dependency on the logging path: delayed shipping can look like a stalled importer, and a dropped completion record can keep an otherwise healthy window overdue.

OpenTelemetry's metrics concepts describe measurements aggregated over time. Use that distinction deliberately: metrics support aggregate operational views, while the durable window record establishes which scheduled result exists. A completion-age measurement can support the alert, with an independent indication of when the evaluator last checked the source. Missing evaluator data must remain unknown rather than silently becoming a healthy zero.

Don't page blindly.

Keep identifiers out of metric dimensions when their values grow with every request or import. Retain them in structured logs and durable state, where they support investigation; use bounded dimensions for aggregate views. Capacity planning starts here, because a per-request identifier used as a metric dimension changes the storage problem with every new request.

Log shipping deserves its own budget. As an illustrative sizing exercise, 100 completed requests per second at an assumed 1 KB per record produces about 100 KB per second before transport overhead; a 60-second downstream interruption therefore requires roughly 6 MB of buffering for those records alone. Include worker events, bursts, retry traffic, and overhead before choosing an actual limit. These figures demonstrate arithmetic, not a benchmark.

Bound the queue. Decide explicitly whether a full buffer blocks application work or drops records, and expose that condition to operators. Blocking can extend request latency and consume capacity; dropping weakens incident evidence. Neither choice should silently redefine whether an import actually completed.

## Keep rollback evidence compatible across releases

Keep the old worker viable.

Rollback safety starts before deployment. Preserve event names, field types, window identifiers, and completion semantics across the release boundary so that the previous version and the new version can both interpret work already accepted. A rollback that restores request success while abandoning queued imports has not restored the outcome being monitored.

A focused predeployment exercise should follow one accepted window through delayed execution, duplicate delivery, durable commit, and rollback to the previous worker. Verify that duplicate execution cannot falsely advance the window, that a failed commit cannot emit accepted completion, and that previously queued work remains readable after rollback. Also test a log-shipping interruption separately: it should degrade evidence without rewriting durable completion state.

This is where buy versus build belongs in the decision, rather than in a feature inventory.

| Responsibility | Buy a managed capability | Build and operate it |
| --- | --- | --- |
| Log collection and retention | Require documented buffering, loss signals, export, and retention boundaries | Own capacity, backpressure, upgrades, and recovery |
| Deadline evaluation | Require explicit missing-data behavior and reviewable rule changes | Own scheduler health, state reconciliation, and alert evaluation |
| Rollback evidence | Require access to retained release and outcome fields | Own event compatibility and the investigation path |

These are acceptance criteria, not claims about any particular service. A managed collector can reduce infrastructure work while leaving completion semantics with the application team; building the collector adds an operational surface whose on-call cost must fit the roadmap. Require an exportable event contract either way, because rollback investigation should not depend on remembering which dashboard happened to exist before the release.

## Close the page on evidence, and price false positives in attention

The runbook should lead from the overdue window to durable state, then to the correlated request and worker events, and finally to the release that accepted or processed the work. If the state proves completion but shipping is delayed, investigate the telemetry path. If completion is missing, establish whether the old release can safely consume the pending work and existing data before choosing rollback.

A deadline is an SLO decision. Set it from the tolerated freshness delay and observed execution behavior, then review it against actual pages; the illustrative 5-minute allowance is unsuitable as a production default without that evidence. A threshold tighter than routine completion variation buys earlier pages at the expense of unnecessary interruption, while a loose threshold spends the marketplace's freshness allowance before the responder can act.

False positives have a capacity cost too. Every page competes.

Each unnecessary page consumes attention that the same platform team needs for releases and recovery, and repeated noise makes a later rollback decision harder to trust. Close the loop by checking whether the page identified a genuinely overdue result and whether the evidence supported a safe action. Request status is useful evidence. The scheduled outcome is the promise.

## References

The metrics source supports the distinction between measurements and aggregated operational views. The severity source defines syslog severity semantics; neither specifies this marketplace's completion contract or alert threshold.

## Further reading

- OpenTelemetry, Metrics signal concepts: https://opentelemetry.io/docs/concepts/signals/metrics/
- RFC 5424, The Syslog Protocol: https://datatracker.ietf.org/doc/html/rfc5424
