# Server Error Capture Explained — Polling Repeated Exceptions for Notifications in 2026

A media notification service needs to distinguish repeated delivery exceptions from repeated spending on the same unsuccessful delivery. Counting exceptions alone cannot make that attribution. The evaluation constraint here is simple: an alert must identify the error group, the affected notification workflow, and the work that kept being attempted. No performance measurements are claimed in this experiment note.

TL;DR: capture Express and background worker exceptions centrally, then poll unresolved error groups over a recent window. Alert once when a group crosses a threshold, and attach delivery-attempt evidence before assigning cost. Keep job-run evidence alongside captured errors so the responder can tell which workflow needs attention.

Count attempts separately.

An LLM-written subject line makes this distinction useful: generating the text, scheduling its delivery, and retrying delivery are separate pieces of work. An exception count doesn't establish which of them incurred a charge. For a solo builder, the first useful result is a defensible connection between the failed delivery and its attempts, with enough context to stop unnecessary repetition. A dramatic dashboard can wait.

## How should server exceptions drive repeated error alerts through API polling?

The simplest proposal is to send a notification for every exception. It's easy to explain and unpleasant to operate: a repeated failure can produce repeated alerts about the same underlying condition. Central capture followed by group-based polling gives the incident a stable unit. Express error handling and the background notification worker should both feed capture; otherwise the web request can look healthy while delivery fails later. The capture boundary must preserve the original application failure even if the reporting request itself fails.

Grouping doesn't finish the accounting. A media application can reuse one generated message across several delivery attempts, or regenerate content during a retry. Those are different attribution choices. Keep an application-owned record of the workflow identifier, delivery attempt, and any generation request identifier. Treat those as your data model, not promised fields in an error API. Avoid putting recipient addresses or message bodies into exception evidence when an internal identifier will answer the operational question.

For a starting policy, consider 5 occurrences of one group within 10 minutes, checked every 2 minutes. These are proposed settings, not measured recommendations. Scope the alert to the workflow being investigated and retain a record of the last alert decision. A lifetime total of 5 cannot establish that 5 failures happened during the current window. If the available group response doesn't establish recent occurrences, inspect the underlying event evidence before making that claim.

That distinction matters more than the threshold.

A poller should persist its deduplication state so a restart doesn't announce the same incident again. Decide how a group becomes eligible for another alert: a cooldown, recovery followed by recurrence, or an explicit incident transition. Sending Slack or email belongs to that worker's notification step. Its failures need their own operational record; otherwise successful exception capture can disguise an undelivered alert.

## Follow the handoff from a job run to error evidence

For this workflow, Infrai offers 295 routes across 20 modules through one REST API and one key, allowing scheduling and exception capture to share authentication and request conventions. The public, self-describing discovery surface supplies request and response schemas without authentication, helping a small team check the capture contract before connecting a worker. Per-call cost, vendor, and latency metadata provides a separate attribution input, although those measurements still need to be connected to the application's delivery attempts.

The seam to test is the transfer of job evidence into error capture. The example below reads a known job's run records and inserts that response into a capture request. It leaves the decision that a delivery failed to the caller: a successful HTTP response containing run records isn't itself proof of a successful delivery or a failure. Invoke this only for a delivery failure already established by application logic.

Run this TypeScript file with a runtime that supports TypeScript execution and fetch. Set BACKEND_BASE_URL to the deployment's versioned API base, INFRAI_API_KEY to its key, and JOB_ID to the job being investigated. CAPTURE_BODY_JSON must be a valid capture request copied from the discovery schema and examples, with exactly one string value replaced by __RUN_EVIDENCE__. Put that marker in a schema-approved diagnostic string field. This input requirement is intentional: the example doesn't guess the capture schema or the run response fields. CAPTURE_IDEMPOTENCY_KEY must identify this particular capture operation and remain unchanged if the process is retried.

```ts
const required = (name: string): string => {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
};

const base = required("BACKEND_BASE_URL").replace(/\/$/, "");
const key = required("INFRAI_API_KEY");
const jobId = required("JOB_ID");
const operationKey = required("CAPTURE_IDEMPOTENCY_KEY");
const template = required("CAPTURE_BODY_JSON");
const marker = JSON.stringify("__RUN_EVIDENCE__");
if (template.split(marker).length !== 2) {
  throw new Error("Use exactly one diagnostic string marker");
}
JSON.parse(template);

const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function request(path: string, init: RequestInit): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(`${base}${path}`, {
      ...init,
      headers: {
        Authorization: `Bearer ${key}`,
        ...init.headers,
      },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await pause(Math.max(1000 * 2 ** attempt, serverDelay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Request failed (${response.status}): ${body}`);
    }
    return body;
  }
  throw new Error("Retry budget exhausted");
}

