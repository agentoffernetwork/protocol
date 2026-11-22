# OfferProvider API

> **Current stable contract**

Provider request reuses the Query request shape and requires `request_id`.
Provider success returns Partner supply Offers; AON resolves source identity,
evaluates Partner-only rules, and creates the public Query response. Provider
errors use the existing uppercase `code`, `message`, `data`, `extra` envelope (`BAD_REQUEST`,
`UNAUTHORIZED`, `FORBIDDEN`, `RATE_LIMITED`, `INTERNAL_ERROR`). HMAC, nonce and
transport metadata remain headers, not public body fields.

## Version selection

A Partner with `credentials.protocol_version: "1.0"` receives
`AON-Protocol-Version: 1.0`. The Partner response must use the same contract.
Missing or different selectors fail closed; AON does not silently downgrade an
attempted dispatch.

## Request and authentication

The request body is exactly
[`offer-provider-request.json`](https://github.com/agentoffernetwork/schema/blob/main/v1.0/json-schema/offer-provider-request.json).
It shares all Query business fields, including current-turn intent,
bounded context, structured signals, constraints, `force_offer`, and
`response_options.thinking_mode`; `request_id` is required only for the
Provider channel. The viewer's `context.user_profile` (location and verified
age) is never forwarded: AON applies it before calling a Provider, and a
Provider request carrying it is invalid.

