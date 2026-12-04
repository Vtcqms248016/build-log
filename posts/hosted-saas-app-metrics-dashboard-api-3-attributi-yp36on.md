# Hosted SaaS App Metrics Dashboard API: 3 Attribution Boundaries Explained

Track notification failures with a bounded counter for each delivery attempt, a separate record for the final delivery outcome, and a usage ledger for attribution. That is the smallest useful foundation for a SaaS app metrics dashboard API when the question is which failed work consumed resources. Pick the dashboard after those boundaries are explicit.

Short answer: compare dashboard approaches by whether they preserve the distinction between attempts, completed deliveries, and attributable usage. A low entry price cannot repair a denominator that counts retries as new notifications. For a solo builder shipping developer tools with LLM features, that mistake makes a delivery problem look like demand growth and obscures where model work actually went.

Count the attempts. Then reconcile them.

For a Node.js app, a cheap cloud dashboard is useful only if its queries preserve those meanings. The implementation below defines what the integration must carry before you compare hosting arrangements.

## How should a SaaS app metrics dashboard API attribute notification failures?

Consider a developer tool that generates a notification summary and sends it to an email address or a webhook. This is an illustrative design, not a production incident report. Its useful unit of work is the logical notification; its delivery unit is an attempt. A retry belongs to the same notification, but it is another attempt. Summary generation is a separate operation again. Regenerating the summary during a retry would create additional model usage, so the accounting should make that decision visible.

The data flow is straightforward: the worker records each completed attempt, the delivery state machine records the notification's terminal outcome, and an accounting stream associates resource usage with the operation that incurred it. Counters feed the dashboard. Restricted detail records retain the identifiers needed to explain a discrepancy. A dashboard query shouldn't have to reconstruct all of that from an error message.

Keep three boundaries explicit: attempts describe delivery activity, terminal outcomes describe the user's result, and usage records describe consumed resources. These are proposed measurement rules for this service. They are not claims about any hosted platform's billing behavior.

## Implement the accounting boundary before the dashboard

The following TypeScript example is runnable in a TypeScript execution environment and has no package dependencies. It models completed attempts and terminal notifications in memory, exports counters as text, and computes an attribution summary from synthetic usage records. The synthetic units have no currency conversion. They demonstrate allocation, not a price or a benchmark.

```ts
type Channel = "email" | "webhook";
type AttemptOutcome = "accepted" | "failed";
type FinalOutcome = "delivered" | "exhausted";
type Operation = "summary" | "delivery";

type Usage = {
  notificationId: string;
  operation: Operation;
  units: number;
};

const counters = new Map<string, number>();
const usage: Usage[] = [];
const completed = new Map<string, FinalOutcome>();

function increment(
  name: string,
  channel: Channel,
  outcome: AttemptOutcome | FinalOutcome,
): void {
  const key = `${name}{channel="${channel}",outcome="${outcome}"}`;
  counters.set(key, (counters.get(key) ?? 0) + 1);
}

function recordAttempt(
  channel: Channel,
  outcome: AttemptOutcome,
): void {
  increment("notification_delivery_attempts_total", channel, outcome);
}

function finalize(
  notificationId: string,
  channel: Channel,
  outcome: FinalOutcome,
): void {
  if (completed.has(notificationId)) {
    throw new Error("Duplicate terminal notification outcome");
  }
  completed.set(notificationId, outcome);
  increment("notification_deliveries_total", channel, outcome);
}

// Synthetic fixture: acceptance here precedes confirmed delivery.
usage.push({ notificationId: "example-a", operation: "summary", units: 40 });
recordAttempt("webhook", "failed");
usage.push({ notificationId: "example-a", operation: "delivery", units: 1 });
recordAttempt("webhook", "accepted");
usage.push({ notificationId: "example-a", operation: "delivery", units: 1 });
finalize("example-a", "webhook", "delivered");

usage.push({ notificationId: "example-b", operation: "summary", units: 30 });
recordAttempt("email", "failed");
usage.push({ notificationId: "example-b", operation: "delivery", units: 1 });
finalize("example-b", "email", "exhausted");

const allocated = new Map<string, number>();
for (const entry of usage) {
  const outcome = completed.get(entry.notificationId) ?? "pending";
  const key = `${outcome}:${entry.operation}`;
  allocated.set(key, (allocated.get(key) ?? 0) + entry.units);
}

console.log([...counters].map(([key, value]) => `${key} ${value}`).join("\n"));
console.log(Object.fromEntries(allocated));
```

The fixture contains 3 attempts and 2 terminal notifications.

One notification takes 2 attempts to reach delivery; the other exhausts its delivery policy after the single failed attempt shown. Its usage summary assigns 40 summary units and 2 delivery units to delivered work, and 30 summary units and 1 delivery unit to exhausted work. Keep the two unit types separate. Adding them would produce an impressive-looking number with no defined meaning.

Acceptance is deliberately distinct from delivery. Define the terminal success signal for each channel before wiring up the state machine; a transport acknowledgement only establishes what that acknowledgement actually promises. Where final confirmation hasn't arrived, leave the notification pending rather than prematurely calling it delivered.

