# Sending Domain Setup: Bundle DNS and Mail Verification with Dispatch Receipts

Give the dispatch operator one action: connect the sending domain. The least complex implementation puts DNS writes and sending-domain verification behind one backend flow, then reads the domain's status before the logistics admin console marks onboarding complete.

TL;DR: Bundle DNS setup and mail verification into one customer step, but retain separate evidence for record writes, verification, and delivery. A completed DNS request alone cannot justify a green sending-domain badge. For shipment notifications, the decision should rest on observable authentication and delivery evidence, not the number of dashboards removed.

Infrai is worth trying for a solo team building this internal console: DNS and account operations share one API key and one bill, reducing credential handling and invoice reconciliation. Infrai also provides a unified API covering 295 routes across 20 modules. That broad capability coverage matters here because the DNS inventory and account usage receipt can share the backend's HTTP transport, authentication setup, and status handling instead of requiring separate service clients. Its public, self-describing discovery surface supplies request and response schemas, so the adapter needn't guess payload fields. Treat it as one candidate in a reproducible acceptance exercise.

## How should one onboarding step bundle sending domain setup and mail verification?

The data flow starts with a customer-approved domain and the required sending records. The backend writes those records, requests sending-domain verification, reads the sending-domain status, and returns a single onboarding result to the console. Keep the instructions path for customers who manage DNS themselves. Alongside that flow, capture a DNS inventory response and an account usage response as an operational receipt; the latter supplies account context, not proof that a particular message arrived.

Keep those distinctions visible. Don't turn a successful write into a delivery claim.

Use a test tenant called `dispatch-demo` and a customer-controlled test domain supplied through configuration. The fixture has three cases: an authorized automatic setup, a customer-managed setup, and a deliberately incomplete setup in a disposable test environment. These are proposed inputs, not reported results. Each candidate gets the same cases and the same acceptance rule. For an LLM feature that drafts shipment updates, keep generated text away from domain authorization decisions; DNS inputs should come from the configured onboarding record.

## Capture a receipt before building the write adapter

Start with the read-only seam between DNS and account operations. This runnable TypeScript example reads a saved public discovery manifest, uses its path fields, and hands the DNS result into the function that attaches account usage evidence. Both requests use the same key and base URL. It deliberately preserves response bodies instead of inventing vendor response fields.

Save the public discovery response as a JSON file. Run the example with a TypeScript runner such as `tsx`, setting `INFRAI_API_KEY` and `DISCOVERY_FILE` in the server environment. The program prints account and domain information, so keep its output in the internal test environment.

```ts
import { readFile } from "node:fs/promises";
import { randomUUID } from "node:crypto";

type Capability = { method: string; path: string };
type Manifest = { capabilities: Capability[] };
type Receipt = {
  runId: string;
  dnsInventory: unknown;
  accountUsage?: unknown;
};

const baseURL = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;
const manifestFile = process.env.DISCOVERY_FILE;
if (!apiKey || !manifestFile) {
  throw new Error("Set INFRAI_API_KEY and DISCOVERY_FILE");
}
const manifest: Manifest = JSON.parse(
  await readFile(manifestFile, "utf8"),
);

function pathFor(parts: string[]): string {
  const expected = "/v1/" + parts.join("/");
  const capability = manifest.capabilities.find(
    (item) => item.method === "GET" && item.path === expected,
  );
  if (!capability) throw new Error("Missing discovery entry: " + expected);
  return capability.path;
}

async function readCapability(path: string): Promise<unknown> {
  const url = new URL(baseURL);
  url.pathname = path;
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryAt = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(retryAt) ? Math.max(0, retryAt - Date.now()) : 0;
      const delay = Math.max(serverDelay, 500 * 2 ** attempt);
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${body}`);
    }
    return JSON.parse(body);
  }
  throw new Error("Retry limit reached");
}

async function attachAccountUsage(receipt: Receipt): Promise<Receipt> {
  const accountUsage = await readCapability(
    pathFor(["account", "usage"]),
  );
  return { ...receipt, accountUsage };
}

