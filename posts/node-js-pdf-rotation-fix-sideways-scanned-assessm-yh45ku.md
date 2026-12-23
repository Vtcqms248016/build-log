# Node.js PDF Rotation: Fix Sideways Scanned Assessments With Signature Audit Trails

To fix sideways scanned pages before OCR, have the API retain the school's original PDF and rotate a separate processing copy. Start with an explicit page rotation plan. Add automatic orientation detection only when the manual review workload justifies it.

TL;DR: Put a rotation step before OCR, but keep the original signed record outside that transformation path. Bind the searchable derivative to its source through an audit record that captures page mapping, applied turns, and signature verification results. A readable page and a valid signature answer different questions.

The useful design question is what the school can prove after a student record becomes searchable. A sideways page invites a quick visual fix; a signed source demands a clear account of which artifact was verified and which artifact was changed. PDF defines page rotation and digital signature mechanisms [1]. The application still needs to decide how those mechanisms fit its evidence trail.

## Keep the source and the search copy connected

Use one plain data flow: receive the scan, retain the original bytes, assess signatures on that original, record the orientation decision for each page, create a corrected derivative, and send that derivative to OCR. Publish the resulting text only with a reference back to the original and the processing record. For this design, an OCR result is a search aid; the retained upload is the source record.

Keep both artifacts.

Consider an illustrative assessment packet with 3 pages: the cover is upright, the second page needs a clockwise quarter turn, and the last page needs a half turn. Those are example inputs, not detection results. A single document-wide rotation cannot express that plan. Page-level decisions also make it possible to explain why a search hit on the second page points to a corrected image rather than the exact view originally uploaded.

The signature decision comes first.

A verifier should report what it checked, including the signed revision and any later changes it evaluated. Do not reduce that report to a boolean attached to every descendant file. PDF signatures concern signed byte ranges, and later revisions require their own interpretation under the signature and modification rules [1]. Creating a useful search copy does not establish that the copy carries the original's signature assurance.

## How should an API fix sideways scanned pages before OCR?

Accept a source reference and a page plan, then return a job reference. The worker should resolve that source from controlled storage. Keep OCR and PDF-library details behind an adapter so the request contract describes the school's intent without binding it to a particular processor.

The following runnable TypeScript example validates a plan and constructs the worker input. It uses fixture references and an illustrative signature policy. It deliberately stops at the adapter boundary: it does not rotate PDF bytes, verify a signature, or perform OCR. Those operations need implementations that can be tested against actual documents. Run it in a TypeScript execution environment; no external package imports are needed.

```ts
type Turn = 0 | 90 | 180 | 270;
type SignatureState = "unsigned" | "verified" | "review";

type Source = {
  artifactId: string;
  pageCount: number;
  signatureState: SignatureState;
  verificationReportId: string;
};

type PageDecision = {
  page: number;
  clockwiseDegrees: Turn;
  decisionId: string;
};

type SearchJob = {
  sourceArtifactId: string;
  verificationReportId: string;
  outputRole: "search-derivative";
  rotationMode: "relative-clockwise";
  pages: PageDecision[];
};

function makeSearchJob(
  source: Source,
  decisions: PageDecision[],
): SearchJob {
  if (source.signatureState === "review") {
    throw new Error("Resolve source signature review before processing");
  }
  if (!Number.isInteger(source.pageCount) || source.pageCount < 1) {
    throw new Error("Invalid source page count");
  }
  if (decisions.length !== source.pageCount) {
    throw new Error("Record a decision for every page");
  }

  const seen = new Set<number>();
  for (const decision of decisions) {
    const { page, clockwiseDegrees, decisionId } = decision;
    if (!Number.isInteger(page) || page < 1 || page > source.pageCount) {
      throw new Error("Page is outside the source");
    }
    if (seen.has(page) || ![0, 90, 180, 270].includes(clockwiseDegrees)) {
      throw new Error("Duplicate page or invalid rotation");
    }
    if (decisionId.trim().length === 0) {
      throw new Error("Missing orientation decision reference");
    }
    seen.add(page);
  }

  return {
    sourceArtifactId: source.artifactId,
    verificationReportId: source.verificationReportId,
    outputRole: "search-derivative",
    rotationMode: "relative-clockwise",
    pages: decisions.map((decision) => ({ ...decision })),
  };
}

const source: Source = {
  artifactId: "assessment-original-a",
  pageCount: 3,
  signatureState: "verified",
  verificationReportId: "signature-report-a",
};

console.log(makeSearchJob(source, [
  { page: 1, clockwiseDegrees: 0, decisionId: "review-page-1" },
  { page: 2, clockwiseDegrees: 90, decisionId: "review-page-2" },
  { page: 3, clockwiseDegrees: 180, decisionId: "review-page-3" },
]));
```