This example has a deliberate limitation: the in-memory terminal guard rejects a duplicate within one process, and all counters disappear on restart. For a deployed worker, persist terminal transitions with an idempotency key and export metrics through the service's instrumentation layer. Durable usage accounting also needs duplicate handling. Otherwise, replaying a queue message can inflate both the terminal count and its attributed usage, even while every dashboard query is mathematically correct.

## Keep identifiers out of the metric dimensions

The instrumentation guidance in References warns against labels with high cardinality. Apply that constraint at the write boundary: the example's metric dimensions are channel and outcome, each with a small declared vocabulary. Notification IDs remain in detail records. Email addresses, webhook URLs, exception messages, and tenant IDs do not become counter labels in this design.

That choice has a cost.

A channel-level graph cannot answer which tenant incurred the failed work. The trade-off is an additional detail path: the usage ledger must support that investigation, with access controls appropriate to its identifiers. For a small team, this means maintaining that path alongside the dashboard. It earns its place when attribution matters: adding every customer identifier to every metric would entangle routine monitoring with an expanding set of dimensions.

Error grouping solves a related but separate problem. The event-grouping reference describes how fingerprints affect which error events are grouped together. A group is useful for investigation; it isn't the accounting unit for a notification. One recurring exception may affect many notifications, while one notification may encounter several different exceptions across retries. Preserve that distinction when linking a graph to diagnostic evidence.

A concrete trap is to divide failed attempts by terminal notifications and label the result a notification failure rate. In the fixture, that calculation would be 2 divided by 2. The actual terminal failure fraction is 1 divided by 2. The attempt failure fraction is 2 divided by 3. Both fractions can help, but they answer different questions.

Name the denominator in the panel description.

## Compare the query contract and the work it creates

For this service, evaluate a metrics dashboard API against a fixed acceptance exercise: reproduce the fixture's attempt totals, terminal totals, and usage allocation without turning notification identifiers into metric labels. Use the same exercise for an existing application dashboard, a hosted metrics backend, or a self-managed collector. These are architectural alternatives, not product rankings. The available sources do not establish current feature coverage, retention terms, or commercial limits for individual hosted services.

| Approach to evaluate | Acceptance question | Responsibility to account for |
| --- | --- | --- |
| Existing application dashboard | Can it separate attempts from terminal notifications? | Maintaining the aggregate definitions and detail links |
| Hosted metrics backend | Can its queries preserve the same counters and dimensions? | Integrating usage records outside the aggregate query |
| Self-managed collection and storage | Can the deployed pipeline reproduce the fixture? | Deployment, retention, upgrades, and recovery |

An existing application dashboard can be enough when it can display these aggregates and link to authorized detail records. A separate metrics backend becomes useful when the operational workflow needs independently queryable counters across workers. Operating the collection and storage yourself keeps those choices in your hands, but also assigns deployment, retention, upgrades, and recovery work to your team. Treat those as responsibilities to evaluate, not free capabilities. Ask what the API returns when a time range contains missing observations. Ask whether a counter restart is handled by the chosen query. Check how long detail records remain available compared with aggregate history. An attractive historical graph is less useful for attribution when the records needed to explain it have already expired. Those questions expose integration work that a headline price leaves out.

Cost attribution needs an additional contract: record the resource unit, operation, and notification relationship before applying any financial rate. Summary tokens, delivery attempts, and stored bytes represent different quantities. If financial allocation is required, use explicit rate inputs with effective dates and document the allocation rule. Don't present the fixture's synthetic units as an invoice reconciliation.

Ship the small counter set first.

Expand it only when an operational question requires a new dimension or signal. This keeps the initial integration narrow while leaving the detail records available for deeper analysis.

## Make the release prove its accounting

Before rollout, replay the fixture through the real worker boundary and verify 3 completed attempts, 2 terminal notifications, and separate usage totals for summary and delivery operations. Then replay a terminal event and confirm that the durable accounting path does not count another completed notification. Exercise a restart and a delivery still awaiting confirmation. The dashboard should distinguish an unresolved result from a known failure, and the investigation path should retain enough evidence to explain both.

During deployment, confirm that old and new workers agree on outcome definitions. Record a definition change explicitly if they don't. Check that exported labels still use the bounded vocabulary and that detail access doesn't expose notification recipients to dashboard viewers. Finally, compare the aggregate terminal totals with the durable delivery records over a completed observation window; investigate a mismatch before using that window for financial allocation.

The decision rule is practical: choose the least complex dashboard path that preserves these accounting boundaries and passes that release exercise. A delivery failure graph earns its place when it explains failed work and its attributable usage.

## References

The instrumentation source supports the cardinality guidance; the grouping source supports the distinction between diagnostic groups and delivery accounting. The fixture and measurement contract above are an illustrative implementation. Source URLs are listed below.

## Further reading

- https://prometheus.io/docs/practices/instrumentation/
- https://docs.sentry.io/concepts/data-management/event-grouping/