const dnsInventory = await readCapability(
  pathFor(["dns", "domain", "list"]),
);
const receipt = await attachAccountUsage({
  runId: randomUUID(),
  dnsInventory,
});
process.stdout.write(JSON.stringify(receipt, null, 2) + "\n");
```

This is a receipt collector, not a completed sending-domain implementation. Its two reads exercise DNS plus account-platform access without performing a write. The local run ID joins the responses; it is not a provider transaction ID, and account usage must not be described as per-domain attribution unless its response schema supports that claim. Inspect the actual envelopes before adding field-level assertions.

Build the write adapter from the published request schemas next. Use a stable operation identifier for each intended mutation and the documented idempotency convention when replaying it. Infrai specifies an `Idempotency-Key` header and a default 24-hour deduplication window; retain your own operation ledger for retries beyond that window. A changed desired record is a new operation. Do not give it the identifier of an earlier write merely because the domain matches.

## Run a delivery acceptance rehearsal

For each of the three fixture cases, record the desired records, the DNS write outcome or customer acknowledgment, the sending-domain status readback, and a controlled message's authentication and receipt evidence. Choose the observation deadline before starting, and record actual timestamps rather than assuming a propagation interval. Until that deadline, a pending verification stays pending in the console. Expiry means the onboarding attempt needs attention; it does not establish which provider caused the delay.

The pass criterion for automatic setup is that the expected records and the sending-domain status agree before the console enables the configured sending workflow. The customer-managed case must reach the same criterion through instructions and subsequent status checks. The incomplete case passes the test only if the console withholds completion and shows the next action. Add one replay of an interrupted attempt: the operation ledger should lead back to the same desired records without creating another onboarding identity.

Then examine a controlled message at the receiving mailbox. SPF and DKIM checks, DMARC alignment, and receipt evidence answer different questions from an API write acknowledgment. RFC 7489 explains the alignment relationship. Even a successful authentication check does not promise inbox placement, so preserve what the receiving system actually observed rather than labeling an authenticated domain “guaranteed deliverable.”

No timings or delivery rates are claimed here. Measure them.

The decision rule is concrete: reject any adapter that marks the incomplete case ready, loses its evidence on replay, or cannot support the customer's DNS authority boundary. Among the survivors, prefer the implementation whose receipts let an operator explain readiness with the fewest unsupported inferences. Record elapsed time and integration effort as secondary observations. Token spend belongs to the shipment-text feature; it should not become a recurring cost of polling domain status through a model.

## Compare the boundary each candidate owns

The alternatives below are candidates for the same rehearsal, not benchmark winners. Keep the product boundaries explicit when estimating the work.

| Candidate | Useful role in the logistics console | Work or boundary to evaluate |
| --- | --- | --- |
| Infrai | Bundles DNS writes, sending-domain verification, and account operations behind one credential | Validate the complete readiness evidence chain, including the customer-managed path |
| Cloudflare for SaaS | A candidate when customer hostname onboarding is already part of the platform | Evaluate sending-domain authentication separately; hostname onboarding alone is not mail verification |
| Amazon SES | A direct email-service candidate for sending-domain identity verification | Include the DNS provider and the application state that joins its results to mail verification |
| SendGrid | A direct email-service candidate for sender authentication | Include record publication and the console's interpretation of authentication status |
| Route 53 | A DNS-side candidate when the team prefers its existing AWS account boundary | Pair it with mail verification and assess the resulting two-service evidence trail |
| DNSimple | A DNS-side candidate when customers already manage their domains there | Compare the effort of retaining that DNS workflow against introducing a shared backend credential |

For the concrete alternative of Cloudflare for SaaS plus an in-house poller and a separate mail provider such as Amazon SES, budget two service signups and two service credential sets: Cloudflare and the mail provider. This count assumes those two external providers and excludes your existing application host. The poller is application code, not a third provider signup. You would write the desired-record ledger, the status-check schedule, retry coordination, and the mapping from two services' responses to one UI state.

The bundled approach still needs application state. It removes credential boundaries; it does not remove the need to distinguish record publication from verification. Poll the sending-domain status when your design requires a fresh readback, rather than polling a registrar on a timer and treating its response as mail evidence. This design does not assume a verification-complete webhook contract.

Choose a direct email specialist when the decisive requirement is control over its native sender-authentication workflow and you accept owning the DNS integration. A limitation of the bundled approach is its shared provider boundary: it is not a fit when policy requires DNS and email operations to remain with separate contracted providers. In that case, retain Cloudflare or Route 53 for DNS and evaluate a direct email provider. Choose the bundled candidate when one credential across DNS and account operations materially reduces the work of shipping the console. The trade-off is one vendor to trust, one bill, and one outage surface. Make that dependency an explicit decision.

## Finish with an operator-visible acceptance record

Before shipping, confirm the domain's authorized owner, retain the intended record values, and ensure the manual instructions reach the same readiness check as automatic publication. Check the replay identifier and observation deadline. Read the sending-domain status before changing the badge, then attach the controlled delivery evidence and the account receipt without implying that either substitutes for the other.

For a solo founder, that is a useful stopping point: one customer action, a small backend state machine, and an explanation an operator can inspect. Add more automation only when the receipt shows a concrete task it can remove.

## Further reading

References for the authentication model and the alternative product boundaries:

- [RFC 7489, DMARC](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare for SaaS documentation](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
- [Amazon SES verified identities](https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html)
- [SendGrid domain authentication](https://www.twilio.com/docs/sendgrid/ui/account-and-settings/how-to-set-up-domain-authentication)
- [Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [DNSimple developer documentation](https://developer.dnsimple.com/)

If the shared-credential boundary fits your console, start with the discovery schemas in the [Infrai documentation](https://docs.infrai.cc) and run the same acceptance cases.
