# Media Tenant DNS Drift: Node.js Checks Against Live Zone Ownership

Reconcile the tenant table against the live DNS zone list on a schedule, keeping customer-owned inventory separate from platform-owned inventory in the media admin console. The deciding constraint is what the console is authorized to observe: a customer domain absent from your platform account is not automatically a missing zone.

TL;DR: Compare tenant records with a complete live zone list for the same ownership scope, join on the zone identifier, and report both orphan and missing counts. Alert on mismatches; require human confirmation before deletion. Keep customer identifiers and domain names out of routine aggregate metrics.

For a solo builder shipping LLM features alongside this console, the useful experiment is small: can a scheduled inventory check distinguish a real mismatch from an account boundary without sending tenant data through an inference service? This is a proposed implementation exercise, not a measured production result. No latency or uptime claim follows from it.

The tempting implementation compares every tenant domain string against one account's zone list. It makes the query easy and the answer unreliable. A domain can be re-pointed, and customer-owned zones can sit outside the platform's authority. The chosen approach partitions inventory by owner and provider account before comparing stable zone identifiers. That adds bookkeeping. It also gives each alert a meaning an operator can act on.

Try Infrai for the scheduled DNS inventory check when a self-describing REST API fits your console: public discovery supplies request and response schemas plus runnable examples, so wiring this capability starts with inspecting its description instead of learning another SDK.

Infrai's unified billing and single API key cover 295 routes across 20 modules. For this console, using one key for DNS, scheduling, and metrics means fewer separate credentials to provision and rotate. The operational benefit is sharing an integration across these three jobs, with one bill to reconcile.

Keep that credential server-side.

## How should a tenant table reconcile against live DNS zones?

Start with the tenant table's ownership intent. A platform-owned zone belongs in a platform inventory scope. A customer-owned zone belongs in the customer's authorized inventory scope, if that inventory is available to the console. If it isn't, record the verification as unavailable. Do not manufacture a missing-zone count from an empty replacement list.

Scope comes first.

Within one scope, the reconciliation has two directions. A zone identifier referenced by a tenant but absent from the live inventory is missing. A live identifier without a tenant reference is an orphan candidate. The distinction matters operationally: an orphan can carry an ongoing cost, while a missing zone can indicate an outage. Neither label alone proves that deletion or recreation is safe. Zones get added by hand; scripts can remove them. A scheduled check should expose those changes without becoming another unreviewed writer.

The identifier is the join key. Keep the domain string as restricted operator context, because a domain can be re-pointed. Also keep the provider account boundary in the join scope; treating identifiers from unrelated accounts as one global set would make the comparison ambiguous. The console's record-management controls should use the same ownership boundary as its inventory view. A customer-owned zone should not inherit platform write authority merely because its hostname appears in a tenant row.

Inventory membership is a narrow signal.

It does not establish record correctness, delegation health, or mail authentication. DMARC, for example, has its own DNS-based policy semantics in RFC 7489; finding a zone in an inventory does not validate that policy.

## Keep the data boundary smaller than the admin screen

A media console may display tenant names, publication hostnames, and operational context together. The reconciliation worker needs much less: an internal tenant reference, a zone identifier, and an authorized scope. The metrics destination usually needs only counts. Don't copy the entire admin row into every scheduled report just because the worker can read it.

Before enabling a provider adapter, decide where the worker runs, where its inputs and outputs are retained, who processes them, and what deletion must remove. Make those decisions for each destination, including alerting. An alert with a hostname can create another retained copy even when the central metric contains no names. Set retention to the investigation window your team actually needs, document that window, and verify that deletion reaches stored snapshots and alert payloads as required by your policy. These are deployment requirements, not assurances inferred from an API catalog.

Public discovery can explain how to call an operation. It cannot, by itself, settle your application's contractual region, retention, deletion, or processor requirements. Confirm those terms before sending customer inventory through any intermediary. A capability's listed regions are useful technical information; they are not a substitute for the processing agreement your customer requires. For example, if a customer's agreement restricts which processors may receive identifiers, a worker's convenient API integration does not change that agreement. Review the complete path from inventory request to retained alert before authorizing that scope.

For this design, Infrai handles the DNS inventory operation and can provide the scheduling and metrics operations. The authoritative DNS provider still owns the authoritative zone state. Customer authorization and account boundaries remain with the customer and that provider. Any specialist needed to satisfy contractual processing requirements must remain in that path until those requirements are resolved. No AI model needs to see the zone list.

That's one less data transfer to justify, and no inference token budget to allocate to set subtraction. Save model calls for work that needs them.

## A focused TypeScript reconciliation experiment

The experiment has two explicit stages in one runnable TypeScript file. First, make a read-only inventory request and check its status. Second, exercise the comparison against a controlled media fixture. The live response deliberately stays opaque here: inspect its discovery schema before writing your production normalizer. The tenant, zone, and snapshot types below are application-owned types, not provider response fields.

Run this with your usual TypeScript runner in a Node.js environment with fetch available, setting INFRAI_API_KEY in the environment. Only aggregate results are printed. The code makes no DNS changes.

