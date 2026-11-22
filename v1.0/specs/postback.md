# Postback

> **Current canonical contract**
>
> Wire version `1.0` defines two separate trust boundaries: an Offer Provider
> reports a conversion (or reverses one) to AON over a single `GET` query-string
> binding, and AON delivers an attributed conversion event to a Developer
> Application / Agent callback. Runtime rollout is independent from contract
> adoption; see [Rollout boundary](#9-rollout-boundary).

The key words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** are normative.

## 1. Scope and canonical sources

This specification defines:

- **Provider → AON:** the single Postback intake binding,
  `GET /v1/postback/{partner_id}?...`, for reporting a Goal conversion and for
  reversing a previously reported Goal conversion;
- **AON → Agent:** current signed conversion and earning-status webhook delivery to a registered
  Developer Application callback; and
- the retirement of the former JSON body lane and the rollout boundaries that
  prevent either direction from being silently interpreted as another protocol
  version.

Provider → AON parameters are defined by the authoritative query parameter
table in section 2.3; that table is the Provider-side field authority. The
machine-readable sources below define the Agent payload, the shared Goal
grammar, and the public type names. Resolve these public paths in the
[`agentoffernetwork/schema`](https://github.com/agentoffernetwork/schema)
repository at the commit recorded by the protected release manifest:

- Agent payload: `v1.0/json-schema/postback-agent-payload.json`
- shared Goal identity: `v1.0/json-schema/goal-event-name.json`
- public TypeScript contract names and response types:
  `v1.0/types/postback.types.ts`
- Provider semantic validation: `v1.0/validators/postback-semantics.mjs`
- retired Provider JSON body: `v1.0/json-schema/postback-partner-payload.json`
  (deprecated; retained only to describe the retired JSON body lane in
  section 2.4 and as the value-grammar reference for the shared field names)

If prose and a machine-readable Agent payload constraint disagree, the matching
v1.0 JSON Schema is the payload-shape authority for what AON sends; receivers
apply the tolerance rule in section 5.3. Semantic rules that depend on
the attributed Offer, pricing model, identity history, settlement state, or
transport state remain normative in this specification and the semantic
validator.

Provider intake does **not** define a Partner-to-AON HMAC, nonce, or Agent API
key. The `partner_id`, configured route scope, enablement, and IP policy form
that inbound trust boundary for both conversions and reversals. Agent callback
credentials are separate and MUST NOT be reused as Provider credentials.

## 2. Provider → AON transport

### 2.1 Single query-string binding

The canonical Provider request is an HTTP `GET` whose parameters are carried
only in the query string:

```text
GET {aon_base_url}/v1/postback/{partner_id}?aon_click_id={aon_click_id}&event_name={event_name}[&event_id=...|&order_id=...|&partner_txn_id=...][&amount=...&currency=...]
```

A reversal uses the same URL with two additional parameters (section 3.5):

```text
GET {aon_base_url}/v1/postback/{partner_id}?aon_click_id={aon_click_id}&event_name={event_name}[&order_id=...]&action=reversal&reason=refunded
```

A confirm uses the same URL with `action=confirm` and no `reason` (section 3.6):

```text
GET {aon_base_url}/v1/postback/{partner_id}?aon_click_id={aon_click_id}&event_name={event_name}[&order_id=...]&action=confirm
```

- The request has no body and no protocol-version header. The binding itself
  is the version; there is no `version` parameter.
- Parameter values are UTF-8, percent-encoded per RFC 3986. AON decodes each
  value once before validation. Each defined parameter MUST appear at most
  once.
- `aon_click_id` is the RECOMMENDED attribution anchor. Providers SHOULD
  configure their Postback URL template with the AON click macro so that every
  conversion and reversal carries `aon_click_id`.
- Query parameters that are not defined in section 2.3 carry no meaning in this
  contract. A Provider MUST NOT rely on any undefined parameter, alias, or
  alternative method; deployment-specific compatibility tolerance is outside
  this contract.

The route's configured Partner scope, enablement, and IP policy apply equally
to conversions and reversals. They do not alter the parameter contract.

`partner_id` is the UUID assigned to the Provider route. The canonical HTTP
examples use a syntactically valid UUID so they can be sent without replacing a
non-runtime placeholder.

### 2.2 Request kinds

`action` selects the request kind. It is matched case-insensitively.

| `action` | Request kind | Defined in |
| --- | --- | --- |
| absent, empty, or `conversion` | Report a Goal conversion | sections 3.1 – 3.4 |
| `reversal` | Reverse one previously reported Goal conversion | section 3.5 |
| `confirm` | Acknowledge one previously reported Goal conversion | section 3.6 |
| any other value | reject | 400, reason `invalid_action`, before any business processing |

### 2.3 Authoritative query parameter table

| Parameter | Conversion | Reversal | Value rules |
| --- | --- | --- | --- |
| `aon_click_id` | exactly one anchor REQUIRED (RECOMMENDED) | same anchor kind and value as the conversion | Opaque AON click id, typically `aci_…`; non-empty; no surrounding whitespace. |
| `aon_tracking_id` | exactly one anchor REQUIRED | same anchor kind and value as the conversion | Opaque AON tracking id; non-empty; no surrounding whitespace. |
| `offer_instance_id` | exactly one anchor REQUIRED | same anchor kind and value as the conversion | UUID. |
| `event_name` | REQUIRED | REQUIRED; the Goal of the conversion being reversed | Shared v1.0 Goal grammar `^[a-z][a-z0-9_]{0,63}$`; exact, case-sensitive Goal match (section 3.1). |
| `event_time` | OPTIONAL original conversion time | not used | RFC 3339 timestamp with an explicit offset; use the original order time for late approvals. Invalid or conflicting timestamps are rejected. AON validates it against the frozen click window. |
| `event_id` | OPTIONAL business identity | see section 3.5 | 1–256 UTF-8 bytes after trim; at least one non-whitespace character; case-sensitive. |
| `order_id` | OPTIONAL business identity | see section 3.5 | Same as `event_id`; separate namespace. |
| `partner_txn_id` | OPTIONAL business identity | see section 3.5 | Same as `event_id`; separate namespace. |
| `amount` | sales revenue, paired with `currency`; required for CPS unless the actual commission pair is supplied | MUST NOT be sent (reversal and confirm) | Decimal string `^(?:0\|[1-9][0-9]{0,11})(?:\.[0-9]{1,6})?$`. |
| `currency` | paired with `amount` | MUST NOT be sent | ISO 4217 code `^[A-Z]{3}$`. |
| `commission_amount` | OPTIONAL actual publisher commission; paired with `commission_currency`; CPS only | MUST NOT be sent (reversal and confirm) | Non-negative decimal, at most 12 integer and 6 fractional digits. Never multiply this amount by the Goal rate. |
| `commission_currency` | paired with `commission_amount` | MUST NOT be sent | ISO 4217 code; must be enabled by the deployment's ledger capability. No currency inference from revenue or market. |
| `action` | OPTIONAL (`conversion`) | REQUIRED, `reversal` or `confirm` | Case-insensitive; see section 2.2. |
| `reason` | not used | REQUIRED for `reversal`; ignored for `confirm` | One of `refunded`, `chargeback`, `merchant_cancelled`, `invalid_order`, `fraud`, `duplicate`; case-insensitive (section 3.5). |

Exactly one of `aon_click_id`, `aon_tracking_id`, or `offer_instance_id` is
present on every request (section 3.2). `event_id`, `order_id`, and
`partner_txn_id` are the business identity aliases of section 3.4.
The Reversal and `action=confirm` columns share one locating rule (section 3.5).
Because a reversal is always a whole-conversion reversal, a reversal request
MUST NOT carry `amount` or `currency`; AON never uses them to select or size a
reversal. A confirm request is subject to the same rule. Partial amounts are not defined in this contract.

An actual commission pair is used only for a CPS Goal. It is accepted under
either frozen `dedup_strategy`: with `all` an explicit business identity is
REQUIRED as for any other conversion, and with `first` only the first
qualifying conversion keeps its commission while later ones are ignored. The
frozen CPS Goal, Partner, attribution and currency capability checks still
apply. The pair is
frozen in the durable request and immutable conversion facts. It replaces the
revenue-times-rate calculation; an independently supplied revenue pair remains
sales metadata. Missing half of the pair is HTTP 400 `invalid_commission_pair`;
amounts on confirm/reversal are HTTP 400 `commission_not_allowed_for_action`.
A changed commission amount/currency for an existing identity is a conflict
before any new alias is bound. Corrections require reconciliation, never a
second conversion. For item callbacks, use one stable item identity and do not
also send an order alias shared by other items.

### 2.4 Retired JSON body lane

The former Provider lane — `POST` with a JSON body, selected by the
`AON-Protocol-Version` request header (`0.2`, `0.3`, or `1.0`) — is retired.
It had no production traffic when it was removed and has no transition period.

A Provider → AON request that carries an `AON-Protocol-Version` header, with
any value, MUST be rejected with HTTP `410`, reason
`postback_json_lane_retired`, `result="rejected"`, `retryable=false`,
`event_logged=false`, and `data={}`. This check runs before query extraction
and before any durable intake, settlement, or outbound enqueue. The rejection
message SHOULD point the Provider to the `GET` binding in section 2.1.
AON MUST NOT reinterpret a retired-lane request as a `GET` binding request.

The `AON-Protocol-Version` header remains part of the AON → Agent callback
contract (section 5); this retirement applies only to Provider intake.

## 3. Provider request semantics

### 3.1 Goal identity

`event_name`, the attributed Offer's `goals[].event`, and the Agent webhook's
`event_name` all reference the same v1.0 Goal schema. Implementations MUST NOT
copy or broaden that grammar locally. A syntactically valid event is mapped by
exact, case-sensitive equality to a Goal declared by the attributed Offer.

A syntactically valid but undeclared event produces `result="unmapped"` with
`reason="UNMAPPED_EVENT"`. `result` is the stable business-outcome class;
`reason` is the diagnostic reason code for that outcome. They are separate
response dimensions, not interchangeable aliases. The event is not silently
mapped to a default Goal and does not create settlement. A value that does not
satisfy the shared grammar is an invalid request.

The current Offer contract accepts only `first` and `all` as
`dedup_strategy`. `highest` is not a v1.0 current strategy and MUST be rejected
by current schema, types, runtime validation, and rollout audits.

### 3.2 Attribution anchor

Every request carries exactly one of `aon_click_id`, `aon_tracking_id`, or
`offer_instance_id`. Zero anchors and multiple anchors are invalid. There is no
precedence rule that permits an implementation to discard one supplied anchor
in favor of another. Anchor values are non-empty and MUST NOT contain
surrounding whitespace; `offer_instance_id` is a UUID. `aon_click_id` is the
RECOMMENDED anchor for new integrations.

### 3.3 Revenue facts

`amount` and `currency` are a pair. Their value grammar is defined by the
parameter table in section 2.3.

- For a CPA Goal, the pair MAY be omitted. If either value is present, both are
  required.
- For a CPS Goal, both values are required after Goal resolution. Missing
  revenue returns terminal 400 semantics using `REVENUE_REQUIRED` or
  `REVENUE_CURRENCY_REQUIRED` as applicable.

Revenue parsing MUST preserve decimal precision. AON compares normalized
decimal and currency facts for replay/conflict decisions; it does not use a
binary floating-point rendering of the Provider's decimal string.

### 3.4 Business identity and replay

`event_id`, `order_id`, and `partner_txn_id` are optional typed business
identity aliases defined by the parameter table in section 2.3. Their semantic
rules are:

- values are trimmed for validation, remain case-sensitive, and MUST be no
  longer than 256 UTF-8 bytes after normalization;
- each field has its own namespace, so `event_id:x` and `order_id:x` are not
  the same alias;
- when multiple aliases arrive together, all are bound atomically to one
  claim; event, order, then Partner transaction is only the canonical display
  priority and does not discard the other aliases;
- a retry MUST reuse the original identity kind and value. A later, previously
  unbound alias is not equivalent merely because its text matches another
  namespace; and
- aliases that already resolve to different claims produce
  `request_identity_conflict`.

For `dedup_strategy=all`, at least one explicit business identity is required.
Within one scope lock and transaction, AON first resolves existing aliases and
compares immutable normalized revenue facts. Identical facts are an
`already_recorded` replay; different facts are a conflict. AON MUST perform
that comparison before binding a newly supplied alias, so a conflicting
request leaves the alias set and all financial facts unchanged.

For `dedup_strategy=first`, an explicit business identity is optional. The
claim scope is the Partner, attributed chain, and frozen Goal identity/version;
the first conversion wins and later matching requests are duplicates rather
than updates.

Request-level replay identity and business conversion identity are distinct.
A durable request hash may safely replay an intake attempt, but it MUST NOT
replace the typed business alias rules above. Concurrent requests MUST converge
on one claim and one financial outcome.

The 256-byte limit is measured in UTF-8 bytes after trimming. The semantic
validator linked in section 1 is the executable reference for this limit.

### 3.5 Reversal

A Provider reverses a previously reported Goal conversion — for example after a
refund, chargeback, or merchant cancellation — by sending the same `GET`
binding with `action=reversal` and a `reason`.

**Reason.** `reason` is REQUIRED for a reversal and MUST be one of:

| `reason` | Meaning |
| --- | --- |
| `refunded` | The customer was refunded. |
| `chargeback` | The payment was charged back. |
| `merchant_cancelled` | The merchant cancelled the order. |
| `invalid_order` | The order was invalid or never fulfilled. |
| `fraud` | The conversion was fraudulent. |
| `duplicate` | The conversion duplicated another conversion. |

`reason` is matched case-insensitively and stored in lowercase. A missing or
unknown value returns 400 `INVALID_REVERSAL_REASON`.

**Target location.** AON locates exactly one previously accepted conversion
using:

1. the Partner route (`partner_id`);
2. the same attribution anchor kind and value the conversion carried
   (section 3.2);
3. the same `event_name`, resolved to the same Goal; and
4. the business identity the conversion carried, matched by the same field
   kind and value. Identity namespaces stay separate exactly as in section 3.4:
   a conversion bound to `order_id:x` is not located by `event_id:x`.

Business identity requirements follow the Goal's `dedup_strategy`:

- `dedup_strategy=first`: business identity is OPTIONAL. Anchor plus
  `event_name` identifies the single first-wins conversion. If identity is
  supplied, it MUST match an alias bound to that conversion.
- `dedup_strategy=all`: business identity is REQUIRED, because the anchor and
  Goal alone may identify several conversions. A request without identity, or
  with identity that matches no conversion, returns 404
  `REVERSAL_TARGET_NOT_FOUND`.

If no conversion matches, AON returns 404 `REVERSAL_TARGET_NOT_FOUND`. If the
supplied facts match more than one conversion, AON returns 409
`REVERSAL_TARGET_AMBIGUOUS` and reverses nothing; the Provider SHOULD resend
with the business identity used on the original conversion. A conversion that
was recorded only as `unmapped` has no settlement and cannot be reversed.

**Scope.** A reversal always reverses the whole conversion. Partial amounts
are not defined; a reversal MUST NOT carry `amount` or `currency`, and AON
does not use them.

**Stages.** What a reversal does depends on how far the conversion has
progressed. AON evaluates the rows below from top to bottom and applies the
first that matches:

| Conversion stage | HTTP | `result` | `reason` |
| --- | ---: | --- | --- |
| Already reversed | 200 | `already_reversed` | `ALREADY_REVERSED` |
| Its settlement is settled or paid out (not open for change) | 409 | `rejected` | `REVERSAL_WINDOW_CLOSED` |
| Its item is held by AON risk review | 409 | `rejected` | `REVERSAL_ITEM_HELD` |
| Invoiced, and the statement invoice is fully paid | 409 | `rejected` | `REVERSAL_INVOICE_PAID` |
| A dispute or review already exists | 200 | `already_disputed` | `REVERSAL_DISPUTE_EXISTS` |
| Not acknowledged and not invoiced | 200 | `reversed` | `REVERSED` |
| A dispute on its item was already decided: rejected (`upheld`, the charge stands) or `adjusted`, invoiced or not | 409 | `rejected` | `REVERSAL_ALREADY_ADJUDICATED` |
| Acknowledged or invoiced, still disputable | 200 | `disputed` | `REVERSAL_DISPUTED` |
| Acknowledged or invoiced, but AON cannot open the dispute | 422 | `rejected` | `REVERSAL_DISPUTE_UNAVAILABLE` |

An unacknowledged, uninvoiced conversion is reversed outright and removed from
the unconfirmed statement. After the conversion has been acknowledged
(section 3.6) or invoiced, a reversal no longer rewrites it: AON opens a
dispute for the conversion with the reversal `reason` mapped to a dispute
category and returns `result="disputed"`, and the dispute is resolved by AON
review. Invoice amounts do not change until that review decides. If the
dispute is accepted (the item is refunded or adjusted), a credit note offsets
the next statement; if it is rejected (`upheld`), the charge stands. A reversal is never rejected
merely because the conversion was acknowledged or the statement was confirmed.
`REVERSAL_WINDOW_CLOSED` is returned only when the settlement itself is already
settled or paid out. Responses that open or find a dispute carry `dispute_id`
in `data`.

**Authorization.** A reversal is authorized exactly like a conversion: the
same Partner route scope, enablement, and IP policy apply. No additional
credential or allowlist requirement is defined for reversals.

**Idempotency.** Each conversion can be reversed at most once. A successful
reversal returns 200 with `result="reversed"` and `reason="REVERSED"`. A later
reversal that locates the same, already reversed conversion returns 200 with
`result="already_reversed"` and `reason="ALREADY_REVERSED"` and has no further
effect, regardless of the `reason` value supplied. A Provider SHOULD treat
both as final.

**Effect.** A successful reversal moves the conversion's settlement to
`reversed`, withdraws the Developer earning derived from it, removes it from
conversion counts and revenue in reporting, and suppresses any Agent
`conversion` callback or downstream export that has not been sent yet. A
Developer Application that subscribes to earning-status events receives the
withdrawal as `earning_rejected`. A reversal that results in a dispute
(`result="disputed"`) does not by itself withdraw the earning: the earning is
rejected only if the dispute is accepted and the item is refunded.

### 3.6 Confirm

A Provider acknowledges one previously reported Goal conversion by sending the
same `GET` binding with `action=confirm`. Acknowledgement makes the Developer
earning confirmed immediately, without waiting for the monthly statement to be
confirmed. It uses the same target location, business identity rules and
authorization as a reversal (section 3.5). The conversion MUST belong to the
requesting Partner; otherwise it is treated as not found.

`reason`, `amount`, and `currency` are not used. AON ignores them and a
Provider SHOULD NOT send them; AON never reads an amount from a confirm.
Acknowledgement is recorded once with its source and time; a later confirm
returns the first acknowledgement and changes nothing. Confirming the monthly
statement acknowledges, with source `statement`, every conversion on it that is
not yet acknowledged, so a Provider that never sends `action=confirm` is
unaffected.

| `reason` | HTTP | `result` | Client meaning |
| --- | ---: | --- | --- |
| `ACKNOWLEDGED` | 200 | `acknowledged` | First acknowledgement recorded; `data` carries `acknowledged_at` and `acknowledged_source`. |
| `ALREADY_ACKNOWLEDGED` | 200 | `already_acknowledged` | Idempotent replay; the first `acknowledged_at` and `acknowledged_source` are returned. |
| `ACK_TARGET_NOT_FOUND` | 404 | `rejected` | No conversion of this Partner matches. |
| `ACK_TARGET_AMBIGUOUS` | 409 | `rejected` | More than one conversion matches; resend with the original business identity. |
| `ACK_SETTLEMENT_NOT_CONFIRMED` | 409 | `rejected` | The conversion's settlement is not in a confirmable state (for example frozen, settled or paid out). |
| `ACK_CONVERSION_REVERSED` | 409 | `rejected` | The conversion was already reversed or refunded. |
| `ACK_ITEM_UNDER_REVIEW` | 409 | `rejected` | A dispute, review or hold is open on the conversion. |
| `ACK_NOT_BILLABLE` | 422 | `rejected` | The conversion cannot yet enter a billable item. |

Every confirm response reports `event_logged=true`, and every confirm 4xx
outcome is terminal with `retryable=false`.

## 4. Provider response contract

Provider responses do not depend on a request version header. AON MAY include
an `AON-Protocol-Version: 1.0` response header; a Provider MUST NOT require
it.

The outer response uses the hosted API envelope keys `code`, `message`,
`data`, and `extra`. The response field names and result unions are defined by
`ProviderPostbackResponseV10` and `ProviderPostbackErrorExtraV10` in the
v1.0 types source linked in section 1.

### 4.1 Success and durable results

For 2xx outcomes, `data` contains the Provider response data:
`result`, `event_logged`, `reason`, `correlation_id`, and `retryable`, plus the
optional `acknowledged_at` and `acknowledged_source` (acknowledged results) or
`dispute_id` (disputed results).
Stable result classes are `accepted`, `already_recorded`, `unmapped`,
`reversed`, `already_reversed`, `acknowledged`, `already_acknowledged`, `disputed`, `already_disputed`, `rejected`, and `retry`.

| Outcome | Typical HTTP result | Client meaning |
| --- | ---: | --- |
| `accepted` | 200 | The conversion was durably accepted. |
| `already_recorded` | 200 | This is a safe replay or first-wins duplicate; do not create another business conversion. |
| `result="unmapped"` with `reason="UNMAPPED_EVENT"` | 200 | The event was recorded for audit but did not match a declared Goal and was not settled. |
| `result="reversed"` with `reason="REVERSED"` | 200 | The located conversion was reversed (section 3.5). |
| `result="already_reversed"` with `reason="ALREADY_REVERSED"` | 200 | The located conversion had already been reversed; nothing changed. |
| `result="acknowledged"` with `reason="ACKNOWLEDGED"` | 200 | The conversion was acknowledged (section 3.6). |
| `result="already_acknowledged"` with `reason="ALREADY_ACKNOWLEDGED"` | 200 | The conversion had already been acknowledged; nothing changed. |
| `result="disputed"` with `reason="REVERSAL_DISPUTED"` | 200 | The conversion was acknowledged or invoiced, so the reversal opened a dispute instead of reversing it (section 3.5). |
| `result="already_disputed"` with `reason="REVERSAL_DISPUTE_EXISTS"` | 200 | A dispute or review already exists for the conversion; nothing changed. |
| identity conflict | 409 | The submitted aliases or immutable business facts conflict; correct the request rather than retrying it unchanged. |

### 4.2 Rejections and recoverable failures

Rejections refused before intake (for example the retired JSON lane, 410) have
`data` exactly equal to `{}`; their diagnostic fields appear only in `extra`,
which contains `result`, `reason`, `correlation_id`, `retryable`, and
`event_logged`. Other 4xx or 5xx results of the GET binding keep the same five
diagnostic fields in `data`, with `code` set to the upper-case reason.

- Parameter, method, action, scope, and identity validation failures are
  terminal 4xx results with `retryable=false`.
- A request that carries an `AON-Protocol-Version` header returns 410 with
  reason `postback_json_lane_retired` and `event_logged=false` (section 2.4).
- A pre-durable internal/configuration/context failure returns 500 with reason
  `internal_error`, `retryable=true`, and `event_logged=false`.
- Durable intake or processing unavailability returns 503 with reason
  `postback_intake_unavailable`, `retryable=true`, and `event_logged` matching
  whether the business event was durably created.

Reversal-specific outcomes:

| `reason` | HTTP | `result` | Client meaning |
| --- | ---: | --- | --- |
| `REVERSED` | 200 | `reversed` | Reversal applied. |
| `ALREADY_REVERSED` | 200 | `already_reversed` | Idempotent replay; no change. |
| `REVERSAL_TARGET_NOT_FOUND` | 404 | `rejected` | No conversion matches the anchor, Goal, and business identity. Check that the same anchor and identity field kind were used on the conversion. |
| `REVERSAL_TARGET_AMBIGUOUS` | 409 | `rejected` | More than one conversion matches; resend with the original business identity. |
| `REVERSAL_WINDOW_CLOSED` | 409 | `rejected` | The conversion's settlement is already settled or paid out and can no longer be changed. |
| `REVERSAL_DISPUTED` | 200 | `disputed` | The conversion was acknowledged or invoiced; a dispute was opened and AON review decides it. `data.dispute_id` identifies it. |
| `REVERSAL_DISPUTE_EXISTS` | 200 | `already_disputed` | A dispute or review already exists; nothing changed. `data.dispute_id` identifies it. |
| `REVERSAL_ITEM_HELD` | 409 | `rejected` | The item is held by AON risk review. |
| `REVERSAL_INVOICE_PAID` | 409 | `rejected` | The statement invoice carrying the conversion is fully paid. |
| `REVERSAL_ALREADY_ADJUDICATED` | 409 | `rejected` | A dispute on the item was already decided: rejected (`upheld`, the charge stands) or `adjusted`. |
| `REVERSAL_DISPUTE_UNAVAILABLE` | 422 | `rejected` | AON could not open the dispute (billing configuration); retry after support resolves it. |
| `INVALID_REVERSAL_REASON` | 400 | `rejected` | `reason` is missing or not one of the values in section 3.5. |
| `invalid_action` | 400 | `rejected` | `action` is not absent, `conversion`, `reversal`, or `confirm` (section 2.2). |

Every response produced by reversal processing — including
`REVERSAL_TARGET_NOT_FOUND`, `REVERSAL_TARGET_AMBIGUOUS`,
`REVERSAL_WINDOW_CLOSED`, `INVALID_REVERSAL_REASON`, and every section 3.6 outcome — reports
`event_logged=true`, because the reversal attempt is journaled for Partner
Postback Logs and health reporting. `invalid_action` is rejected before
processing and reports `event_logged=false`. All reversal 4xx outcomes are
terminal with `retryable=false`.

`correlation_id` is the stable support key shared by the response, request
journal metadata, and health/audit context. Audit storage legs are independent
best-effort operations: an audit failure does not change the original HTTP
result. `event_logged` reports whether a business Event exists; it does not
claim that every audit leg persisted successfully.

A Partner SHOULD stop retrying after any 2xx or terminal 4xx result. It MAY
retry 500/503 results with backoff while preserving the original business
identity and facts.

## 5. AON → Agent callback transport

### 5.1 Callback URL and frozen wire version

The callback belongs to a Developer Application, not a Partner credential.
Production callback URLs MUST use HTTPS. An explicitly configured loopback HTTP
URL MAY be used in local/test environments only. Userinfo and fragments are
invalid. AON MUST preserve the configured path, repeated/trailing slashes,
percent-encoded bytes, raw query order, and query spelling when it constructs
the origin-form request-target.

AON freezes a wire version and the exact bytes of the event object when it
enqueues an event:

- a `conversion` event for a conversion accepted through the Provider `GET`
  binding is stored as wire `1.0`, and every attempt carries the current
  version header.

What is frozen is each event object, not a request body. The delivery envelope
of section 5.3 is a wrapper AON assembles each time it sends a request; it is
not part of the frozen content.

The worker MUST use the stored wire version. Goal grammar validates the payload;
it MUST NOT select a wire version. Neither the enqueue path nor worker may parse
the event name or frozen event object to guess, upgrade, downgrade, or repair
the version.

### 5.2 Request headers

Every current delivery uses `POST`, `Content-Type: application/json`, and
exactly one value for each header below:

| Header | Requirement |
| --- | --- |
| `AON-Protocol-Version` | Exact value `1.0`; selects the closed current payload. |
| `X-AON-Key` | Opaque callback key id selecting one current or grace secret. |
| `X-AON-Timestamp` | Canonical Unix epoch seconds used in the signing string. |
| `X-AON-Signature` | Lowercase-hex HMAC-SHA256 over the exact wire inputs. |

A receiver MUST reject a missing, empty, or duplicate value for any of these
four headers before HMAC verification or JSON parsing. It MUST NOT choose a
first/last value from duplicated security headers.

A test delivery is a delivery that the Developer triggers on demand from the
Developer Portal to check a receiver. A single test delivery carries one event
of any current event type: `conversion`, `earning_confirmed`,
`earning_available`, `earning_paid_out`, or `earning_rejected`. A flow
simulation is a series of two or three test deliveries that the Developer
starts from the Developer Portal: the first request carries a `conversion`
event followed by an `earning_confirmed` event, and each later request carries
one earning event. Within one flow simulation, every earning event carries the
`event_id` of that `conversion` event as its `conversion_event_id`, all earning
events share one `earning_id`, and `sequence` increases from request to request
(see Earning status events). Each request of a flow simulation is a separate
test delivery with its own `delivery_id`, timestamp, and signature; this
section does not define the interval between them. In addition to the four
headers above, a test delivery MUST carry `X-AON-Test: true`. AON MUST NOT send
`X-AON-Test` on any other callback delivery. This is a header on the callback
AON sends to the receiver; it has the same meaning as the `X-AON-Test: true`
header AON sends on test requests to a Provider (Offer Provider API v1.0): the
request is test traffic. `X-AON-Test` is not part of the signing string
(section 6.1), so it does not change signature verification. A receiver SHOULD
verify the signature exactly as for any delivery first, and only then use
`X-AON-Test: true` to skip its business side effects. A test delivery is sent
once and is never retried (section 8.1 does not apply), and it MUST NOT create a
conversion, an earning, or a settlement. Its body is a delivery envelope
(section 5.3) whose `events` array holds one event object, or, in the first
request of a flow simulation, a `conversion` event object followed by an
`earning_confirmed` event object. Each event object has the structure and field
order of its event type and no test-only member. Identifiers that reference
other records (`aon_click_id`, `offer_instance_id`, `offer_id`, `placement_id`,
`earning_id`, `conversion_event_id`) are sample or test-generated values that
refer to no real click, conversion, earning, or Offer.

If AON lacks a callback URL, key id, secret, frozen event object, or other
required wire fact, it MUST record an observable pre-HTTP delivery error and MUST NOT
send an unsigned or partial request.

### 5.3 Agent payload and size bound

The exact JSON body of every current delivery is a delivery envelope that
carries one or more event objects:

```text
{"delivery_id":"dlv_7c1e4b0a9d3f4e2685a1c0b9d8e7f601","events":[E1,E2,…,En]}
```

| Member | Level | Description |
| --- | --- | --- |
| `delivery_id` | REQUIRED | Opaque string that identifies this one HTTP request: 1 to 64 characters from `[A-Za-z0-9_-]`. Serialized before `events`. |
| `events` | REQUIRED | Array of 1 to 100 event objects (1 ≤ n ≤ 100). Each element is a `conversion` event or one of the four earning events. |

`delivery_id` identifies a request, not an event. AON generates a new value for
every HTTP request, including every retry attempt, so the same event arrives
with a different `delivery_id` each time it is sent. It is for troubleshooting
only: a receiver SHOULD record it in its logs so that one request can be matched
against AON's delivery records. A receiver MUST treat it as an opaque string
and MUST NOT use it for deduplication or for any idempotency decision
(section 7). The `dlv_` form shown in examples is not a format guarantee.

AON emits no other top-level envelope member. A receiver MUST ignore any
top-level envelope member it does not recognize and MUST NOT reject the request
for it.

Every element of `events` is one event object. Its fields, field order, and
value rules are exactly those the same event had when a v1.0 request body was a
single event object, and its bytes are the bytes AON froze for that event
(section 5.1); AON places them in the envelope without re-serializing them. All
events in one request belong to the same Developer Application and were
enqueued for the same callback URL. A request with a single element is normal.

A receiver MUST process each element according to that element's own
`event_type`. It MUST NOT assume that the elements of a request share one
`event_type`, and it MUST NOT assume any order among them.

The envelope MUST conform to the root of the Agent payload schema linked in
section 1, and each event object to that schema's `$defs.event`. The envelope
and each event branch are closed on the producer side and have no payload
version field: AON emits only members this specification defines for that
`event_type` at the revision it implements; the schema's
`additionalProperties: false` states that producer contract. Receivers follow
the receiver tolerance rule below.
The conversion branch fields are listed below; earning branches are defined in
[Earning status events](#earning-status-events).

| Field | Level | Description |
| --- | --- | --- |
| `event_id` | REQUIRED | AON-generated opaque globally unique conversion-event id. |
| `event_type` | REQUIRED | Fixed value `conversion`. |
| `aon_click_id` | OPTIONAL | Opaque AON click id of the attributed click; begins with `aci_`, for example `aci_0192f3a4b5c67d8e9f0a1b2c3d4e5f60` (older clicks may carry a hyphenated form). Receivers MUST treat it as an opaque string. Omitted when the conversion has no attributed click. |
| `offer_instance_id` | OPTIONAL | AON-issued identifier of the Offer delivery this conversion is attributed to: the `offer_instance_id` returned for that Offer by Query or MCP, and the value AON substitutes for the `aon_tracking_id` destination macro. One delivery can produce several clicks and conversions (for example a multi-goal Offer), so it is a correlation key, not an idempotency key — deduplicate by `(application_id, event_id)`. For offer walls AON generates it, so the receiver does not hold it in advance. Opaque string without a format guarantee; leading and trailing whitespace removed; omitted when absent. |
| `offer_id` | REQUIRED | Converted Offer identifier. |
| `application_id` | REQUIRED | Developer Application identifier, for example `app_demoApplication1`. |
| `placement_id` | OPTIONAL | Developer placement identifier, for example `plc_demoPlacement001`. Omitted when absent. |
| `event_name` | REQUIRED | Exact value of the matched Offer Goal. |
| `amount` | REQUIRED | Developer expected net earning in USD, as a JSON string with exactly six fractional digits; see below. |
| `currency` | REQUIRED | Always `USD`. |
| `sub_id`, `sub_id_2` … `sub_id_5` | OPTIONAL | Developer attribution slots inherited from the click. |
| `timestamp` | REQUIRED | Conversion event time. |

The frozen event object serializes fields in this order, omitting each optional
field when absent: `event_id`, `event_type`, `aon_click_id`, `offer_instance_id`,
`offer_id`, `application_id`, `placement_id`, `event_name`, `amount`, `currency`, `sub_id`,
`sub_id_2` … `sub_id_5`, `timestamp`.

`amount` and `currency` are always present. `amount` is the Developer's
expected net earning for this conversion: the settlement commission minus the
platform fee, converted to USD with the settlement's frozen FX rate, truncated to
6 decimal places, then rounded up to the next 0.01 USD (minimum `"0.010000"`
whenever that net share is greater than zero), and rendered as a canonical signed
decimal string with exactly six fractional digits (for example `"96.000000"`,
`"12.500000"`, `"0.070000"`; a `0.001 USD` commission with a 20% platform fee
yields `"0.010000"`). The exact grammar is `^-?(?:0|[1-9][0-9]*)\.[0-9]{6}(?![\s\S])`; leading zeroes, exponent notation, and a trailing line ending are invalid. Negative values preserve their sign. Conversions
settled before this rounding took effect may still carry sub-cent amounts. The
underlying conversion amount is calculated at six decimal places; a non-billable conversion
sends `"amount":"0.000000"`. `currency` is always `USD`. A
non-billable conversion without a settlement sends that same zero string. The value is
an expectation at delivery time. Risk freezes emit no event; later reversals are
reported through the independently subscribed `earning_rejected` event.

The maximum current raw body size is 2,097,152 bytes (2 MiB). The bound applies
to the complete envelope, whatever the number of events; events that together
would exceed it are sent in separate requests. A sender MUST
reject an oversized body before HTTP delivery. A receiver MUST enforce a
transport limit no greater than 2 MiB and MUST reject an oversized complete
body before HMAC calculation or JSON parsing.

Optional `aon_click_id`, `offer_instance_id`, `placement_id`, and `sub_id`
fields are omitted when absent, never synthesized as `null`.
The payload's `timestamp` is conversion event time; it is distinct from
`X-AON-Timestamp`, which is attempt signing time. Payload event time is an
RFC3339 `date-time` normalized to UTC (`Z`, `z`, or `+00:00`); non-UTC offsets
and timezone-free values are invalid.

Receiver tolerance: each event branch is closed on the producer side only. A
receiver MUST ignore any top-level member it does not recognize for the
event's `event_type` (including a member defined only for another event type)
and MUST NOT reject the event for it. AON MAY add OPTIONAL top-level members to
any event type within protocol line 1.0 without changing
`AON-Protocol-Version`; each addition is recorded in section 12 with an RFC and
takes a fixed position in the frozen field order. Within 1.0, AON does not
remove or rename a REQUIRED member, change the type or meaning of an existing
member, or add a REQUIRED member, except by an in-place revision that an RFC
records and section 12 flags as BREAKING. The same rules apply to the
envelope: AON MAY add OPTIONAL top-level envelope members within 1.0, recorded
the same way. A receiver that validates with the
published schema MUST NOT use it unmodified to reject events; it MUST first
remove every top-level envelope member other than `delivery_id` and `events`,
and then reduce each element of `events` to recognized members as follows (the
event branches are the `oneOf` members of the schema's `$defs.event`):

1. read `event_type` and select the schema branch whose `event_type` `const`
   equals it — if none matches, the event type is unknown and is handled by the
   receiver's event-type rule, not by this rule;
2. remove every top-level member that is not a key of that branch's
   `properties`; and
3. validate the reduced object against that branch.

The signature always uses the original raw bytes of the whole body;
idempotency uses the `(application_id, event_id)` of each element (section 7).
New `event_type` values are outside this rule; they are delivered only after the
receiver subscribes to them.

## 6. Signature and receiver verification

### 6.1 Signing string

For every attempt, AON computes the signing string from the exact bytes sent:

```text
POST\n{request-target}\n{exact-raw-body}\n{timestamp}
```

`{request-target}` is the exact origin-form path plus `?raw_query` when a query
is present. It excludes scheme, authority, userinfo, and fragment. Neither side
may percent-decode, normalize slashes, reorder query parameters, alter percent
encoding case, or otherwise reconstruct this value.

`{exact-raw-body}` is the complete byte sequence of the request body
transmitted on the wire: the whole delivery envelope of section 5.3, including
`delivery_id` and every element of `events`. One signature covers the whole
request; there is no per-event signature.
Receivers MUST verify the signature over those bytes before parsing or
re-serializing JSON. `{timestamp}` is the exact `X-AON-Timestamp` value. The
signature is `HMAC-SHA256(secret, signing_string)` encoded as lowercase hex and
MUST be compared in constant time.

The version header is required but is not an additional component of this
signing string. Its uniqueness and exact `1.0` value are checked before HMAC.
Changing the request-target, raw body, or timestamp invalidates the signature.
Because every attempt carries a new `delivery_id` and a new timestamp, the raw
body and the signature differ between attempts even when the events are the
same.

### 6.2 Timestamp and keyring

`X-AON-Timestamp` MUST be unsigned ASCII epoch seconds with no sign,
whitespace, or leading zeroes except the canonical value `0`. A receiver
accepts a timestamp at most 300 seconds before or after its current clock;
exactly 300 seconds is accepted and 301 seconds is rejected.

Callback keys have a lifecycle independent from Provider credentials. A
receiver keyring contains one current secret and MAY contain one explicitly
configured grace-generation secret. `X-AON-Key` selects exactly one of those
generations. Unknown or expired key ids MUST be rejected without trying every
secret or falling back to a different generation.

### 6.3 Verification order

A production receiver MUST apply this order:

1. enforce the transport body limit and require each of the four headers
   exactly once;
2. require `AON-Protocol-Version: 1.0` and a canonical timestamp within the
   allowed clock skew;
3. select exactly one current or grace secret from `X-AON-Key`;
4. verify lowercase-hex HMAC in constant time over the exact request-target,
   raw body, and timestamp;
5. only after HMAC succeeds, parse JSON as a delivery envelope, require a
   `delivery_id` string and an `events` array of 1 to 100 elements, and
   validate the recognized members of each element for its `event_type`,
   ignoring unrecognized top-level members of the envelope and of each element
   (section 5.3); and
6. for each element, apply the durable idempotency transaction in section 7
   before that event's business side effect.

An explicitly local/test-only insecure mode MAY skip timestamp, key, and HMAC
checks, but it MUST still enforce version, size, schema, and idempotency rules.
Such a mode MUST fail closed if enabled in production.

## 7. Agent receiver idempotency

A receiver MUST retain a durable record keyed by `(application_id, event_id)`
for at least 24 hours after first successful receipt of that event. This key is
the only deduplication key. A receiver MUST NOT deduplicate by `delivery_id` or
by the raw body: both change on every attempt (section 8.1), while the key and
the event object do not.

For each element of `events`, the first insert of the key, the decision to
apply the business side effect, and the receiver's durable state transition
MUST be atomic:

- a first valid key applies the business effect once and records the key; and
- a key that is already recorded is a duplicate: the receiver MUST skip that
  event without another business effect and continue with the remaining
  elements.

A duplicate event is never a reason to reject the request that carries it: a
request in which every event was either applied or skipped as a duplicate
still returns 2xx. A receiver is not required to record a digest of the raw
body or to compare bodies.

An SDK verifier may return the `delivery_id`, the events with their keys, the
raw bytes, protocol version, key id, and signed-at timestamp, but it does not
provide durable storage or an exactly-once guarantee. That transaction remains
the receiver's responsibility.

## 8. Delivery, retries, and version isolation

### 8.1 Current delivery policy

A request succeeds or fails as a whole. Any 2xx response means the receiver has
received every event in the request and completes the delivery of each of them;
AON ignores the response body, so there is no per-event result. Redirects
MUST NOT be followed. After a 3xx, other non-2xx response, or timeout, every
event in the request counts one failed attempt and is retried; each event
follows the fixed five-attempt ladder:

| Attempt | Delay after the prior attempt |
| ---: | --- |
| 1 | immediate |
| 2 | 1 minute |
| 3 | 5 minutes |
| 4 | 30 minutes |
| 5 | 2 hours |

AON waits at most 30 seconds for an attempt response, whatever the number of
events in the request. Across retries, `event_id` and the exact bytes of each
event object remain unchanged. The composition of a request is not guaranteed
across retries: a retried event can arrive alone, together with other events of
the failed request, or together with events it was not sent with before. (At
the time of this revision AON resends each event of a failed request in a
request of its own; this describes the implementation and is not a guarantee.)
Each attempt is a new HTTP request with a newly generated `delivery_id`, a fresh
canonical timestamp and matching signature. Delivery of an event stops
immediately after the first 2xx to a request that carries it;
no sixth attempt is allowed. A slow or failing callback MUST NOT
prevent unrelated applications from making progress.

### 8.2 Version isolation

A selected current request or stored current callback MUST NOT be downgraded,
relabeled, rewritten, or stripped of its version header after an error. Missing,
historical, malformed, or unsupported selectors do not enter this current
contract and MUST NOT be used as fallback for unavailable v1.0 traffic.

"Rewritten" refers to the stored wire version and the frozen event object.
Assembling a new delivery envelope around unchanged event objects for each
request (section 5.3) is not a rewrite.

## 9. Rollout boundary

Publishing this specification does not prove that a deployment accepts v1.0.
Each environment MUST keep Agent current delivery disabled until its writer,
schema, signing, retry, idempotency, and callback evidence is complete. The
deployment owner must certify the Provider `GET` binding and parameter table,
reversal location and stage rules, confirm acknowledgement, retired-lane `410` rejection, Agent
selector/echo behavior, producer-closed Agent payloads (section 5.3), five-attempt retry ladder,
frozen event objects, signature vectors, and replay rules before claiming v1.0
support. Until certification, the surface is `unvalidated`.

A deployment MUST NOT publish the reversal or confirm binding (sections 3.5 and
3.6) to Providers before it implements `action` handling (an older deployment
rejects `action=confirm` with 400 `invalid_action`); a deployment that ignores unknown
query parameters would otherwise process a reversal request as a conversion.

When v1.0 delivery is disabled or certification fails, every queued v1.0 event
MUST remain preserved with its stored wire version and frozen event object. It MUST
NOT be reclassified, rewritten, deleted as a fallback action, or sent by a
worker that has not been certified for this contract. Terminal outbox retention
may scrub target URL, raw body, and last error, but it MUST preserve the
conversion id, stored wire version, terminal status, attempt count, and last
status-code tombstone. A fallback scan MUST treat that tombstone as already
registered and MUST NOT enqueue a sixth or post-retention delivery.

The public repository map, release manifest, digest, and publication state are
updated only by protected publication work with Release Owner approval and
repository controls. Runtime rollout evidence is maintained independently; a
published protocol does not assert that an implementation has completed this
rollout.

## 10. Reference vectors and examples

Normative contract vectors in the
[`agentoffernetwork/schema`](https://github.com/agentoffernetwork/schema)
repository are:

- `v1.0/fixtures/postback-agent-webhook.json` — under `envelopes`, signed
  request bodies: a single-event envelope, a multi-event envelope with current
  and grace signatures, the retry of that multi-event request (same event
  objects, new `delivery_id`, timestamp, and signature), a test delivery, and
  the five-attempt ladder; plus 300/301-second boundaries and receiver
  idempotency. Its `request.raw_body`, `fixed_signatures`, and top-level
  `retry_vectors` are single-event vectors over the bytes of one event object;
  they are retained to check event-object rendering byte for byte and are not
  complete request bodies;
- `v1.0/fixtures/postback-agent-earning-webhook.json` — earning event objects,
  and under `envelopes` a multi-event envelope with the four earning event
  types and an envelope that mixes conversion and earning events; and
- `v1.0/fixtures/protocol-contract-vectors.json` — schema/source bindings and
  positive/negative cases for the envelope and for event objects.

Canonical requests in the
[`agentoffernetwork/examples`](https://github.com/agentoffernetwork/examples)
repository are:

- `v1.0/http/postback/agent/basic-conversion.http` — signed Agent first
  success, an envelope with one event;
- `v1.0/http/postback/agent/invalid-duplicate-signature.http` — duplicate
  security-header rejection; and
- `v1.0/http/postback/agent/retry-scenario.http` — retry sequence: unchanged
  event object, new `delivery_id`, timestamp, and signature on every attempt.

The Provider examples `v1.0/http/postback/partner/basic-conversion.http` and
`v1.0/http/postback/partner/invalid-unknown-field.http` describe the retired
JSON body lane (section 2.4). They are retained for history only and are not
current Provider inputs; such requests now receive `410
postback_json_lane_retired`.

Canonical Provider `GET` requests:

```http
### Conversion — expected 200, result=accepted, reason=null
GET https://aon-deployment.example/v1/postback/019f5f65-dbc1-7c3c-9ef9-9d6d2d8ae001?aon_click_id=aci_0192f3a4b5c67d8e9f0a1b2c3d4e5f60&event_name=subscription&order_id=ord_10001&amount=120.00&currency=USD HTTP/1.1

### Reversal — expected 200, result=reversed, reason=REVERSED
GET https://aon-deployment.example/v1/postback/019f5f65-dbc1-7c3c-9ef9-9d6d2d8ae001?aon_click_id=aci_0192f3a4b5c67d8e9f0a1b2c3d4e5f60&event_name=subscription&order_id=ord_10001&action=reversal&reason=refunded HTTP/1.1

### Confirm — expected 200, result=acknowledged, reason=ACKNOWLEDGED
GET https://aon-deployment.example/v1/postback/019f5f65-dbc1-7c3c-9ef9-9d6d2d8ae001?aon_click_id=aci_0192f3a4b5c67d8e9f0a1b2c3d4e5f60&event_name=subscription&order_id=ord_10001&action=confirm HTTP/1.1

### Same reversal replayed — expected 200, result=already_reversed, reason=ALREADY_REVERSED

### Reversal with a different identity kind (event_id instead of order_id)
### Expected 404, data={}, extra.reason=REVERSAL_TARGET_NOT_FOUND
GET https://aon-deployment.example/v1/postback/019f5f65-dbc1-7c3c-9ef9-9d6d2d8ae001?aon_click_id=aci_0192f3a4b5c67d8e9f0a1b2c3d4e5f60&event_name=subscription&event_id=ord_10001&action=reversal&reason=refunded HTTP/1.1

### Retired JSON lane — expected 410, data={}, extra.reason=postback_json_lane_retired
POST https://aon-deployment.example/v1/postback/019f5f65-dbc1-7c3c-9ef9-9d6d2d8ae001 HTTP/1.1
Content-Type: application/json
AON-Protocol-Version: 1.0

{"event_name":"subscription","aon_click_id":"aci_0192f3a4b5c67d8e9f0a1b2c3d4e5f60"}
```

Canonical conformance gates MUST fail when schema, Goal grammar, types, vectors,
examples, signatures, or source bindings drift from this contract. Runtime,
OpenAPI, and SDK certification remains deployment- or owner-specific.

## 11. Security and privacy

- Do not log callback secrets, complete signature values, callback URLs, or
  raw bodies containing sensitive conversion data.
- Treat tracking, identity, and `sub_id` values as potentially pseudonymous.
  Retain only what attribution, dispute handling, and applicable law require.
- Keep Provider route/IP authorization, Agent callback credentials, and Agent
  receiver idempotency records in separate trust domains.
- Do not follow redirects with signed headers or a signed raw body.
- Do not claim SDK verification alone provides durable or exactly-once
  processing.


## Earning status events

The current Agent payload schema defines an event object (`$defs.event`) as five closed `oneOf` branches (producer
contract; see section 5.3), selected by `event_type`: `conversion`, `earning_confirmed`, `earning_available`,
`earning_paid_out`, and `earning_rejected`. All five branches represent `amount`
as a signed USD decimal string with exactly six fractional digits. This in-place
v1.0 extension changes the signed bytes wherever the former numeric amount was
used; receivers must validate the amount string before applying an event. All
events use the same endpoint, headers, delivery envelope, raw-body HMAC over the
whole envelope, 2 MiB limit, `(application_id, event_id)` idempotency rule and
five-attempt retry ladder.

Earning events arrive as elements of the delivery envelope of section 5.3. One
request can carry several earning events, and a receiver handles each element
by its own `event_type`. For example (formatted for reading and with only the
required fields; the wire body is compact JSON):

```json
{
  "delivery_id": "dlv_3a9d2c6f8b1e4d0792c4e6a8b0d2f401",
  "events": [
    {
      "event_id": "earning:019ca111-1111-4111-8111-000000000001",
      "event_type": "earning_confirmed",
      "earning_id": "019ca222-2222-4222-8222-222222222222",
      "sequence": 1,
      "conversion_event_id": "evt_01J0AONCONVERSION000001",
      "offer_id": "ao_01HX2B3C4D5E6F7G8H9J0KABCD",
      "application_id": "app_demoApplication1",
      "amount": "5.000000",
      "currency": "USD",
      "timestamp": "2026-04-17T03:10:00Z"
    },
    {
      "event_id": "earning:019ca111-1111-4111-8111-000000000002",
      "event_type": "earning_available",
      "earning_id": "019ca222-2222-4222-8222-222222222222",
      "sequence": 2,
      "conversion_event_id": "evt_01J0AONCONVERSION000001",
      "offer_id": "ao_01HX2B3C4D5E6F7G8H9J0KABCD",
      "application_id": "app_demoApplication1",
      "amount": "5.000000",
      "currency": "USD",
      "timestamp": "2026-04-18T03:10:00Z"
    }
  ]
}
```

| Event | Meaning |
| --- | --- |
| `earning_confirmed` | The conversion has been confirmed: acknowledged singly (Provider `action=confirm` or Partner portal) or with its monthly statement. |
| `earning_available` | The earning has become available for payout. |
| `earning_paid_out` | AON has paid out this earning in full; this does not certify receipt in the developer's bank account. This state is terminal: AON does not register further earning status events for it. |
| `earning_rejected` | The earning was rejected by the merchant, reversed, or marked refunded in a review. |

Earning event objects have this exact field order. Optional fields are omitted, never null:

```text
event_id, event_type, earning_id, sequence, conversion_event_id,
offer_instance_id?, offer_id, application_id, placement_id?, amount, currency,
reason?, sub_id?, sub_id_2?, sub_id_3?, sub_id_4?, sub_id_5?, timestamp
```

| Field | Meaning |
| --- | --- |
| `event_id` | `earning:` followed by the immutable outbox UUID; unchanged on retry. |
| `event_type` | One of the four earning event names above. |
| `earning_id` | Lowercase hyphenated settlement UUID, identical to the Earnings API id. |
| `sequence` | Positive JSON integer increasing within this earning; gaps are allowed. |
| `conversion_event_id` | The originating conversion's event id, even if its webhook was never delivered. |
| `offer_instance_id` | Optional. The originating conversion's `offer_instance_id`, rendered by the conversion-event rule; every earning event of that conversion carries the same value. Not unique. |
| `offer_id` | The Earnings API Offer identity; canonical resolution may differ from the conversion's Offer id. Join events using `conversion_event_id`. |
| `application_id` | Developer Application id. |
| `placement_id` | Optional placement identity. |
| `amount` | Net earning in USD, including review adjustments, as a signed decimal string with exactly six fractional digits; rejection carries the last observed live amount, or the original amount when none was observed. |
| `currency` | Always `USD`. |
| `reason` | Required only for `earning_rejected`; forbidden on the other earning branches. |
| `sub_id`, `sub_id_2` … `sub_id_5` | Optional. The originating conversion's attribution slots, rendered by the same rule as the conversion event (leading and trailing whitespace removed; omitted when empty, never null). Present on every earning branch, including `earning_rejected`, even when the conversion event was never delivered. |
| `timestamp` | Business time of this state, RFC3339 seconds in UTC (`...Z`); not a sorting key. |

Earning amounts retain their existing cent precision and are rendered with six fractional digits (for example `"5.000000"` or `"4.200000"`).

The `reason` closed set is `merchant_cancelled`, `duplicate`, `invalid_order`,
`fraud`, `returned`, `reversed`, or `refund`; operator free text is never sent.
Conversion-only fields (`event_name`, `aon_click_id`) are forbidden in earning event objects.

Use `(application_id, event_id)` for deduplication. Track the largest `sequence`
per `earning_id` for the latest state; delivery can be duplicated or arrive out
of order, also among the elements of one request, and timestamps need not increase. Do not add the amounts of these
snapshots together. Amounts can differ between events because of review
adjustments or USD rounding (even by one cent); use the amount of the earning
event with the largest sequence. If an adjustment and rejection occur between
two observations, the rejection may carry the amount before the adjustment.
In rare cases a rejection is withdrawn and the earning continues.

Receivers that credit their own end users by `sub_id` should key credits by
`earning_id`: record the amount already credited for that earning, and on
`earning_rejected` reverse only the amount already credited. A rejection can
arrive for an earning that was never credited, or whose conversion event was
never received; then nothing is reversed. If a later event with a larger
`sequence` returns the earning to a non-rejected state, credit it again. When
the conversion carried no `sub_id`, the slots are absent; the slots are only
populated when the developer passes `sub_id` values on the click link.

Each event has an independent subscription. The first earning subscription
establishes a baseline at the configuration transaction's commit time: existing
states are not replayed. Reopening subscriptions after all four were off also
establishes a baseline; changes while all were off are not backfilled. While any
earning event is enabled, all earning status changes are observed, but only
currently subscribed events are registered. Opening another switch does not
rebuild that baseline. Disabling a switch stops new event registration; already
registered events continue delivery. Skipped registrations may consume sequence
numbers. A risk freeze emits no earning event. Available may return to confirmed;
unsubscribed intermediate states are not guaranteed to arrive.

## 12. Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-11-21 | In place, additive (RFC-0027, amends RFC-0023): the actual commission pair of section 2.3 is accepted for a CPS Goal under either frozen `dedup_strategy`. With `first`, the first qualifying conversion keeps its commission and later ones are ignored; with `all`, an explicit business identity is still required. Parameters, response envelope, reason codes, JSON Schema, types, fixtures and examples are unchanged. |
| 1.0 | 2026-11-17 | In place, additive (RFC-0026, amends RFC-0022 and RFC-0024): the test delivery of section 5.2 can carry one event of any of the five current event types, not only `conversion`, and the Developer Portal can send a flow simulation of two or three test deliveries: the first request carries a `conversion` event followed by an `earning_confirmed` event, each later request one earning event, linked by `conversion_event_id`, one shared `earning_id`, and increasing `sequence`. Every test delivery still carries `X-AON-Test: true`, is sent once, is never retried, and creates no conversion, earning, or settlement. Headers, signing string, event objects, JSON Schema, and fixtures are unchanged. |
| 1.0 | 2026-11-16 | In place (RFC-0025, amends RFC-0024): AON waits at most 30 seconds, instead of 10, for the response to each attempt (section 8.1), whatever the number of events in the request; the test delivery of section 5.2 follows the same limit. A receiver that already answers within 10 seconds is unaffected. Headers, payload, signing string, JSON Schema, fixtures and the five-attempt ladder are unchanged. |
| 1.0 | 2026-11-16 | BREAKING, in place (RFC-0024): the Agent callback body is a delivery envelope `{"delivery_id":"…","events":[…]}` carrying 1 to 100 event objects of one Developer Application, in place of a single event object. Each event object keeps its fields, order, and bytes. `delivery_id` identifies one HTTP request, is new on every request including retries, is for troubleshooting only, and MUST NOT be used for deduplication; receivers MUST ignore unrecognized top-level envelope members and handle each element by its own `event_type` without assuming one type or any order. `AON-Protocol-Version` stays `1.0`; headers, signing string (over the whole raw body), HMAC, 2 MiB bound, 10-second timeout, and the five-attempt ladder are unchanged. A 2xx acknowledges every event in the request; otherwise each event is retried, with unchanged event objects and no guarantee on how later requests are composed. Receivers deduplicate only by `(application_id, event_id)`: the raw-body digest record and the 409 answer for a recorded key with a different body are withdrawn, and a duplicate event is skipped while the request still returns 2xx. What AON freezes at enqueue is each event object; the envelope is assembled at send time. A test delivery is an envelope with one `conversion` event. The JSON Schema root is the envelope and the event branches move to `$defs.event`; single-event vectors are retained and envelope vectors added. Receivers that parse the body as one event object must change before they receive this revision. |
| 1.0 | 2026-11-16 | In place, additive (RFC-0022): section 5.2 defines the test delivery a Developer triggers from the Developer Portal. It carries one extra request header, `X-AON-Test: true`, which is outside the signing string; no other callback delivery carries it. A test delivery is sent once, is never retried, and creates no conversion, earning, or settlement. Payload structure, JSON Schema, and fixtures are unchanged. |
| 1.0 | 2026-10-26 | In place (RFC-0021, amends RFC-0016 and RFC-0014): added `action=confirm` (section 3.6) with results `acknowledged`/`already_acknowledged` and reasons `ACKNOWLEDGED`, `ALREADY_ACKNOWLEDGED`, `ACK_*`; reversal now follows conversion stage (section 3.5): an acknowledged or invoiced conversion yields `disputed`/`already_disputed` (`REVERSAL_DISPUTED`, `REVERSAL_DISPUTE_EXISTS`) instead of a rejection, with new rejections `REVERSAL_ITEM_HELD`, `REVERSAL_INVOICE_PAID`, `REVERSAL_ALREADY_ADJUDICATED`, `REVERSAL_DISPUTE_UNAVAILABLE`; `REVERSAL_WINDOW_CLOSED` narrowed to settled/paid-out settlements; `earning_confirmed` redefined as conversion confirmed (single acknowledgement or monthly statement). Event names and fields are unchanged. |
| 1.0 | 2026-10-15 | In place (RFC-0020): conversion and earning bodies carry optional `offer_instance_id` immediately before `offer_id`; receivers MUST ignore unrecognized top-level members and AON MAY add optional members within 1.0; BREAKING for closed receivers that predate this revision (for example AON SDK ≤ 1.0.3); bodies without the value are byte-identical. |
| 1.0 | 2026-10-13 | BREAKING, in place (RFC-0017): earning bodies carry optional `sub_id` … `sub_id_5` between `reason?` and `timestamp`, copied from the originating conversion by the conversion-event rule; closed receivers must accept them; earning bodies without `sub_id` are byte-identical. |
| 1.0 | 2026-10-12 | Current v1.0 Agent conversion and earning webhook `amount` values are signed USD JSON strings with exactly six fractional digits; signed bytes change where the prior numeric amount was used. |
| 1.0 | 2026-10-08 | Provider intake revised in place (WS-54): `GET /v1/postback/{partner_id}` with query parameters is the only Provider binding, defined by the authoritative parameter table (section 2.3) with `aon_click_id` as the recommended anchor; the JSON body lane selected by `AON-Protocol-Version` (`0.2`/`0.3`/`1.0`) is retired with `410 postback_json_lane_retired` and the Provider JSON Schema is deprecated. Added Goal conversion reversal (`action=reversal` + `reason`): location by anchor + `event_name` + same-kind business identity (required for `dedup_strategy=all`), whole-conversion only, reversible until the Partner confirms the statement (`REVERSAL_WINDOW_CLOSED` after), same IP policy as conversions, once per conversion; new results `reversed`/`already_reversed` and reasons `REVERSED`, `ALREADY_REVERSED`, `REVERSAL_TARGET_NOT_FOUND`, `REVERSAL_TARGET_AMBIGUOUS`, `REVERSAL_WINDOW_CLOSED`, `INVALID_REVERSAL_REASON`, `invalid_action`. Developers learn of a reversal through the earning-status `earning_rejected` event (RFC-0014). |
| 1.0 | 2026-10-01 | Agent conversion webhook payload revised in place: `aon_tracking_id` replaced by optional `aon_click_id` (`aci_` click id), `agent_id` replaced by `application_id`, optional `placement_id` added, `amount` redefined as Developer expected net earning in USD with `currency` always `USD` and both always present, field order pinned, and receiver idempotency keyed by `(application_id, event_id)`. |
| 1.0 | 2026-08-29 | Promoted the bidirectional canonical contract with exact `1.0` selection while preserving closed Provider JSON, shared Goal/identity/revenue semantics, event-level Agent wire version, four required security/control headers, exact-byte HMAC verification, 2 MiB bound, keyring/time/idempotency rules, and the fixed retry behavior. |