`intent.content` may combine at most one text item with at most four image
items, and must contain at least one item. An image item is
`{ "type": "input_image", "image_url": "https://example.com/product.jpg" }`
or uses the same `image_url` field for a
`data:image/<subtype>;base64,<data>` URL. Each base64 data payload supports at
most **524288 characters (512 × 1024)**, excluding the prefix. Image-only
requests are valid. See [Query image input](query-api.md#request) for a
complete example of both forms. Providers that validate requests must use the
updated v1.0 Query schema so text and images are accepted together; the wire
version remains `1.0`.

The request uses `POST` and JSON. `AON-Protocol-Version: 1.0` is required for
an explicit Provider profile. HMAC key id, timestamp, nonce, signature,
and optional `X-AON-Test: true` remain transport headers. The signature covers
the exact UTF-8 JSON body sent over the wire; Providers must not reserialize
the body before verification.

### Authentication

| Header | Requirement | Meaning |
|---|---|---|
| `X-AON-Key` | Required | Partner-issued key id identifying AON |
| `X-AON-Timestamp` | Required | Unix epoch seconds as ASCII decimal |
| `X-AON-Nonce` | Required | Unique request nonce; UUIDv4 recommended |
| `X-AON-Signature` | Required | Lowercase hexadecimal HMAC-SHA256 |
| `AON-Protocol-Version` | Required | `1.0` |
| `X-AON-Test` | Optional | Authoritative test-mode signal when `true` |

The signing input is exactly:

```text
METHOD + "\n" +
PATH + "\n" +
BODY + "\n" +
TIMESTAMP + "\n" +
NONCE
```

- `METHOD` is uppercase ASCII and is `POST` for this contract.
- `PATH` is the request path without host or query.
- `BODY` is the exact UTF-8 JSON body transmitted on the wire.
- `TIMESTAMP` and `NONCE` exactly match their request headers.
- There is no trailing newline.

The Provider selects the secret identified by `X-AON-Key`, computes
`HMAC-SHA256(secret, signing_input)`, encodes lowercase hex, and compares in
constant time. It rejects timestamps outside ±300 seconds. A Provider should
retain `(key, nonce)` for five minutes and reject replay; a declared stateless
integration may omit nonce storage but must still enforce timestamp and HMAC.

`X-AON-Test: true` is authoritative when present. If it disagrees with
`body.test_mode`, the header wins. Test requests must not create production
billing or settlement effects.

## Response

The response is exactly one branch of
[`offer-provider-response.json`](https://github.com/agentoffernetwork/schema/blob/main/v1.0/json-schema/offer-provider-response.json):

- **Success:** the Partner supply envelope with an exactly matching
  `request_id`, `protocol_version: "1.0"`, `language`, and `offers` from
  `offer-partner-schema-v1.0.json`.
- **Error:** `{code,message,data,extra}` with a closed uppercase error code.

A success response is not wrapped in the hosted API envelope. Each Partner
Offer requires stable `source_offer_id` in the identity namespace configured
for that integration. It must not contain AON-owned `offer_id`,
`offer_instance_id`, `match_reason`, `offer_info.min_age`, or
`offer_info.commercial.display_price`. Providers may supply the current selling price
in `commercial.price` and the pre-discount price in `commercial.original_price`. The display-price and `min_age` fields
are owned by the AON public projection, not the Provider supply carrier; their presence
causes the complete Provider response to fail structural validation. AON resolves
`owner Partner + identity namespace + source_offer_id` to canonical `offer_id`,
evaluates `targeting` and `conversion_rule`, and then creates a public Offer
with a fresh dispatch identity and any permitted match explanation.

`entity`, optional `listing_source`, and `action` retain their separate Offer
meanings. Provider-private freshness, supply lineage, affiliate, or mapping data
other than the declared source identity must not appear in the response.

### Registered supply profiles

The Partner Offer in a success response may carry an optional closed
`offer_info.details` envelope from the v1.0 Supply Offer Profile Registry. The
only registered names are `flight`, `hotel_rate`, and `game`. Profile facts, observed
`commercial.price.tax_status`, and `commercial.quote` are accepted on this
supply carrier when they meet the Offer semantic rules. A later Generic Hosted Query or MCP response may retain these registered
profile facts, including for a non-real-time request, subject to the same
profile validation. Details alone do not establish live execution. Typed Flight Query has its
own required detail projection described below.

Flight Providers send endpoint `local_at` values in each airport's local clock
using `YYYY-MM-DDTHH:mm:ss`, without offsets, and include positive
source-provided `duration_minutes` for every segment. A Provider must not infer
airport timezone data solely to construct the payload.

When a Hotel Provider offers only a one-night starting price, it
uses `hotel_rate` with `reference_starting_nightly` and omits `stay` and `room`
entirely. The `book` action remains a source jump and is not a guarantee of
dates, room type, inventory, or a total price.

Provider adapters may use private freshness, mapping and supply lineage data
internally, but those fields must not leak into the Partner supply payload or
the later public response. The public Offer projection is produced by AON and
uses the Query response shape, including the semantic separation of `entity`,
`listing_source` and `action`.

AON may derive one response-scoped `commercial.display_price` only after it has
accepted the Provider supply Offer. The Provider does not select the target
currency and does not submit the converted amount.

When a Provider sends `listing_source.logo`, it must be an explicit absolute
HTTPS URI no longer than 2048 characters; non-ASCII components must be
percent-encoded. Invalid, relative, HTTP, non-string,
or oversized Logo values reject the complete Provider response before adapter
processing; the adapter must not strip the value and continue. Providers must
not infer the field from entity, action, or material data.

## Typed Flight Provider queries

Provider requests reuse the [typed Flight Query](query-api.md#typed-flight-query)
request and its exact hard constraints. Typed Provider success MUST carry
closed `flight_search` execution metadata (`query_kind`, `status` with
`complete` or `partial`, and RFC3339 batch collection `fetched_at`) and only Flight Partner Offers with
explicit matching price_basis. Generic requests MUST NOT carry flight_search
in responses. A Provider aggregating upstreams may return partial only if at
least one source completes; a sole upstream failure requires the error envelope.
An outer Query retains Provider execution status internally; its public
success response does not expose `flight_search` or replacement metadata.
`complete` means every selected capable source completed; `partial` requires
at least one completed source and at least one failure, timeout or unusable
candidate source. `query_kind` must match the request. `fetched_at` records
batch collection completion, not quote observation or expiry.
Provider request_id is mandatory and must equal the response request_id.

The complete paired request is required for semantic validation, including
empty results; the shared city evidence, traveler composition, calendar date,
marketing airline, cabin, connection and nonstop rules apply. When present,
`airLine` must match the `marketing_carrier.code` of every segment across all
legs. `nonstop_only: true` requires exactly one segment per leg without
consulting segment `stops`, which retain independent source-fact validation.
Provider never returns empty_reason,
alternative_offers, public offer_id/offer_instance_id or display_price. Supply
source_offer_id identity remains unchanged. The same uppercase Flight error
code/kind mapping and producer responsibility apply; errors are not success
payloads. See [Flight price and itinerary facts](offer-field-semantics.md#flight-price-and-itinerary-facts)
for conditional travelers/quote, durations, stop evidence and same-fare free
baggage inclusion. Protocol support
is not certification that any deployed Provider implements real-time Flight.

## Implementation vectors

- [HMAC signing vectors](https://github.com/agentoffernetwork/examples/blob/main/v1.0/http/offer-provider/hmac-signing-cases.md)
- [Provider request example](https://github.com/agentoffernetwork/examples/blob/main/v1.0/http/offer-provider/request.json)
- [Provider success example](https://github.com/agentoffernetwork/examples/blob/main/v1.0/http/offer-provider/success.json)
- [Provider request schema](https://github.com/agentoffernetwork/schema/blob/main/v1.0/json-schema/offer-provider-request.json)
- [Provider response schema](https://github.com/agentoffernetwork/schema/blob/main/v1.0/json-schema/offer-provider-response.json)

## Flight display-name extension

Flight segment endpoints optionally carry `city_code` and `city_name`;
`marketing_carrier` optionally carries `name` alongside required `code`.
Use translated source city and marketing-airline names, not airport labels or
operating-airline names. Preserve codes; omit unavailable names. These fields
are available on Public/Partner Offers, Provider success and Query/MCP details.
See [Flight display-name semantics](offer-field-semantics.md#flight-city-and-marketing-carrier-display-names)
for the explicit whitespace rule, content-language omission policy and reader-first
rollout under the unchanged exact v1.0 selector. Response city facts do not
replace trusted airport-city membership for typed Query matching.

## Offer type and listing source constraint support

Provider requests reuse the canonical Query constraints, including optional
`offer_types` and `listing_source_names`; Query Helper patches use the same
allowed fields. See [Query constraint semantics](query-api.md#offer-type-and-listing-source-constraints)
for the five public OfferType values, source-name ASCII comparison, OR/AND
composition, original-string uniqueness, and omitted/nonempty/empty-array states.
A Provider claiming support MUST honor enabled constraints against final public
Offer values. Missing or invalid public values cannot satisfy an enabled filter;
a valid unknown name is not permission to remove the filter. `force_offer` and
other selection paths cannot relax it.

The exact `1.0` selector does not advertise this extension's capability. Older
strict Providers may reject the new keys. Confirm support before transmitting
these fields; this specification adds neither capability negotiation nor an
automatic retry/field-stripping fallback. This protocol-source update does not
implement Provider adapters or downstream filtering. Explicit `[]` controls
AON's same-dimension filtering/inference for the request; it does not control a
third party's internal search algorithm or guarantee complete remote inventory.
