<!-- Generated from docs/MANIFEST.md in the demo-depot repo. Don't edit by hand; regenerate it when the schema changes. -->
# LaunchDarkly seed format (seedVersion 1)

```json
{
  "seedVersion": 1,
  "environments": [{ "key": "demo", "name": "Demo", "color": "7B42BC" }],
  "flags": [
    {
      "key": "new-checkout",
      "name": "New checkout",
      "kind": "boolean",
      "variations": [{ "value": true }, { "value": false }],
      "defaults": { "onVariation": 0, "offVariation": 1 },
      "clientSideAvailability": { "usingEnvironmentId": true },
      "environments": {
        "demo": { "on": false, "offVariation": 1, "fallthrough": { "variation": 0 }, "rules": [] }
      }
    }
  ],
  "segments": [
    { "key": "beta-users", "name": "Beta users", "environment": "demo", "included": ["user-123"] }
  ],
  "aiConfigs": [
    {
      "key": "support-agent",
      "name": "Support agent",
      "variations": [
        {
          "key": "default",
          "model": { "id": "anthropic.claude-sonnet" },
          "messages": [{ "role": "system", "content": "You are a helpful support agent." }]
        }
      ]
    }
  ]
}
```

### Targeting shapes (per flag environment)

The importer turns these into LaunchDarkly semantic-patch instructions. Variations are referenced by index into the flag's `variations` array; rollout weights are in thousandths of a percent and must sum to 100000.

```json
"demo": {
  "on": true,
  "offVariation": 1,
  "fallthrough": { "rollout": { "contextKind": "user", "variations": [ { "variation": 0, "weight": 25000 }, { "variation": 1, "weight": 75000 } ] } },
  "targets": [ { "contextKind": "user", "variation": 0, "values": ["user-123"] } ],
  "rules": [
    {
      "description": "Platinum plan",
      "clauses": [ { "contextKind": "user", "attribute": "plan", "op": "in", "values": ["platinum"], "negate": false } ],
      "variation": 0
    },
    {
      "description": "Beta segment, 50% rollout",
      "clauses": [ { "contextKind": "user", "attribute": "segmentMatch", "op": "segmentMatch", "values": ["beta-users"] } ],
      "rollout": { "contextKind": "user", "variations": [ { "variation": 0, "weight": 50000 }, { "variation": 1, "weight": 50000 } ] }
    }
  ]
}
```

- `fallthrough` is either `{ "variation": n }` or `{ "rollout": {...} }`. Seed the default rule as a rollout (even `0`/`100000`) if the story later changes weights through the API.
- `fallthrough` is what the flag serves once it is turned on; `offVariation` is what it serves while off. For a flag that starts off, point `fallthrough` at the new experience and `offVariation` at the current one, so the SE's first toggle is visible without editing rules.
- Flags evaluated by the JavaScript, React, or mobile SDKs need `clientSideAvailability: { "usingEnvironmentId": true }` (mobile: `"usingMobileKey": true`). A fresh project has no other way to expose them, and without it client-side SDKs silently get the fallback value.
- A rule needs `clauses` (each with `attribute`, `op`, `values`; `contextKind` defaults to `user`, `negate` to `false`) and exactly one of `variation` or `rollout`. Clause ops are the LaunchDarkly ones: `in`, `contains`, `startsWith`, `endsWith`, `matches`, `lessThan`, `greaterThan`, `before`, `after`, `semVerEqual`, `segmentMatch`.
- Segments support `included` and `excluded` context keys (kind `user`) today. Rule-based segments are not applied yet; use flag rules instead.
- Rules, targets, and fallthrough are applied only when the import creates the flag, so re-running a seed never overwrites targeting an SE changed during a demo.

### Metrics (for guarded rollouts and experiments)

A guarded rollout or an experiment measures metrics, and a fresh project has none. Seed them:

