# Query API

> **Current stable contract**
>
> The stable v1.0 canonical line uses wire version `1.0`. Each API, MCP,
> Provider, and Host deployment publishes its own endpoint, access, and
> conformance details.

## Version negotiation

Only the exact request header `AON-Protocol-Version: 1.0` selects the stable
v1.0 contract. A conforming response echoes `AON-Protocol-Version: 1.0`, carries
`protocol_version: "1.0"` in its JSON body, and sends
`Vary: AON-Protocol-Version`. Offer payload structure and field constraints are
defined by the v1.0 Offer schemas and semantic validator; payload fields do not
participate in transport version negotiation.

The selector is mandatory. Missing values and every value other than exact
`1.0`, including historical, range, and approximate values, return
`unsupported_protocol_version`. A conforming v1.0 implementation does not
silently fall back or reinterpret a request. A future protocol line must publish
its own version namespace policy before it can be selected.

## Request

The request carries the current user intent, not a complete conversation log.
`intent.content` is the user's current text and/or image input. `intent.provenance`
distinguishes an explicitly expressed intent from a bounded inference. The
optional `context.session` carries only a previous request id and a short list of
recent topics. Recent topics are mapped to offer categories and may boost ranking
when a recalled offer overlaps those categories; they do not change recall.

`intent.content` MUST contain at least one item, with at most one `input_text`
item and at most four `input_image` items. Text is a single line of 1–200
characters. Image-only requests are also valid. Each image uses the existing
`image_url` field with either an HTTP(S) URL or a
`data:image/<subtype>;base64,<data>` URL. The base64 data payload supports at
most **524288 characters (512 × 1024) per image**, excluding the data URL
prefix. No separate `image_data` field is defined.

For example, the following `content` combines text with both image forms:

```json
[
  { "type": "input_text", "text": "Find a bag like this" },
  { "type": "input_image", "image_url": "https://example.com/bag.jpg" },
  { "type": "input_image", "image_url": "data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7" }
]
```

`intent.origin` is an array of `{ kind, id }` references. Consumers deduplicate
by `kind + id`, retain at most three entries, and do not evict older entries when
the limit is reached. Long-term profiles and raw chat transcripts are not part of
this public request.

The optional `context.user_profile` carries only viewer context used for Offer
targeting. `location_ids` lists one to ten
[AON Location Registry](location-targeting.md) ids, most specific first;
`country` is an uppercase ISO 3166-1 alpha-2 code. When `location_ids` resolves
to a registry location, it takes precedence and its country supersedes
`country`; otherwise `country` is used. Both may be omitted, in which case the
runtime may derive location from deployment signals. Clients populate these
fields from device, account, or network signals, never by inferring them from
`intent.content`.

`verified_age_over` is an integer from 13 through 120 asserting that the
integrator has verified the viewer is at least that age. It is a threshold, not
the viewer's actual age or date of birth, and must come from a real
verification process. An Offer rule with `eligibility.min_age` fails when this
value is below `min_age`. When the field is omitted, age is not evaluated and
`min_age` does not restrict the request. The assertion can only narrow results,
never unlock an Offer that an unverified request would not receive. No other
profile attribute is accepted.

`force_offer` defaults to `false`. When true, it permits the runtime to select a
qualified fallback Offer if the exact query has no match. It never bypasses
eligibility, freshness, sensitive-category, or action gates.

`response_options.thinking_mode` defaults to `true`. When false, the response
omits `offers[].match_reason`; when true, `match_reason` may contain a concise,
user-facing explanation and must not expose internal chain-of-thought or private
ranking data.

