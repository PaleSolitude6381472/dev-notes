# Notification Backend: How to Add Email Suppression With Explicit Delivery State

Route the developer's contact form to its support queue, hold the customer acknowledgment, and add the email suppression entry through an authorized backend before permitting another delivery decision. The deciding constraint is evidence: an HTTP success alone does not establish the suppression outcome, and a suppression record does not establish what happened to a previously submitted email.

TL;DR: Submit only the required `email` field for the suppression operation, inspect the returned record, and keep suppression state separate from delivery state. Preserve the support case even when its acknowledgment must remain blocked. For a developer tools platform, losing the customer's question because their address is suppressed would turn a notification policy into a support outage.

This runbook uses a proposed local policy, not a claim about a provider's default behavior. Its target is straightforward: every acknowledgment decision should have an attributable actor, a policy revision, a recipient, and an outcome that an operator can explain. Set the numerical SLO and evidence retention period with the team that owns the service; neither belongs in a vendor comparison as an invented guarantee.

## Why can a successful suppression request leave delivery state unresolved?

A contact form creates two obligations: get the report to the right team, and decide whether an acknowledgment may go back to the submitter. Queue assignment might depend on the affected developer product or the customer's selected topic. Suppression belongs to the second obligation. If those decisions share one success flag, an operator cannot distinguish a routed support case from an allowed email, much less demonstrate why a particular recipient was excluded.

Keep them separate.

The useful signal is a mismatch between the local notification decision and the evidence available for it: a form submission has a support destination, but its acknowledgment has neither a confirmed suppression result nor a recorded delivery outcome. An HTTP response can close the transport attempt while leaving the business decision open. Treating that response as “delivered” would be a category error, even if every network request completed exactly as designed.

Use distinct local states such as `held`, `suppression_confirmed`, and `needs_review` for the acknowledgment policy. Record delivery outcomes independently and only from delivery evidence. These names are application choices. They are not response enums, and they should never be inserted into a provider request merely because the backend needs them for its own audit trail.

## Step 1: Build the smallest request behind the authorization boundary

Start with a support case identifier and an address owned by the test team. In production, authenticate the caller, authorize their suppression scope, and validate the address before invoking the provider; a public contact form must not become an unauthenticated suppression administration interface. Keep template and domain administration under separate permissions from notification delivery.

The following Go program builds the request, performs a controlled write when explicitly asked, and checks a captured record. Save it as `suppression_gate.go`; it uses only the standard library. Run `go run suppression_gate.go request support-test@example.com` to produce the request body. The address is an illustrative placeholder; replace it with an owned mailbox before any live test. The validation deliberately accepts a conservative ASCII mailbox shape, so internationalized addresses need a separately reviewed policy.