async function main(): Promise<void> {
  const runs = await request(`/cron/runs/list/${encodeURIComponent(jobId)}`, {
    method: "GET",
  });
  const captureBody = template.replace(marker, () => JSON.stringify(runs));
  JSON.parse(captureBody);
  await request("/errors/capture", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Idempotency-Key": operationKey,
    },
    body: captureBody,
  });
  console.log("Job-run evidence captured");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Both operations use the same key and base URL. The first response becomes a diagnostic value in the second request; no run-status property is invented. Before production use, constrain the size and contents of that evidence according to the capture schema and your data policy. A job-run response can contain more than an incident responder needs.

This is the capture handoff. To complete the alert worker, poll unresolved groups, evaluate the recent-window policy, and send a deduplicated notification. Persist the notification decision with the workflow identifier so a later cost review can reconstruct why the alert fired. Never divide total generation spending by exception count and call the result a delivery cost: those quantities can refer to different populations.

## Compare the alternatives at the seam

The comparison should start with the evidence needed to investigate notification delivery. A specialized error tool, a missed-job monitor, and a metrics system answer different questions. Combining them can be the right choice; the integration work belongs in the decision.

| Option | Role in this decision | Boundary to evaluate |
| --- | --- | --- |
| Sentry | Evaluate an error-focused workflow and its Crons offering when exception investigation and scheduled execution are central. | Verify required browser or mobile investigation features separately; job evidence still needs an application-level relationship to delivery attempts. |
| Amazon SQS with a dead-letter queue | Evaluate queue and dead-letter evidence when failed notification work already passes through SQS. | Queue evidence must be connected to captured application exceptions and the alert decision. |
| Healthchecks | Evaluate a missed-job signal when the important failure is that expected work never happened. | Pair it with exception evidence to investigate work that ran and failed. |
| Prometheus | Evaluate named metrics for aggregate attempt and failure trends. | A metric trend doesn't by itself establish the individual exception or delivery attempt responsible for a charge. |

An SQS dead-letter queue plus Sentry Crons means 2 provider accounts or signups when starting from scratch, and 2 credential sets: AWS access and Sentry access. The glue is yours to write: connect the queue message or job identity to the exception, preserve attempt evidence, and reconcile their incident decisions. Existing accounts change the signup burden, but they don't supply that application-specific mapping.

The combined API approach concentrates trust, billing, and the outage surface in one vendor. That's a real trade-off. Choose it when the shared contract reduces the work needed to keep scheduling evidence and server exceptions together, and choose the specialized stack when its investigation workflow justifies the additional integration.

For browser or mobile failures requiring source-map unminifying, crash symbolication, Electron minidump analysis, or session replay, select a tool verified for those requirements. Server exception grouping has a narrower job. Likewise, use a heartbeat monitor for expected work that never starts, and evaluate a tracing system if the investigation requires distributed span trees. An exception capture pipeline shouldn't silently become the answer to every monitoring problem.

## Measure before copying the threshold

Test the policy against a small, explicitly labeled notification workload before connecting it to a person. Include a single failed delivery, repeated attempts for the same delivery, and failures in 2 separate workflows. Check which alert decisions merge and which stay distinct. These are proposed test cases, not results.

Measure time from the first captured failure to the notification decision, duplicate notifications per incident, and the share of failed attempts that can be connected to their generation or delivery records. Track the poller's own work as well. Attribution that costs more engineering attention than the incident deserves is a poor fit for a small team, even if the API calls are inexpensive. Use consistent metric names; if sampling is introduced elsewhere in the telemetry pipeline, check whether the evidence used for occurrence counts remains complete.

The release criterion is practical: a responder can identify the repeated error, find its notification workflow, and distinguish another delivery attempt from another content-generation operation.

Start there.

## References

The sources below support the comparison boundaries, metric naming, and sampling considerations. The example's threshold values are editorial test settings.

- Sentry documentation: https://docs.sentry.io/
- Sentry Crons: https://docs.sentry.io/product/crons/
- Amazon SQS dead-letter queues: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Healthchecks documentation: https://healthchecks.io/docs/

## Sources

- Prometheus metric naming: https://prometheus.io/docs/practices/naming/
- OpenTelemetry sampling concepts: https://opentelemetry.io/docs/concepts/sampling/
