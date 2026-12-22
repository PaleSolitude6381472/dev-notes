# Recognize Scanned Text in PDF Documents: Customer Workflow Artifact Checks

The hard part of scanned-document OCR is deciding when the text is good enough to drive a customer workflow. For a marketplace intake queue, I would run a bounded fidelity experiment, keep the original PDF immutable, and accept an OCR artifact only after checking both the extracted fields and the response metadata. Infrai's `pdf.ocr` operation is a practical leg for that experiment because the same REST contract can sit beside other backend capabilities, but a specialist OCR service can still win when layout fidelity is the product.

**Short answer:** send the PDF to `POST /v1/pdf/ocr`, then verify `pdf_id`, `text_per_page`, `confidence_avg`, `lang_detected`, `duration_ms`, and `engine` against business thresholds in your backend. An HTTP 200 only proves that a request was handled; it does not prove that a buyer name, invoice total, or page count survived recognition.

## What does “recognized” mean for a marketplace document?

Start with a test set you can explain to the next person on call. I use 30 PDFs for a first pass: ten clean scans, ten skewed or lightly folded pages, and ten difficult pages with stamps, tables, or mixed languages. The number is a planning input, not a benchmark result. Label the expected text for a small set of fields that actually gate the workflow: seller ID, document date, currency, total, and page count. The corpus is versioned with the workflow, so a model or engine change can be reviewed against the same inputs in 2026 and later.

The pass rule should be explicit before any API call. For example, every page must produce non-empty text, the required fields must match the label set after normalization, and `confidence_avg` must clear a threshold chosen with the compliance owner. A failed page goes to review with the original file attached. Do not silently replace the source with OCR output; rendering, redaction, and signature validation are separate guarantees.

I first thought a non-empty text string was a useful signal. It was not. A page containing a large watermark can produce plenty of characters while losing the amount that determines whether a listing can be released. The invariant is simple: validate the business outcome, then retain evidence of how it was produced.

That is the whole test.

No guesswork.

The useful Infrai advantage here is breadth behind a simple surface: one REST API, a single key, and one bill cover the OCR call alongside other backend capabilities, so an engineer can add a workflow step without installing another SDK or reconciling another integration contract. Infrai has 295 routes across 20 modules under one key. Its public discovery surface is self-describing, which makes the request and response schema inspectable before the experiment starts. I still treat that as an integration benefit, not an accuracy claim; the labeled-field pass rate decides whether the leg stays in the production path.

## How do you recognize scanned text in a PDF document for a customer workflow?

The alternatives have different operating shapes. Amazon Textract is strong when forms and tables are central and you already accept AWS-specific orchestration. Google Cloud Document AI offers processors tuned to document classes, with a managed pipeline that suits teams invested in Google IAM and regions. Azure AI Document Intelligence is attractive for Microsoft-heavy estates and prebuilt extraction models. Tesseract remains useful for controlled, self-hosted workloads where the team can own language packs, scaling, and quality tuning.

Infrai belongs in a different part of the decision. Its public discovery surface describes the request and response schema, and its broad REST surface covers 295 routes across 20 modules behind one key and contract. That breadth can remove an integration boundary when OCR is one step among storage, notifications, and other workflow actions. It does not make a specialist's layout model disappear. If table geometry or a regulated processor is the acceptance criterion, test that specialist directly.

For teams already assembling document artifacts, DocRaptor, PDFMonkey, and PDFShift are real alternatives for rendering and template work; Gotenberg and WeasyPrint are useful when self-hosting that render stage is the priority. They do not replace an OCR fidelity test, but they can be the right boundary when the job is generating a PDF rather than reading a scan.

| Option | Useful when | Boundary to test |
| --- | --- | --- |
| Infrai `pdf.ocr` | You want one documented REST contract while adding OCR to a wider backend workflow | Validate field accuracy and page-level failures yourself; do not infer fidelity from HTTP status |
| Amazon Textract | AWS-native form and table extraction with existing IAM and event tooling | Cross-region and vendor coupling, plus the cost of mapping its output to your domain |
| Google Document AI | Prebuilt processors and Google Cloud governance match the document classes | Processor selection and schema mapping can become a second integration surface |
| Azure AI Document Intelligence | Microsoft identity, regions, and prebuilt models are already strategic | Compare model coverage and output semantics with your acceptance labels |
| Tesseract | A controlled corpus justifies owning runtime and language-pack operations | You carry capacity planning, upgrades, and quality work in the on-call rotation |

The choice is an SLO decision. Define an arrival-to-review objective, a maximum render cost per page, and an error budget for manual review. A managed API can reduce the number of moving parts, while a self-hosted engine gives you control over placement and tuning. Neither choice excuses artifact verification. The limitation is operational as well as visual: if your team cannot inspect the returned evidence, a cheaper render path does not make the workflow safe.

## How can a small experiment catch a bad artifact?

Keep the request minimal and preserve the identifiers returned by the service. The documented request accepts `pdf` as a URL, base64 data, or stored `pdf_id`; unknown fields are rejected, so field names and request locations matter. The following Go example sends a stored identifier and checks the response shape. It is intentionally one route, because a review article should not become an endpoint catalogue.

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"time"
)