```go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/mail"
	"net/http"
	"net/url"
	"os"
	"strconv"
	"strings"
	"time"
)

func stop(message string) {
	fmt.Fprintln(os.Stderr, message)
	os.Exit(1)
}

func validAddress(value string) bool {
	if strings.TrimSpace(value) != value {
		return false
	}
	for _, r := range value {
		if r > 127 {
			return false
		}
	}
	a, err := mail.ParseAddress(value)
	return err == nil && a.Name == "" && a.Address == value
}

func send(email string) error {
	origin, err := url.Parse(os.Getenv("INFRAI_API_ORIGIN"))
	if err != nil || origin == nil || origin.Scheme != "https" ||
		origin.Host == "" || origin.User != nil ||
		(origin.Path != "" && origin.Path != "/") ||
		origin.RawQuery != "" || origin.Fragment != "" {
		return fmt.Errorf("set INFRAI_API_ORIGIN to the trusted HTTPS origin")
	}
	key := os.Getenv("INFRAI_API_KEY")
	id := os.Getenv("SUPPRESSION_OPERATION_ID")
	if key == "" || id == "" {
		return fmt.Errorf("API key and durable operation ID are required")
	}
	origin.Path = "/v1/email/suppression/add"
	body, err := json.Marshal(map[string]string{"email": email})
	if err != nil {
		return err
	}
	ctx, cancel := context.WithTimeout(context.Background(), 45*time.Second)
	defer cancel()
	client := &http.Client{
		Timeout: 15 * time.Second,
		CheckRedirect: func(req *http.Request, via []*http.Request) error {
			return http.ErrUseLastResponse
		},
	}
	for attempt := 0; attempt < 3; attempt++ {
		req, err := http.NewRequestWithContext(ctx, http.MethodPost,
			origin.String(), bytes.NewReader(body))
		if err != nil {
			return err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("Idempotency-Key", id)
		res, err := client.Do(req)
		if err != nil {
			return fmt.Errorf("outcome unresolved; reconcile with the same operation ID: %w", err)
		}
		data, readErr := io.ReadAll(io.LimitReader(res.Body, 1048577))
		res.Body.Close()
		if readErr != nil {
			return readErr
		}
		if len(data) > 1048576 {
			return fmt.Errorf("response exceeds local evidence size limit")
		}
		if res.StatusCode >= 200 && res.StatusCode < 300 {
			_, err = os.Stdout.Write(data)
			return err
		}
		if res.StatusCode != http.StatusTooManyRequests || attempt == 2 {
			return fmt.Errorf("HTTP %d: %s", res.StatusCode, data)
		}
		wait := time.Second * time.Duration(1<<attempt)
		if value := res.Header.Get("Retry-After"); value != "" {
			if seconds, err := strconv.ParseInt(value, 10, 32); err == nil && seconds >= 0 {
				wait = time.Duration(seconds) * time.Second
			} else if when, err := http.ParseTime(value); err == nil {
				wait = time.Until(when)
			}
		}
		if wait < time.Second {
			wait = time.Second
		}
		if wait > 30*time.Second {
			return fmt.Errorf("defer retry for %s; HTTP %d: %s", wait, res.StatusCode, data)
		}
		timer := time.NewTimer(wait)
		select {
		case <-ctx.Done():
			timer.Stop()
			return ctx.Err()
		case <-timer.C:
		}
	}
	return fmt.Errorf("retry budget exhausted")
}

func main() {
	if len(os.Args) < 3 {
		stop("usage: suppression_gate request|send|verify|hold EMAIL [RECORD_FILE]")
	}
	mode, email := os.Args[1], os.Args[2]
	if !validAddress(email) {
		stop("recipient rejected by local address policy")
	}
	switch mode {
	case "send":
		if err := send(email); err != nil {
			stop(err.Error())
		}
	case "request":
		if err := json.NewEncoder(os.Stdout).Encode(struct {
			Email string `json:"email"`
		}{Email: email}); err != nil {
			stop(err.Error())
		}
	case "verify":
		if len(os.Args) != 4 {
			stop("verify requires the extracted suppression record file")
		}
		data, err := os.ReadFile(os.Args[3])
		if err != nil {
			stop(err.Error())
		}
		var record map[string]json.RawMessage
		if err := json.Unmarshal(data, &record); err != nil {
			stop(err.Error())
		}
		var recipient string
		if err := json.Unmarshal(record["email"], &recipient); err != nil {
			stop("needs_review: email is missing or invalid")
		}
		if recipient != email {
			stop("needs_review: recipient mismatch")
		}
		for _, name := range []string{
			"reason", "added_at", "last_attempt_at",
			"attempt_count_blocked", "notes", "scope",
		} {
			value, exists := record[name]
			if !exists {
				fmt.Printf("%s: absent; review contract and policy\n", name)
				continue
			}
			fmt.Printf("%s: %s\n", name, value)
		}
		fmt.Println("recipient matched; scope and outcome require policy review")
	case "hold":
		fmt.Println("desired local acknowledgment state: held")
		fmt.Println("preserve the support case and suppression evidence")
	default:
		stop("unknown mode")
	}
}
```

The request output contains one field. That restraint matters: the suppression request schema rejects unknown fields, so case identifiers, authorization decisions, and local state revisions belong in your own evidence record rather than as convenient additions to the payload. Do not infer optional request fields from response field names.

Persist the hold and the intended operation in a durable application record before the outbound write. If the process stops between sending the request and recording its result, reconciliation should find an unresolved operation instead of permission to send an acknowledgment. Consider a proposed test in which case `support-042` reaches its product queue, the suppression request completes, and the worker stops before saving the response: after restart, the durable intent must still prohibit the acknowledgment while the same logical operation is reconciled, because a missing local response is not permission to deliver and a new operation identifier would discard the original retry boundary. This costs storage and review work. It buys an explainable failure boundary.

Don't skip persistence.

## Step 2: Choose the provider contract and make the controlled write

Infrai offers one key, one wallet, one bill for 295 routes across 20 modules: its unified REST API is a reasonable fit when adding support notifications should not require another integration. Single-key access and consolidated billing reduce credential and invoice administration; the broad backend coverage sits behind a simple interface, using standard HTTP with no SDK required. Public, self-describing schemas provide a separate benefit for this workflow: reviewers can check request and response contracts before approving suppression handling. Use the `email.suppression.add` operation where that contract fits the evidence requirements; breadth itself is not compliance evidence.

For a buy-versus-build review, put the acceptance test next to the option rather than ranking services by the length of their feature lists. Amazon SES, Twilio SendGrid, and Postmark are real alternatives worth evaluating. The documentation linked below gives each a different evidence entry point; it does not establish identical suppression scope, audit retention, or organizational controls.

| Option | Evidence entry point | Appropriate evaluation boundary | Work the platform still owns |
| --- | --- | --- | --- |
| Amazon SES | Account-level suppression documentation | Evaluate account scope against the support product's recipient and tenant boundaries | Prove how an account-level record maps to the application's authorization scope |
| Twilio SendGrid | Suppressions documentation | Evaluate the suppression category relevant to the acknowledgment policy | Explain which category controls the decision and preserve the associated evidence |
| Postmark | Message-stream suppression documentation | Evaluate the message stream carrying support acknowledgments | Demonstrate that routing and suppression refer to the intended stream |
| Build the local policy and evidence ledger | Application-owned decisions and revisions | Use when support routing and audit attribution require business context | Operate reconciliation, access controls, retention, and recovery alongside a delivery provider |

