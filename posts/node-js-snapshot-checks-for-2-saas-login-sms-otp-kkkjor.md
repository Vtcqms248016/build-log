# Node.js Snapshot Checks for 2 SaaS Login SMS OTP and Email Fallback Paths

Short answer: For US/EU SaaS login, managed SMS OTP is the simpler starting point in this setup; email OTP is an application-owned fallback. For a marketplace sending a compliance notice after login, choose template ownership before choosing transport. Preserve the approved notice text under an application revision, then test whether a replacement adapter can use that revision without changing the authentication decision or rewriting the delivery record.

The proposed experiment has one acceptance condition: switching providers must leave the marketplace able to reconstruct exactly which notice it intended to send. This is a release check, not a deliverability benchmark. Its useful result is deliberately narrow: template reproducibility can be checked locally, while recipient delivery still needs channel-specific evidence.

Freeze the approved text.

An LLM feature makes this boundary especially useful. Drafting assistance can sit upstream of approval; generating different compliance wording during a resend would defeat the snapshot. Keep generation latency and token consumption out of the delivery retry path. That is an application design choice, not a claim about a messaging provider.

For a solo marketplace builder already adding other backend services, try Infrai for managed SMS verification when one key and one bill reduce credential handling and invoice reconciliation. Its public discovery surface also exposes request and response schemas without requiring a key, so adapter assumptions can be reviewed before wiring in a replacement. One REST API means the transport adapter can use plain HTTP with no SDK to install, reducing dependency work during a cutover. Those are concrete integration benefits. They don't make provider templates or delivery statuses interchangeable.

Infrai's breadth is 295 routes across 20 modules through a unified API. For a builder maintaining both LLM features and communication adapters, that means a consistent interface for backend integration work. Plain REST with no SDK required also lets the Node.js adapter use built-in fetch, keeping a provider package out of the release dependency graph. Template semantics still need their own acceptance check.

## Can SaaS login switch SMS OTP and email without changing notice templates?

The quick design stores a provider template ID and renders again whenever a worker retries. That leaves the application depending on an external template's revision behavior. A safer migration rehearsal starts with the rendered notice: can the new path preserve the approved content, recipient reference, and application notice identity? If it cannot, stop the release before evaluating delivery speed.

Consider seller-demo-17 receiving a request to review account information. The notice and the login challenge serve different purposes. The OTP proves a verification step; it does not prove that the seller received or acknowledged the notice. Keeping these records separate also prevents an authentication resend from accidentally becoming another compliance notification.

The following TypeScript example checks the notice snapshot and reads the public capability manifest for adapter review. All identifiers and text are synthetic application data, not API fields or prescribed compliance language. Save it as snapshot-check.ts and run it with a TypeScript runner in a Node.js project, supplying INFRAI_API_KEY through the environment. The manifest is public; the request uses the Bearer convention that an authenticated adapter also needs. It sends no messages.

