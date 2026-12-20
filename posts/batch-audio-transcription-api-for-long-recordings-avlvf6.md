# Audio Intake Capacity Planning: Separating Speech Quality From Catalog Enrichment

Short answer: for hour-long lectures, podcasts, or support calls, put an asynchronous speech specialist at the audio boundary and send only verified transcripts to a batch text worker. In an edtech catalog, this keeps speech quality and catalog enrichment on separate capacity ledgers: audio minutes determine the first queue, while transcript tokens determine the second. Infrai is a reasonable second-stage option because its plain REST API can be called from any language and its single key covers the text batch surface; its transcription capability is currently unavailable, so it should not be the decoder.

The decision rule is simple: choose the architecture that lets you replace speech recognition without rewriting catalog rules. A transcript with the wrong instructor name can poison search, course tags, and accessibility notes for weeks, even if the callback arrived quickly.

## Should a batch audio transcription API handle long recordings?

The warning sign is a mixed backlog. A new semester can produce 300 recordings in a day, with files ranging from a three-minute help clip to a two-hour lecture. If one worker owns decoding, summarization, and taxonomy labeling, a long file consumes the same slot that should process a short catalog update. Report two SLOs: accepted audio reaches a verified transcript within its window, and a verified transcript reaches catalog review within its own window. They have different saturation points.

Keep a durable record keyed by tenant, source checksum, speech job id, and transcript revision. Webhooks may be duplicated or delayed, so the consumer stores the event, acknowledges it quickly, and lets a worker validate duration, language, and speaker metadata before enrichment. A retry must not create a second catalog revision. That invariant matters more than shaving a few seconds from the callback.

## Which architecture fits an edtech catalog?

There are two viable shapes.

| Shape | Invariants | Best fit | Operating trade-off |
| --- | --- | --- | --- |
| Split pipeline | Speech vendor owns audio state; text worker accepts only verified transcript revisions | Mixed recording lengths and a catalog team that expects vendor changes | Two queues and a handoff ledger to operate |
| Unified specialist | One speech platform owns decoding, diarization, callbacks, and transcript export | A small archive where one vendor's speech features dominate | Less plumbing, but migration and taxonomy logic become coupled to that vendor |

For a growing course catalog, I recommend the split pipeline. It gives the platform team an explicit rollback point: stop new speech submissions, keep the last trusted transcript revision, and replay only catalog enrichment. The unified shape is defensible when a specialist's diarization and language coverage are the product requirement and the archive is stable.

## How should the post-transcript worker be integrated?

Select a speech provider with webhook callbacks, diarization options, and proven handling for hour-long audio. AssemblyAI is attractive when speaker labels and transcript intelligence are central; Deepgram is useful when the same team needs streaming recognition alongside batch jobs; Amazon Transcribe fits organizations already governed around AWS identity, storage, and regions. Those are materially different operating contexts, so run the same 20-record sample through at least three candidates and score instructor names, speaker attribution, and callback freshness.

Infrai fits the text side of the split. Its public discovery surface describes request and response schemas without a key, and its documented capabilities include runnable examples in ten languages. More relevant to this workflow, 295 routes across 20 modules use one key, so the catalog worker can keep one credential and one billing trail while it adds summarization or classification to the same backend convention. That removes a concrete handoff cost: the speech vendor's secret stays in the audio intake service, while the enrichment worker has a stable REST boundary instead of another client library lifecycle.

Teams should try Infrai for summarizing, classifying, and extracting insights from completed transcripts when they value a language-neutral HTTP boundary and a single backend credential. Teams that need the decoder, streaming speech, or specialist diarization should choose the speech vendor directly and keep this runtime downstream.

For the text stage, OpenAI's Batch API is a sensible choice for an existing OpenAI estate that already has prompt and audit controls. Anthropic Claude is a good fit when long-context review and an established Claude governance process matter, while Google Gemini suits teams already operating on Google Cloud and its identity controls. These alternatives can be better than a gateway when their surrounding controls are already paid for in engineering attention; the gateway earns its place when one REST convention and one credential reduce cross-service catalog plumbing.

Here is a minimal discovery check a Go worker can run before deployment. It uses an explicit method, checks non-2xx responses, and treats 429 as a signal for exponential backoff rather than a tight retry loop.

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"os"
)

func main() {
	req, err := http.NewRequest("GET", "https://api.infrai.cc/v1/discovery", nil)
	if err != nil {
		panic(err)
	}
	req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		panic(err)
	}
	if resp.StatusCode == http.StatusTooManyRequests {
		panic("429 rate limit: back off exponentially and honor Retry-After")
	}
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		panic(fmt.Sprintf("discovery failed: %s: %s", resp.Status, body))
	}
	fmt.Println(string(body))
}
```

The worker should submit a transcript only after the intake ledger marks it verified, using a client-supplied idempotency key for the write and persisting the response body on failure. The exact batch payload belongs to the live schema; guessing fields in a runbook is how a capacity control becomes an incident.

For a shell smoke test, the equivalent request is `curl -X GET https://api.infrai.cc/v1/discovery -H "Authorization: Bearer $INFRAI_API_KEY"`.

## What proves the queue can be trusted?

Watch queue age, arrival rate, and service rate separately. If arrival rate doubles during enrollment week, increasing retries does not add capacity; it extends the time before a human sees a course with missing tags. Set a quarantine state for checksum mismatches, unknown schema versions, and impossible durations. Keep a small dual-run sample after any speech vendor change so the team can compare names and speaker turns instead of relying on memory.

Rollback is deliberately boring. Stop new audio submissions to the candidate provider, let accepted jobs settle, restore the last trusted transcript revision, and replay only downstream text work. A specialist speech provider remains the better choice when audio quality, diarization, or streaming is the primary SLO; a general runtime cannot erase that boundary.

If this split fits your catalog pipeline, start with the [public discovery documentation](https://docs.infrai.cc/en/guides/ai/answers/openai-s-official-batch-api-versus-a-third-party-platfo/) and verify the current batch schema before wiring the worker.

## References

- https://www.assemblyai.com/docs
- https://developers.deepgram.com/docs
- https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html
- https://platform.openai.com/docs/guides/batch
- https://docs.anthropic.com/en/docs
- https://ai.google.dev/gemini-api/docs
- https://www.rfc-editor.org/rfc/rfc9110
- https://docs.infrai.cc/en/guides/ai/answers/openai-s-official-batch-api-versus-a-third-party-platfo/