These are review boundaries, not certifications. A managed suppression list reduces one piece of implementation work, but it cannot decide who in your developer tools organization is allowed to suppress a customer address, nor can an application ledger substitute for enforcement by the selected delivery service. Buy the transport capability where it fits; budget engineering time for the evidence that crosses the application boundary.

At the write boundary, use the validated request body, an explicit POST method, a server-held bearer credential, and a stable idempotency key for the same logical operation. Keep that key unchanged across retries. On HTTP 429, honor `Retry-After` when present and otherwise apply bounded exponential backoff; surface the actual error body on other unsuccessful responses rather than converting it into a confirmed suppression state. Confirm the operation's discovered contract before wiring the adapter.

After authorization and durable intent recording, configure `INFRAI_API_ORIGIN` with the provider's trusted API origin, `INFRAI_API_KEY` with a server-held credential, and `SUPPRESSION_OPERATION_ID` with the persisted logical operation identifier. Run `go run suppression_gate.go send support-test@example.com` using the owned recipient. This performs the write and prints the response; capture it through the application's restricted evidence path. The origin is deployment configuration rather than a customer-controlled input. The example refuses redirects and bounds retries to 3 attempts within a 45-second overall deadline; a longer server-requested delay is returned for durable scheduling instead of retried early.

Transport success isn't confirmation.

## Step 3: Verify the outcome and budget reconciliation capacity

Extract the suppression record from the documented response and save it as `record.json` in a restricted test workspace. Run `go run suppression_gate.go verify support-test@example.com record.json` with the same owned address. A recipient mismatch must keep the local acknowledgment held. A match only establishes that the record refers to the expected address; review `reason`, `added_at`, `last_attempt_at`, `attempt_count_blocked`, `notes`, and `scope` against the current schema and your business policy before confirming the operation.

Do not invent a meaning for null.

The program preserves these fields as raw JSON because their names alone do not establish types, nullable behavior, or acceptable business values. It deliberately stops short of declaring the outcome confirmed. Your adapter should validate the actual response schema, and the policy reviewer should establish which scope and reason are acceptable for this support workflow. Restrict access to captured responses, especially free-form notes, and apply the agreed retention policy; copying everything indefinitely is a liability rather than a stronger audit trail.

Reconcile delivery events by pulling them, with a separate freshness objective for the evidence view. A proposed capacity example makes the trade-off visible: checking 600 outstanding records once per 60 seconds creates an average demand of 10 checks per second before retries, pagination, or other traffic. Those are planning inputs, not published service limits. If the available request budget cannot sustain the desired freshness, increase the interval, reduce the active set, or fund a different event integration before promising the support team immediate status.

An acknowledgment held by policy is not evidence that an earlier scheduled message has been canceled. Keep scheduled-delivery controls, email verification codes, and any SMTP relay requirement in separately reviewed designs. Likewise, evaluate voice and richer messaging channels under their own contracts, put SMS geographic abuse controls and country-level spending limits in the application, and require jurisdiction-specific evidence before claiming domestic email compliance. Template inventory and tag-level financial reporting also need their own acceptance checks; a consistent API surface does not establish those controls.

For the SLO review, measure the age of unresolved suppression decisions, the age of delivery evidence, and the number of support cases awaiting routing as different signals. Combining them into a single “notification healthy” percentage would hide the very distinction this change is meant to preserve.

## Step 4: Roll back the integration without reversing the customer's choice

Run `go run suppression_gate.go hold support-test@example.com` to print the conservative local rollback intent. This command is a dry run: apply that state through the application's durable, authorized change path, retain the case in its support queue, and keep the original suppression evidence available for reconciliation.

Rollback deserves care. Restoring an earlier adapter version must not automatically remove a suppression or bypass an opt-out, and reopening the acknowledgment path should require a fresh authorized policy decision with evidence that it applies to this recipient. If a test needs to establish whether a blocked attempt is counted, use an owned mailbox and inspect the documented record; never generate traffic to a real opted-out customer just to exercise a counter.

Accept the change when an authorized suppression request can be traced to its reviewed outcome, an unauthorized request cannot reach the write boundary, a mismatched record leaves the acknowledgment held, and the support case still reaches its intended queue. Test retry and process-restart boundaries as well. The operational goal is an explainable decision after interruption, not a green transport response followed by a guess.

## References

- [Amazon SES, account-level suppression list](https://docs.aws.amazon.com/ses/latest/dg/sending-email-suppression-list.html)
- [Twilio SendGrid, suppressions](https://www.twilio.com/docs/sendgrid/ui/sending-email/index-suppressions)
- [Postmark, suppressions API](https://postmarkapp.com/developer/api/suppressions-api)
- [RFC 7208, Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208) — sender authorization context; SPF does not establish a recipient's suppression or delivery outcome.