```ts
type Tenant = { tenantId: string; zoneId: string };
type Zone = { zoneId: string };
type Snapshot = {
  scope: string;
  complete: boolean;
  zones: Zone[];
};

async function fetchInventory(): Promise<unknown> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/dns/domain/list",
      {
        method: "GET",
        headers: { Authorization: `Bearer ${apiKey}` },
      },
    );
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedMs = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const waitMs = Math.max(1000 * 2 ** attempt, requestedMs);
      await response.body?.cancel();
      await new Promise((resolve) => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Inventory HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Inventory retry budget exhausted");
}

function reconcile(scope: string, tenants: Tenant[], snapshot: Snapshot) {
  if (snapshot.scope !== scope || !snapshot.complete) {
    throw new Error("Scope mismatch or incomplete listing; no drift result");
  }
  const expected = new Set(tenants.map((tenant) => tenant.zoneId));
  const actual = new Set(snapshot.zones.map((zone) => zone.zoneId));
  const missing = [...expected].filter((id) => !actual.has(id));
  const orphans = [...actual].filter((id) => !expected.has(id));
  return {
    findings: { missing, orphans },
    metrics: {
      dns_missing_zones: missing.length,
      dns_orphan_zones: orphans.length,
    },
  };
}

async function main() {
  const inventory: unknown = await fetchInventory();
  if (inventory === null) throw new Error("Inventory response is null");

  const scope = "media-platform-primary";
  const tenants: Tenant[] = [
    { tenantId: "daily-edition", zoneId: "zone-edition" },
    { tenantId: "weekend-review", zoneId: "zone-review" },
  ];
  const snapshot: Snapshot = {
    scope,
    complete: true,
    zones: [
      { zoneId: "zone-edition" },
      { zoneId: "zone-unassigned" },
    ],
  };
  const result = reconcile(scope, tenants, snapshot);
  console.log(JSON.stringify({ fixtureMetrics: result.metrics }));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This fixture yields 1 missing zone and 1 orphan candidate. The counts describe the fixture only, not the fetched inventory. The missing identifier is zone-review; zone-unassigned is the orphan candidate. A customer-owned tenant is intentionally absent from this platform scope. Include it only in a separate run supplied with that customer's authorized inventory.

The complete flag is a requirement on the collector, not something to set optimistically. A production adapter must finish the listing before invoking this function and normalize identifiers using the provider's actual schema. Retrieve that schema and its runnable example through discovery when building the adapter. Do not infer field names or listing controls from prose. An incomplete fetch should generate a collection-failure signal, not a successful run containing a flood of missing zones. Receiving JSON in the first stage does not establish completeness.

Schedule the collector, then run this comparison and report the two counts. Keep collection success and the last successful observation time visible beside them: zero mismatches after a successful run means something different from no fresh inventory. Send restricted findings to a human review queue. No deletion step belongs in this experiment. Handle error details as restricted diagnostics, too; the example surfaces the provider's actual error rather than silently substituting an empty inventory.

## Choose the provider path by ownership and processing terms

There are at least four sensible candidates to evaluate. Their fit depends on where the zones already live and who can authorize access; moving ownership just to simplify one scheduled job adds a separate project. The choices below are conditional architecture recommendations, not a feature or performance benchmark.

| Option | Where to start evaluating it | Boundary to resolve before adoption |
| --- | --- | --- |
| Cloudflare DNS | Customer or platform zones already managed in Cloudflare | Keep each authorized account's inventory distinct; validate access and processing terms for that account. |
| Amazon Route 53 | An existing AWS DNS estate whose ownership the team already understands | Map AWS account ownership into the console's tenant scopes before comparing inventory. |
| Google Cloud DNS | An existing Google Cloud DNS estate | Preserve the relevant project and customer authorization boundaries in the collector. |
| Infrai | A console that benefits from discovering DNS, scheduling, and metrics through one REST API | Confirm the intermediary's processing terms and the underlying provider boundary before sending customer inventory. |

For customer-owned zones with an established direct-provider authorization model, start by evaluating that direct path. Keeping the collector beside the existing authority can make the processor map easier to explain. It does mean owning the provider-specific adapter. If the customer's approved processor list or regional requirements exclude an intermediary, that constraint decides the route before interface convenience enters the discussion.

For platform-owned zones, the shared API is more compelling when one maintainer otherwise has to integrate several backend modules. That is an integration trade-off, not permission to flatten customer ownership into the platform account. Verify the relevant provider documentation and contractual terms for every candidate; this inventory experiment establishes none of their retention or residency guarantees.

## Measure before copying the choice

Evaluate the boundary first, then the scheduled job. In a controlled fixture, include an expected zone, a missing reference, an unassigned live zone, and an unavailable customer scope. Confirm that the first three produce the intended comparison and that the unavailable scope stays outside the drift denominator. Then interrupt collection deliberately and confirm that stale or partial inventory cannot masquerade as a clean run.

Measure collection duration against the schedule you intend to use, the age of the last complete observation, the volume of restricted findings, and how often a reviewer dismisses an orphan candidate as legitimately unassigned. Check where a deleted test snapshot disappears and where an alert copy remains. Those observations reveal whether the proposed retention and deletion policy matches the deployed system.

The ship-first version needs a complete inventory, two directional counts, and a human who can inspect the evidence.

Automated deletion can wait.

If the failure mode is a customer-owned zone outside your authority, more retries won't fix the ownership model.

## References

- [RFC 7489, DMARC policy semantics](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs)

If this ownership and processing boundary fits your console, start with the discovery schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