The explicit zero matters.

It distinguishes an upright page that someone assessed from a page the pipeline silently skipped. The report reference matters for a different reason: a status such as verified is only meaningful alongside the evidence and policy that produced it. In production, resolve those fields from trusted services rather than accepting a caller's claim that a signature passed.

For a small implementation, use one worker and a persisted job record. Introduce a queue when the application needs asynchronous processing or controlled concurrency. Neither choice changes the source-to-derivative relationship.

## Make rotation semantics part of the evidence

A request for 90 degrees is ambiguous unless the contract says whether it is an absolute page rotation or an additional turn relative to the current rendered view. This example chooses the latter. The adapter must account for the existing page rotation when translating that instruction into PDF operations. PDF page rotation is expressed in multiples of 90 degrees [1]; correcting a slight skew is a separate operation with a different effect on the page image.

There is a concrete trap here. A preview can look upright after a page rotation change, while an OCR path that extracts an embedded image without applying the page's viewing transformation can still process sideways pixels. Define what crosses the OCR boundary: rendered upright page images, or PDF pages processed by an engine whose handling of page rotation has been verified. Test that boundary with the actual adapter. A successful preview alone does not demonstrate correct OCR input. For searchable assessment records, start by rendering the corrected derivative for OCR. The trade-off is extra rendering work and a resolution choice: this approach cannot preserve every property of the source in the OCR image. If the workflow needs to inspect embedded objects or validate the original signature, use the retained original instead. If direct PDF ingestion is needed later, require it to pass the same orientation fixtures before changing the processing path. Don't assume the two paths are equivalent.

Rendering has limits.

Preserve page order as well as orientation. An audit entry should connect each output page to its source page, record the relative turn, name the transformation implementation and version, and identify the resulting artifact. Store the OCR output reference beside that entry. These are proposed application fields, not requirements imposed by the PDF standard. Their purpose is practical: someone investigating a disputed search result should be able to recover the source, the decision, and the exact derivative that OCR saw.

## Spend processing work where it changes the result

Avoid rerunning OCR just because a user reopens a record. Reuse a completed derivative only when its source, page plan, processing configuration, and implementation version match the requested job. Treat that combination as an application-level identity for the work. A retry should recover the same completed result or resume an incomplete job, with a distinct attempt record when processing actually runs again.

This is where the token budget belongs.

If the design uses a model to infer orientation, run that step only for pages that need a decision, retain its output, and reserve review for ambiguous cases. An explicit rotation control may be enough for the first release. Its limitation is manual review effort; it's not suitable for unattended publication without an orientation decision source. Automatic detection earns its complexity when the application can measure the review work it removes without accepting incorrectly oriented records into search.

Measure the stages separately: time waiting for a worker, time rendering, time in OCR, and time awaiting review. Count pages and repeated attempts too. A total request duration cannot explain whether the next improvement should be concurrency control, a smaller rendered image, or fewer unnecessary OCR runs. No performance target follows from the PDF specification; choose one against representative school documents and record the test conditions.

Keep document text out of routine job logs. Operational identifiers, page numbers, processing states, and report references are enough for the first diagnostic view. Give reviewers access to the retained artifacts through the application's access controls when an investigation needs their contents.

## Release against the record you need to defend

Before release, exercise the complete path with an upright packet, mixed page orientations, an already rotated page, and an upside-down page. Include signature cases whose expected verification outcomes are known. Check the rendered OCR input and the extracted text, then confirm that a search hit still leads to the correct source page. A fixture should fail if the pipeline applies a turn twice or assigns another page's text to the result.

Also interrupt a job between derivative creation and OCR completion. The retry must keep the original intact, recover the intended derivative, and leave an intelligible attempt history. Hold records needing signature review out of automatic publication under the policy illustrated above. That policy is conservative; the school should define who can resolve the hold and what evidence they must retain.

Ship the explicit page plan first.

Expand automation after the audit record can explain each transformation and the tests can distinguish a readable derivative from a verified source. The release criterion is a searchable assessment record whose provenance remains inspectable from upload through OCR.

## References

[1] ISO 32000-2, Portable Document Format. Primary reference for PDF page rotation, digital signatures, and document revision mechanisms. The processing contract, review policy, and audit fields in this article are proposed application design choices.

## Further reading

- https://www.iso.org/standard/75839.html