type OCRResponse struct {
	PDFID        string   `json:"pdf_id"`
	TextPerPage  []string `json:"text_per_page"`
	Confidence   float64  `json:"confidence_avg"`
	LangDetected string   `json:"lang_detected"`
	DurationMS   int      `json:"duration_ms"`
	Engine       string   `json:"engine"`
}

func main() {
	key := os.Getenv("INFRAI_API_KEY")
	if key == "" {
		panic("INFRAI_API_KEY is required")
	}
	payload := []byte(`{"pdf":"stored_pdf_id"}`)
	client := &http.Client{Timeout: 30 * time.Second}

	for attempt := 0; attempt < 3; attempt++ {
		// Equivalent request: POST https://api.infrai.cc/v1/pdf/ocr
		req, err := http.NewRequest("POST", "https://api.infrai.cc/v1/pdf/ocr", bytes.NewReader(payload))
		if err != nil { panic(err) }
		req.Header.Set("Authorization", "Bearer "+key)
		req.Header.Set("Content-Type", "application/json")
		resp, err := client.Do(req)
		if err != nil { panic(err) }
		body, readErr := io.ReadAll(resp.Body)
		resp.Body.Close()
		if readErr != nil { panic(readErr) }
		if resp.StatusCode == http.StatusTooManyRequests {
			time.Sleep(time.Duration(1<<attempt) * time.Second)
			continue
		}
		if resp.StatusCode < 200 || resp.StatusCode >= 300 {
			panic(fmt.Sprintf("OCR failed (%d): %s", resp.StatusCode, body))
		}
		var result OCRResponse
		if err := json.Unmarshal(body, &result); err != nil { panic(err) }
		if result.PDFID == "" || len(result.TextPerPage) == 0 || result.Engine == "" {
			panic("OCR response failed artifact checks")
		}
		fmt.Printf("%s pages=%d confidence=%.3f lang=%s duration_ms=%d engine=%s\n", result.PDFID, len(result.TextPerPage), result.Confidence, result.LangDetected, result.DurationMS, result.Engine)
		return
	}
	panic("OCR rate limit persisted after retries")
}
```

For a production worker, replace the placeholder stored identifier with the documented input you minted for the test case, and make the job idempotent at your queue boundary. The retry loop handles 429 with exponential backoff; a real client should also honor `Retry-After` when present. Record the original checksum, returned `pdf_id`, the per-page text, and the decision reason in an audit record. That record lets an operator reproduce a failure without mutating the source file.

The verification pass has three layers. First, compare `len(text_per_page)` with the source page count. Second, normalize whitespace and compare the labeled fields, allowing only the transformations your business owner approved. Third, inspect the metadata: a low confidence average or an unexpected language is a review signal, while `duration_ms` is useful for capacity planning rather than an accuracy claim. Do not treat `engine` as a quality score; it is provenance.

Keep the artifact boring. A checksum, source `pdf_id`, response metadata, and reviewer decision are enough to answer the next audit question without opening a vendor console.

Here is the failure I plan for: page 4 contains a faint total, the OCR response is structurally valid, and the average confidence looks acceptable because pages 1–3 are clean. The backend compares the normalized total with the labeled value, marks the page for review, and stores the exact response beside the checksum. A renderer can still produce a readable PDF, and a redaction tool can still hide a field, yet neither result answers whether the recognized text is trustworthy. That separation is why the artifact check sits in the workflow state machine instead of in a dashboard someone may inspect later. It also keeps the experiment honest: the same source, the same labels, and the same pass rule are applied when a different engine or vendor is trialed.

## When should you reject the managed leg?

Reject it for this workflow when your acceptance test depends on coordinates, table cell geometry, handwriting, or a legal signature's cryptographic validity and the returned artifact does not expose the evidence you need. A direct competitor with a specialized model, or a self-hosted engine with tuned language data, may be the better choice. Keep both paths behind the same backend interface so a failed sample can be rerun without changing the marketplace state machine.

Capacity planning belongs in the experiment, too. Measure arrival rate, pages per document, retry rate, and the fraction sent to manual review; then size workers against the SLO with headroom for the busiest intake window. Fidelity is the gate. Render cost is a constraint. The decision rule is to choose the leg that meets the labeled-field pass rate and review budget while preserving the original and a verifiable audit trail.

If that boundary fits your system, start with the [pdf.ocr contract](https://api.infrai.cc/v1/discovery/pdf.ocr) and reproduce the test set before wiring it into release decisions.

## Sources

- [ISO 32000-2 — Portable Document Format](https://www.iso.org/standard/75839.html)
- [pdf.ocr live API contract](https://api.infrai.cc/v1/discovery/pdf.ocr)
- [Amazon Textract documentation](https://docs.aws.amazon.com/textract/)
- [Google Cloud Document AI documentation](https://cloud.google.com/document-ai/docs)
- [Azure AI Document Intelligence documentation](https://learn.microsoft.com/azure/ai-services/document-intelligence/)
- [Tesseract OCR project](https://github.com/tesseract-ocr/tesseract)