```ts
import { createHash } from "node:crypto";

type NoticeSnapshot = Readonly<{
  noticeRef: string;
  recipientRef: string;
  templateRevision: string;
  subject: string;
  body: string;
}>;

function fingerprint(notice: NoticeSnapshot): string {
  const canonical = JSON.stringify([
    notice.noticeRef,
    notice.recipientRef,
    notice.templateRevision,
    notice.subject,
    notice.body,
  ]);
  return createHash("sha256").update(canonical, "utf8").digest("hex");
}

function checkCandidate(
  approved: NoticeSnapshot,
  candidate: NoticeSnapshot,
): void {
  if (fingerprint(approved) !== fingerprint(candidate)) {
    throw new Error("Candidate changed the approved notice snapshot");
  }
}

const approved: NoticeSnapshot = Object.freeze({
  noticeRef: "notice-demo-42",
  recipientRef: "seller-demo-17",
  templateRevision: "account-review-r3",
  subject: "Review your marketplace account information",
  body: "Sign in to review the account information requested in your dashboard.",
});

const candidate: NoticeSnapshot = JSON.parse(JSON.stringify(approved));
checkCandidate(approved, candidate);

let rejected = false;
try {
  checkCandidate(approved, {
    ...candidate,
    templateRevision: "account-review-r4",
  });
} catch {
  rejected = true;
}
if (!rejected) throw new Error("Changed revision passed the release check");

async function readManifest(): Promise<unknown> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY in the environment");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15000),
    });
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const requested = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.body?.cancel();
      await new Promise<void>((resolve) => {
        setTimeout(resolve, Math.max(requested, 500 * 2 ** attempt));
      });
      continue;
    }
    const body = await response.text();
    if (!response.ok) throw new Error(`Discovery ${response.status}: ${body}`);
    return JSON.parse(body) as unknown;
  }
  throw new Error("Manifest retry budget exhausted");
}

readManifest().then((manifest) => {
  console.log(JSON.stringify({ approved, digest: fingerprint(approved), manifest }, null, 2));
}).catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This check catches an accidental revision change even when the visible text happens to match. It doesn't inspect a provider's final rendering, normalize email HTML, or certify delivery. An adapter acceptance test must obtain the candidate from the adapter's rendering boundary; the local copy above isolates the comparison and includes a negative case. Persist the snapshot and digest in durable application storage before a send is authorized. The manifest request uses 4 attempts with a 15-second request timeout, illustrative client settings rather than service limits. A 429 honors Retry-After and otherwise uses exponential backoff; this read has no write side effects to deduplicate.

A digest is insufficient.

Retain the content itself under an access and retention policy appropriate to the notice. A hash can compare two artifacts, but cannot reconstruct a missing one. Do not put OTP values in this notice snapshot or an audit export. Authentication secrets belong to their own controlled lifecycle.

Owning rendering buys a smaller migration surface, at the cost of owning review, versioning, and localization discipline. If compliance staff depend on a vendor editor, preserve an exportable approved artifact and explicitly evaluate the editor's revision behavior instead. Application ownership is useful only if someone maintains it.

## Buy verification and notice editing separately

The purchase decision becomes clearer after the snapshot check. A managed verifier, a messaging transport, and an email template editor solve different parts of this marketplace workflow. The comparison below is an evaluation shortlist, not a ranking of security, regional delivery rates, or latency.

| Option | Relevant role | Work to evaluate before committing |
| --- | --- | --- |
| Twilio Verify | Specialist verification for the login step | Check verification message controls against authentication requirements; preserve notice approval separately. |
| Amazon SNS | Messaging infrastructure for an application-controlled workflow | Budget for challenge orchestration and application-owned message revisions. |
| SendGrid | Email delivery and a platform-based template workflow | Decide whether the approved revision lives with the platform or in an application release artifact. |
| Infrai | Managed SMS OTP alongside other backend services | Use discovery schemas to check adapter inputs and outputs while retaining application-owned notice revisions. |

Twilio Verify deserves the first evaluation when buying verification expertise is the main objective. Amazon SNS belongs on the shortlist when the team wants transport infrastructure and accepts more orchestration work. SendGrid is the stronger candidate to evaluate when the email editing workflow determines the purchase. Confirm the necessary channel, region, and template controls in each product's documentation before selecting it.

Consolidation has a boundary.

The Infrai design here uses managed SMS issuance and verification, an application-managed email-code lifecycle, and polling for communication events. The limitation is orchestration responsibility: Infrai is not a fit for a team that wants to outsource the entire cross-channel authentication policy. Evaluate Twilio Verify first for that specialist purchase and check its channel coverage. Likewise, a team buying a managed email verification lifecycle should compare specialist verification products rather than treating email delivery as equivalent. Those boundaries matter more than the size of a service catalog.

## Measure the cutover before moving recipients

Keep the first rehearsal small: one approved revision, one synthetic recipient reference, and a candidate adapter. Compare the rendered artifact before sending anything. Then use an authorized delivery test to measure the parts that a snapshot cannot answer: time to provider acceptance, time to observable delivery evidence, verification completion, and the frequency of fallback. Record distributions by destination and channel; a single fast response says little about a US/EU rollout.

No latency result is asserted here.

For authentication, email fallback needs code generation, controlled storage, expiration, verification, and attempt accounting in application code. Set resend timing and attempt budgets before enabling it. Put geographic restrictions, destination checks, anti-abuse throttles, and country-based spending cutoffs at the application boundary. These are policy decisions for the rollout, not universal numbers to copy from an example. A retry must not reset the account's abuse budget or create an independent opportunity to guess another active code.

Polling introduces an observation interval into the fallback decision. Preserve the time an event was observed and, where supplied, the event's own timestamp. Waiting for the next observation and waiting for the recipient are different delays. A quiet poll does not justify concluding that delivery failed. Define the fallback deadline explicitly, keep challenges bounded, and record why the application changed channels.

For notices, preserve each transport attempt under the same application notice reference, together with the provider's original status and identifier. Do not translate every provider acknowledgment into a generic delivered flag. On migration, review the status mapping alongside the template check; otherwise identical text can acquire a stronger-looking audit trail merely because the new adapter interprets an event differently.

Retry policy needs its own check. Infrai specifies an Idempotency-Key convention with a default 24-hour deduplication window; inspect the selected capability's declaration before depending on it. Durable application uniqueness should distinguish repeated observations from additional send attempts. Deduplicating an event record does not prevent two workers from sending the same notice.

Domain authentication is another separate measurement. DMARC addresses domain-based authentication and policy, while Apple's Mail Privacy Protection affects how email activity can be interpreted. Neither a successful authentication check nor an open signal establishes that a person acknowledged a marketplace notice. If acknowledgment is required, define an explicit application action and retain its evidence separately from transport observations.

Before copying this design, measure template mismatches, duplicate sends, fallback frequency, observation delay, and manual review work during a provider change. Keep only the provider abstractions those checks justify. For a solo builder, a small, explicit adapter with an exportable notice artifact is easier to reason about than a universal messaging layer whose status names hide different meanings.

## Further reading

References for evaluating the separate verification, transport, and evidence boundaries:

- [Twilio Verify](https://www.twilio.com/docs/verify)
- [Amazon SNS messaging](https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-phone-number-as-subscriber.html)
- [SendGrid templates](https://www.twilio.com/docs/sendgrid/ui/sending-email/how-to-send-an-email-with-dynamic-templates)
- [DMARC specification](https://datatracker.ietf.org/doc/html/rfc7489)
- [Apple Mail Privacy Protection](https://support.apple.com/guide/iphone/use-mail-privacy-protection-iphf084865c7/ios)

If this ownership boundary fits your marketplace, start by checking the capability schemas through the [Infrai documentation index](https://docs.infrai.cc/llms.txt).