The optional `pagination` object requests a page size and continues a previous
result with an opaque cursor; see [Pagination](#pagination).

The request does not declare a target display currency and does not define
`response_options.price_currency`. Intent parsing, session preferences, and
target-currency selection are implementation-owned inputs to the response, not
a second public request contract.

### Offer type and listing source constraints

`constraints.offer_types` and `constraints.listing_source_names` are optional
hard-filter arrays. `offer_types` accepts only the existing public OfferType
values: `physical_product`, `digital_goods`, `content`, `online_service`, and
`offline_service`. It tests the final public `offer_info.offer_type`, not an
internal product classification. `listing_source_names` tests the final public
`listing_source.name`, not `entity.name`, an action hostname, a Provider id, or
`listing_source.kind`. There is no `listing_source_kinds` request field.

Each source-name item MUST contain 1–160 Unicode code points before
normalization. For comparison, trim only ASCII whitespace U+0009–U+000D and
U+0020 from both ends, then fold only ASCII `A`–`Z` to `a`–`z` on both the request
name and the public Offer name. A name empty after this trim is invalid. All
other characters remain exact: no Unicode case folding, Unicode normalization,
translation, alias expansion, substring matching, or platform-family expansion.
A nonbreaking space is not ASCII whitespace. Thus `" Example Travel "` and
`"example travel"` match the same name, but `"Example"` does not.

Both arrays reject `null`, non-array values, invalid items, and exact duplicate
original strings (`uniqueItems`). Distinct original strings that normalize to
the same source name are accepted and have set semantics. Invalid input uses the
existing `BAD_REQUEST` contract. A syntactically valid but unknown source name
remains an enabled constraint; it MUST NOT be silently dropped or converted to
an alias. If nothing matches, use the ordinary no-match outcome.

Values within each array are OR alternatives. Enabled dimensions are ANDed with
one another and with the existing category and excluded-category constraints.
Missing, unknown, invalid, or omitted public Offer values cannot satisfy an
enabled filter. Source validity is determined by the existing public Offer
projection rules; this extension does not make a private or invalid source
public or alter those rules.

| Request state, independently for each new field | Meaning |
| --- | --- |
| Omitted | Preserve existing behavior, including any existing inference for that dimension. |
| Nonempty array | Apply the explicit filter and override same-dimension inference. |
| `[]` | Clear AON's filter for that dimension and prevent same-dimension inference from reintroducing it for this request. |

An explicit empty array does not remove unrelated eligibility conditions or
control a third-party Provider's own search algorithms. Implementations claiming
support MUST preserve these hard constraints through ordinary selection,
`force_offer`, alternatives, local and remote candidates, placement/Catalog/Browse,
and supported typed/vertical Query paths. This is a conformance requirement,
not a claim that those runtime paths have been implemented by this protocol
source change. It does not promise exhaustive third-party inventory recall.

This extension retains the exact `AON-Protocol-Version: 1.0` selector. Existing
strict implementations of that same protocol line may reject the new keys;
version selection alone does not prove support. Callers MUST confirm deployment
or Provider support before sending them. These protocol artifacts do not upgrade
services, SDKs, MCP, indexes, or third-party implementations, and do not authorize
automatic retries that remove the constraints. Payload validation checks input
shape and semantic validity; it does not certify runtime matching behavior.

## Response

Every response has `request_id`, `protocol_version`, `language`, and `offers`.
Offers can be empty. For requests without `intent.details`, when `offers` is empty, `empty_reason` is required and uses one of:
`frequency_capped`, `below_relevance_threshold`, `scene_suppressed`,
`no_material`, or `consent_missing`. When a main Offer is returned, `empty_reason`
is omitted.

Returned Offers are ordered by descending selection priority for this request.
The ordering is meaningful only within the response and is not stable or
comparable across separate requests. When several empty-result causes apply,
the canonical precedence is `consent_missing`, `scene_suppressed`,
`frequency_capped`, `no_material`, then `below_relevance_threshold`.

The normative meaning of every returned Offer and response-envelope property is
defined in [Offer and Query Response Field Semantics v1.0](offer-field-semantics.md).
The published JSON Schema `description` annotations are the authoritative
field-level contract; this API specification defines cross-field and transport
behavior.

Without `intent.details`, `offers[]` may include existing registered
`offer_info.details`, including on non-real-time requests. Supplied details MUST
validate against their registered Offer profile, together with that profile's
required current price, `tax_status`, and quote facts. Omission remains valid
when no profile is returned. Details do not imply a live lookup and do not
require a typed request or execution metadata. The response-owned
`offer_info.commercial.display_price` remains available. The only v1.0 selector
remains `AON-Protocol-Version: 1.0`, and the Offer marker remains `"3.0"`.
Runtime support requires separately certified deployment evidence.

### Optional alternative Offers

In the Generic branch only, after the complete existing main Query path has finished, an empty `offers`
may be accompanied by `alternative_offers`. This optional response field does
not change the request. In particular, a successful `force_offer` fallback
remains in main `offers`; it is not moved into the alternative list. Main
Offers and alternatives are mutually exclusive. `empty_reason` continues to
describe the empty main result, even when alternatives are present.

When present, `alternative_offers` is a non-null array of **1–3** closed items:

| Field | Contract |
| --- | --- |
| `basis` | Required; initially only `regional_popularity`. |
| `selection_reason` | Required request-specific explanation, in response `language`, of why this alternative was selected rather than a direct match. |
| `offer` | Required complete current Generic Query Offer projection, without `match_reason`. |

`selection_reason` contains 1–500 Unicode code points and at least one
non-whitespace character. Whitespace is the ECMAScript `\s` set; length is not
UTF-16 code units or bytes. No trimming or normalization is implied. The reason
must truthfully disclose the current selection basis, not claim a direct match
to the original query, and must not expose private ranking data or internal
chain-of-thought. `thinking_mode=false` does not remove this required disclosure.
Alternative Offers must not contain `match_reason` in either thinking mode.
Static Partner/provider `offer_info.recommendation_reason` may remain on the
Offer, but cannot replace the request-specific `selection_reason`.

Items must be unique by stable `offer.offer_id` (UUID case variants identify
the same Offer), even if their `offer_instance_id` or explanation differs.
Do not merge alternatives into main `offers` or main-result counts. Omit the
whole field when no suitable alternatives exist or the alternative branch
fails; `null` and an empty array are invalid substitutes for omission.

Alternatives are permitted only with `below_relevance_threshold` or
`no_material`. They are forbidden with `consent_missing`, `scene_suppressed`,
or `frequency_capped`; all five meanings and their precedence remain unchanged.
The producer must evaluate the **real internal causes and global gates** before
selecting alternatives. A public reason can collapse several internal causes:
`below_relevance_threshold` alone is not authorization to bypass consent,
scene, frequency, or other eligibility restrictions.

`regional_popularity` requires genuine, current popularity evidence for the
user's same country and qualified inventory. The producer must not infer a
country from response `language`. Unknown country, no applicable popularity
list, or no qualified candidate requires omission. Only natural-language
relevance may be relaxed: explicit included and excluded categories, budget,
other explicit exclusions, eligibility, freshness, sensitive-category, and
action gates still apply. Cross-category alternatives are allowed only when
there is no explicit included-category restriction, and must still respect
excluded categories. A `no_material` main result does not excuse an alternative
from having usable action and presentation resources.

Catalog/placement-scoped queries, Browse pagination exhaustion, and the public
test sandbox must not trigger global-popularity refill. In paired validation,
a request carrying `placement_id` or `test_mode=true` forbids alternatives;
internal routing and Browse state remain producer obligations. Validation
without the request cannot certify entry-point eligibility.

The nested Offer retains the existing dispatch identity, action, attribution,
and display-price contracts; it does not admit supply-only `details`, `quote`,
or `price.tax_status`. Returning an alternative is not proof of actual display
and creates no new charging event. `engagement` is unchanged, and Hooks still
reference **main `offers` only**, never alternatives.

JSON Schema and semantic validation prove payload constraints, not real
popularity, country, eligibility, internal gates, or the truth/language of an
explanation. Those require deployment evidence. The
[alternative Query example](https://github.com/agentoffernetwork/examples/blob/main/v1.0/http/offer-query-alternative-offers.json)
is synthetic contract data, not runtime evidence.

This extension stays on exact v1.0 through the next unused protected rN; the
Offer document marker remains `"3.0"`. Existing responses without the field
remain valid. **Old closed readers may reject the new field; permissive readers
may discard it.** Consumers must upgrade and certify reading before producers
enable emission. Canonical publication does not certify deployment support;
service, SDK, and Agent adaptation is separate implementation work.
`force_offer` remains supported under its existing rules; any later retirement
requires a separate decision after capability rollout and caller migration.

### Response display price

`offer_info.commercial.price` carries the current selling price. Its optional
sibling `original_price` carries the pre-discount price in the same object format.
The currency overlay below applies only to the current selling price.

Each returned Offer may contain one optional, closed
`offer_info.commercial.display_price` object with exactly string `amount` and
`currency`. It is generated for the current Query response; Partner Offers and
OfferProvider success Offers must not supply it. When present it requires a
current `commercial.price`, uses a different currency, and follows the same
canonical decimal grammar and zero-value class as that current price.

The normative consumer rule is:

```text
effective_display_price =
  display_price exists
    ? { ...price, amount: display_price.amount, currency: display_price.currency }
    : price
```

Only `amount` and `currency` are overlaid. Existing `price.unit` and any
available `price.tax_status` retain only their source-price meaning. The
Generic Query may carry profile-valid `tax_status`; consumers must not infer
a missing tax state. Only complete absence permits fallback to `price`. If
`display_price` is present but null, partial, malformed, same-currency, or
otherwise invalid, the response violates the contract and must not be silently
rendered using the fallback branch.

`display_price` is a response-scoped presentation value. It is never a
checkout, settlement, or transaction-authoritative price. The original
`commercial.quote.observed_at` and `valid_until` do not establish
display-price or FX freshness. The wire object intentionally provides no FX
source, FX observation time, rounding method, or validity evidence. Consumers
must not infer that a conversion is correct or current.

`engagement.refinements` helps narrow the current request and carries a short
`label`, an optional `speak` suggestion, and an item-level `query_helper`.
`engagement.followup_topics` helps the user explore a related direction and
carries a `label`, `basis`, confidence score, and item-level `query_helper`.
v1.0 does not define a top-level
`engagement.query_helper`, generic `next_actions`, or `decision_factors`.

`query_helper.request_patch` is a constrained non-destructive partial update limited to
`intent.signals`, `constraints.category_ids`,
`constraints.excluded_category_ids`, `constraints.offer_types`, and
`constraints.listing_source_names`. Omitted members remain unchanged, objects
merge recursively, arrays replace prior arrays, and `null` is invalid rather
than a removal instruction. User-provided conditions from the current turn win
over conflicting suggested values. The merged request is validated again before
it is sent. An explicit empty array clears its constraint list; for the two
new filters it also suppresses same-dimension inference for that request.

`followup_topics` are ordered by descending `confidence`. Confidence is
comparable only among follow-ups in the same response from the same producer; it
is not a calibrated probability or a cross-request score.

Every Hook identifies one main `offers` item with `subject_offer_id` and one prior
response with `baseline_request_id`. The baseline must equal the current
request's `context.session.previous_request_id`. Hooks report observed change
cues only; they do not register a watch or promise future notification.

## Pagination

Paging is opt-in. A request without `pagination` behaves exactly as before and
its response carries neither `has_more` nor `next_cursor`.

| Request member | Rule |
| --- | --- |
| `pagination.limit` | Optional integer `1..50`: the requested page size. When omitted, the deployment chooses its default page size. |
| `pagination.cursor` | Optional string of 1–2048 characters. Omit it for the first page; for every later page send the previous response's `next_cursor` unchanged. |

The public `pagination` object has no other members. In particular there is no
`offset`: cursor is the only way to page on v1.0. A hosted deployment that
nevertheless receives `offset` (`pagination.offset` or a top-level `offset`)
on a v1.0 request handles it as follows, before executing the Query:

- Ordinary recommendation Query (every placement except an Offer Wall):
  `offset` greater than 0, or any non-integer value, MUST be rejected with
  `400 BAD_REQUEST`; `offset: 0` is treated as the first page.
- Offer Wall placement: a deprecated `offset` MAY still be honoured for
  existing integrations; such a response then also carries the deployment's
  `extra.pagination` alongside `has_more` / `next_cursor`. New clients use
  `cursor`.
- `offset` together with `pagination.cursor` MUST be rejected with
  `400 BAD_REQUEST`.

Offset paging is otherwise a legacy 0.1–0.3 feature.

When the request carries `pagination`, the response carries:

| Response member | Rule |
| --- | --- |
| `has_more` | Boolean. `true` means a further page can be requested; `false` means this page ends the current Query, including an empty first page. |
| `next_cursor` | Opaque string of 1–2048 characters. Required when `has_more` is `true`; omitted when `has_more` is `false`. |

Both members are omitted when the request did not carry `pagination`.

### Cursor rules

- The cursor is opaque. Clients MUST NOT parse, construct, modify,
  concatenate, or depend on its internal structure or length, and MUST send
  `pagination.cursor` back exactly as received in `next_cursor`.
- A cursor is valid only for the Query that produced it. Continue with the same
  `placement_id`, `intent`, and `constraints`, and keep the caller-declared user
  identifier and `context.session_id` unchanged; changing any of them returns
  `400 INVALID_CURSOR`. Volatile viewer context such as device, language, or
  country may change between pages.
- Requesting the same cursor again (for example after a timeout) returns the
  same page position. Two cursors issued for the same position are not
  guaranteed to be byte-identical.
- Implementations MAY keep server-side state behind a cursor and MAY expire it;
  other cursors carry no expiry. No deployment configuration or secret is
  needed to use cursors.

### Pagination errors

Pagination failures use the existing `{code, message, data: {}, extra}` error
envelope. These codes are hosted Query codes, not OfferProvider codes; they are
not part of the portable `offer-query-error-v1.0.json` envelope.

| Code | HTTP | Meaning | Client action |
| --- | --- | --- | --- |
| `INVALID_CURSOR` | 400 | The cursor is malformed, has an unknown version, belongs to a different Query or result kind, or points outside the range the server issued. | Request the first page again without `pagination.cursor`. |
| `PAGINATION_EXPIRED` | 410 | The server-side state behind the cursor has expired or does not exist. | Request the first page again without `pagination.cursor`. |
| `BAD_REQUEST` | 400 | A hosted v1.0 ordinary recommendation request carried `offset` greater than 0 (nested or top-level), or any request carried `offset` together with `cursor`. | Drop `offset`; send the previous response's `next_cursor` as `pagination.cursor`. |

OfferProvider requests never carry `pagination`
(`offer-provider-request-v1.0.json` rejects it); AON owns paging across
Provider results.

## Offer boundaries

`entity` identifies the merchant, brand, provider, or publisher. Optional
`listing_source` describes where the user-facing listing information was observed
(for example a marketplace or official site). `action` is the executable
destination. The three fields are not interchangeable. `listing_source` is omitted
when it is missing required data, inconsistent with the entity, or
contains provider/affiliate/internal parameters.

AON responses do not carry `listing_source.observed_at`. The member is
deprecated: a Partner may still send it and AON discards it. Consumers MUST NOT
require it and MUST NOT show it to end users.

`listing_source.logo` is an optional explicit platform/site Logo, not a copy of
`entity.logo`, `action.payload.url`, or `material[]`. It must be an absolute
HTTPS URI of at most 2048 characters; non-ASCII components must be
percent-encoded. Consumers fall back to
`listing_source.name` when it is absent. Query projection removes only an
invalid optional Logo from trusted historical data; if `kind` or `name` is
invalid, it omits the entire source block.

## Runtime boundary

REST handler, Provider Adapter, fallback pool, `feedback`, `watches` persistence,
and MCP registration are deployment-owned implementation work. The v1.0
contract is adopted independently of runtime rollout: each deployment must
publish conformance evidence before accepting v1.0 traffic. Deployments that do
not support v1.0 return `unsupported_protocol_version`; canonical publication
alone is not evidence that a deployment accepts v1.0 traffic.

## Typed Flight Query

`intent.details` opts into the closed `{profile: "flight", data: {...}}`
request profile. Without it, existing Generic rules apply. No other Query
profile is admitted. A typed request MUST invoke capable sources for this
request; stored examples or unknown-age cached prices do not establish a live
search. Execution uses the existing synchronous response within an implementation-declared
finite deadline. Supplier task polling is an adapter detail and must finish or be
classified as a timeout within that deadline; this extension adds no asynchronous
response or later result updates. One Offer represents one
complete candidate itinerary, including connecting segments, price and action.

| `intent.details.data` field | Contract |
| --- | --- |
| `query_kind` | Required `reference_search` or `traveler_quote`; no inferred default. |
| `legs` | Required nonempty ordered array; each leg has `origin`, `destination`, and `departure_date`. |
| `legs[].origin`, `destination` | Closed `{kind: "airport" or "city", code: "AAA"}`; uppercase three-letter code; identical kind/code endpoints forbidden. Syntax is not registry verification. |
| `legs[].departure_date` | Explicit valid calendar date `YYYY-MM-DD` in the origin's local calendar; never default tomorrow. |
| `travelers` | Forbidden for reference search; required for traveler quote. Unique `adult`, `child`, `infant` groups with positive integer `count`. |
| `travelers[].ages` | Whole nonnegative years on the first leg's local departure date; required for child/infant, optional for adult; length equals count. |
| `travelers[].infant_seat_required` | Required boolean array for infant, same index as ages and same length as count; forbidden for other types. |
| `airLine` | Optional single two-character uppercase IATA marketing airline code (`[A-Z0-9]{2}`); every segment across all returned legs must have this exact `marketing_carrier.code`. Names, aliases, operating carriers and codeshare relationships do not satisfy a different marketing code. |
| `cabin_class` | Optional `economy`, `premium_economy`, `business`, `first`; every actual segment must match exactly. |
| `max_connections` | Optional nonnegative integer; each leg's `segments.length - 1` must not exceed it. |
| `nonstop_only` | Optional boolean; true requires exactly one segment per leg. Segment `stops` do not affect this constraint. |

Objects are closed. Existing `intent.signals.budget` remains the budget input;
there is no new maxPrice, locale, market or currency selector. `airLine` MUST
already be normalized to uppercase; validators reject lowercase input. Omission
adds no airline restriction. Code syntax does not establish registry membership.
Ordered legs express one-way, return and multi-city intent without a new
request `trip_type`. Cross-leg local dates need not be monotonic. Implementers
publish body-size and supplier limits and reject excess rather than truncating
legs or passenger counts. The protocol invents no universal passenger limit,
adult accompaniment ratio or age-category cutoff. A supplier needing birth
dates, unable to honor requested ticket categories under its actual age/seat
rules on any leg, or lacking whole-itinerary pricing MUST report unsupported
capability. Independent one-way prices cannot be added into a guaranteed
complete itinerary quote.

### Flight results and pairing

Public Query success MUST NOT carry `flight_search` or replacement execution
metadata. Source completion and collection timestamps are internal execution
facts. At least one capable source must complete for success; all participating
sources failing remains an error. The Provider contract retains its own
`flight_search` metadata for server-side orchestration.

Typed main `offers` MUST use the Flight projection, carry `offer_info.details`,
and explicitly declare `details.data.price_basis`: `reference` for reference
search (no travelers), `itinerary_total` for traveler quote (all requested
travelers and legs). Typed responses MUST omit `empty_reason` and
`alternative_offers`. `offers: []` means this request has no usable Offers to return; it does not
assert complete source or market coverage. Reference prices have unknown traveler
scope; they are not asserted per-person prices or party totals. Typed price
`unit` is absent or `one_time`. Current price, tax state and executable
`book` action must describe the same candidate. Public identity, attribution,
match_reason, and response-owned display_price rules remain applicable.

The conforming validation pipeline first validates request and response with
JSON Schema (for example AJV), then calls the corresponding pure semantic
validator with the complete request and trusted city evidence. Semantic helpers
do not replace structural validation or load an airport directory.
Semantic validation requires a complete paired request, including when the
response contains zero offers. The paired request selects strict typed Flight matching; returned details
are independently validated against their registered Offer profile, including
on ordinary requests. Neither validation depends on `flight_search`. Existing request_id correlation
rules apply. For every offer in a typed Flight response, legs must match request order and count; the
first departure and last arrival match endpoints, first departure local date
matches the requested date, and all segment marketing airlines, cabins and connection/segment-count limits
match. Airport endpoints match by code. City endpoints require trusted airport
directory or explicit supplier city-membership evidence; code syntax, prose,
URL parameters and self-reported response text are insufficient.

The local validation API accepts `evidence.airportCityCodes` as a mapping from
airport code to city-code arrays, supplied from independent trusted facts.
This is not a wire field or a new directory service. Missing city evidence
makes a candidate unverifiable, not a match. Travelers match types/counts and
per-type age/seat multisets, preserving requested ages without inventing adult
ages. `nonstop_only: true` checks only that every leg has exactly one segment;
omitted, empty and nonempty `stops` have no effect on this match. Stop source
facts retain their independent structure and validity rules. `force_offer`, ranking,
category signals and natural language cannot relax these conditions; hooks or
engagement request patches cannot delete or overwrite them.

### Flight errors and execution boundaries

Failures use the existing uppercase `{code, message, data: {}, extra}` envelope,
not the success schema. Portable protocol errors use the dedicated
`offer-query-error-v1.0.json` entry, sharing Provider error-envelope definitions.
This entry and `OfferQueryErrorV10` are not an exhaustive union of hosted
deployment errors. Deployment-specific errors (for example, placement/catalog
errors or transport version negotiation failures) retain their deployment-owned
codes and payloads and MUST be validated against that deployment's error
contract, not rejected or rewritten to fit this portable envelope.
`extra.flight_search_error` is closed `{kind, fields?}`; optional `fields` is a
nonempty array of JSON Pointers to input constraints.

| Outcome | Representation |
| --- | --- |
| Invalid or incomplete input | `BAD_REQUEST` / `invalid_query`; no supplier call. |
| No source can honor constraints or provide required matching facts | `BAD_REQUEST` / `unsupported_capability`; no silent Generic fallback. |
| All participating sources fail, time out or return unusable candidates | `INTERNAL_ERROR` / `upstream_failure`. |
| Some complete and some fail | Success with zero or more compliant offers; no execution metadata. |
| All selected capable sources complete with no match | Success with `offers: []`; no execution metadata. |

Typed BAD_REQUEST/INTERNAL_ERROR require this discriminator; any supplied kind
must pair with the corresponding code. Authentication, rate limits and policy
failures keep existing codes. Consent/scene/frequency rejection before querying
uses `FORBIDDEN` and an explanatory message, never fabricated complete/partial
or upstream_failure. Do not disclose supplier credentials or user IP. There is
no protocol retry, cached fallback, automatic downgrade or alternative refill.

Supply observation and expiry rules are described in
[Flight price and itinerary facts](offer-field-semantics.md#flight-price-and-itinerary-facts).
A real-time lookup does not lock price, inventory, booking or ticket issuance;
implementers remain responsible for actual calls, correct source evidence and
consistent actions. Validators cannot prove those external facts. Revalidation
may be needed before purchase. Each adapter must verify its source-specific
field meanings and capabilities before asserting public Flight facts.

### Compatibility and availability

This opt-in source contract retains exact selector `1.0` and Offer marker
`3.0`; it uses a new protected v1.0 rN, not a profile_version or new endpoint.
Old valid Generic and supply instances retain their semantics. Older closed
validators can reject new typed instances. Deployment integration documentation
MUST explicitly declare support for this revision before clients enable it;
`protocol_version: "1.0"` alone is not capability discovery. No declaration
means unsupported. RFC-0007 acceptance and source implementation do not prove
public publication, runtime deployment, SDK/Agent readiness or live supplier
execution; each requires separate evidence.