```json
"metrics": [
  {
    "key": "request-latency",
    "name": "Average request latency",
    "eventKey": "otel.http.latency",
    "isNumeric": true,
    "unit": "ms",
    "successCriteria": "LowerThanBaseline",
    "unitAggregationType": "average",
    "analysisType": "mean",
    "analysisUnits": ["user"],
    "eventDefault": { "disabled": true }
  },
  {
    "key": "request-errors",
    "name": "Users with an error",
    "eventKey": "otel.http.error",
    "successCriteria": "LowerThanBaseline",
    "eventDefault": { "disabled": false, "value": 0 }
  }
]
```

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `key`, `name` | string | yes | |
| `eventKey` | string | yes | The event the demo produces: the key passed to `track()`, or a span-derived key such as `otel.http.latency`, `otel.http.5XX`, `otel.http.error` |
| `kind` | `custom` | no | Only custom metrics can be seeded. Click, pageview, and trace metrics are not supported yet. |
| `isNumeric` | bool | no | Defaults to `false` (a conversion metric: did the unit send the event) |
| `successCriteria` | `HigherThanBaseline` \| `LowerThanBaseline` | numeric | Optional for conversion metrics |
| `unit` | string | no | Numeric only |
| `unitAggregationType` | `average` \| `sum` | no | Numeric only |
| `analysisType` | `mean` \| `percentile` | no | `percentile` is numeric only and needs `percentileValue` (1–99) |
| `analysisUnits` | string[] | no | Context kinds the metric can be analyzed by. Defaults to `["user"]`. Must include the context kind the rollout or experiment randomizes on. |
| `eventDefault` | `{disabled, value?}` | no | What a unit that sent no event counts as. `{ "disabled": false, "value": 0 }` counts it as 0; `{ "disabled": true }` leaves it out. |
| `description`, `tags` | | no | |

The field names and values are LaunchDarkly's (`POST /api/v2/metrics/{projectKey}`). A metric is created only if no metric with that key exists, so re-running a seed never changes one an SE edited. Keys starting with `ld_autogen__` are LaunchDarkly's own autogenerated metrics: don't seed them, and `ddu ld export` skips them.

Seeding a metric does not make its events arrive. Span-derived events (`otel.*`) depend on the project receiving traces and converting them, which is a LaunchDarkly account setting outside the depot; `track()` events depend on the demo's traffic. Check on a first launch that the metric shows data.

### Resources created during the demo

Flags, AI Configs, or segments that the demo's own story creates live (the GitHub App on a pull request, Vega, Terraform, a CLI step, an AI Config built on stage) must **not** be seeded; pre-creating them breaks the beat. Declare them so the validators don't warn about keys used in code but missing from the seed, and so the depot and DEMO.md can say who creates them:

```json
"createdDuringDemo": {
  "by": "github-app",
  "flags": ["*"],
  "note": "Release AutoPilot proposes and creates one flag per pull request"
}
```

`by` is one of `github-app`, `vega`, `terraform`, `cli`, `api`, `presenter`, `other`. `flags`, `aiConfigs`, `segments`, and `metrics` list keys, or `["*"]` when the keys are decided at demo time. The importer ignores this block.

How the importer applies a seed:

1. It applies the environments, then segments, then flags (including targeting), then AI Configs, then metrics.
2. Each item is idempotent, keyed by `key`.
3. Map the AI Configs shape to the current LaunchDarkly API at implementation time. `ddu ld export` must round-trip whatever shape the importer accepts.

## Authoring tips

- Generate the seed from a working project with `ddu ld export --project <key>` rather than writing it by hand.
- Give flags a `name` and `description`, because SEs see them in the LaunchDarkly UI during the call.
- Set each flag's starting state to where the story begins. Usually that means `on: false` with `offVariation` on the current experience and `fallthrough` on the new one, so the first toggle is visible.
- Give every flag the browser evaluates `clientSideAvailability.usingEnvironmentId: true`, and subscribe to `change` events in the app so the SE never has to reload.
- For guarded rollouts or experiments, seed the metrics the demo emits under `metrics` (`eventKey` is the `track()` key or a span-derived key such as `otel.http.latency`), with `analysisUnits` covering the context kind the rollout randomizes on. A seeded metric with no events flowing shows nothing, so pair it with a traffic sidecar.
