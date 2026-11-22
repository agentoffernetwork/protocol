# Offer Schema v1.0

> **Final canonical v1.0 contract**

The public Agent-facing carrier is
[`offer-schema-v1.0.json`](https://github.com/agentoffernetwork/schema/blob/main/v1.0/json-schema/offer-schema.json).
It is distinct from the Partner Offer artifact and the internal operator policy.
The representation boundaries in this document are normative.
The normative meaning of every Offer and Query response property is in
[Offer and Query Response Field Semantics v1.0](offer-field-semantics.md);
the corresponding JSON Schema `description` annotations are authoritative.

## Artifact boundary

| Artifact | Audience | Carrier | Contents |
| --- | --- | --- | --- |
| Public Offer | Canonical public response facts | `offer-schema-v1.0.json` | User-visible Offer, public goals, `goals[].pricing`, registered optional supply-profile facts, and AON-owned response presentation data |
| Partner Offer | Partner | `offer-partner-schema-v1.0.json` | Stable `source_offer_id`, Partner-authored public content, and Partner-only `targeting` and `conversion_rule`; no AON inventory identity, dispatch identity, or match reason |
| Query Generic Offer projection | Hosted Query and MCP consumer | `offer-query-generic-projection-v1.0.json` | Generic Offer response shape with optional registered profile details and profile-valid commercial facts |
| Query Flight Offer projection | Opted-in Query consumer | `offer-query-flight-projection-v1.0.json` | Required Flight details, explicit price_basis, source tax/quote facts and paired hard-condition matching |
| Internal Offer policy | Operator | `offer-internal-policy-v1.0.json` | `status`, `audit_status`, `priority`, provider identity, eligibility, freshness, affiliate and commission policy |

`targeting` and `conversion_rule` are rejected by the closed public Offer.
`offer_id`, `offer_instance_id`, and `match_reason` are rejected by the closed
Partner Offer: they are AON-authored public response projection fields, not
Partner supply fields. The same boundary applies to
`offer_info.commercial.display_price`: it is AON-authored response presentation
data and is rejected by Partner Offer and OfferProvider success carriers. The
AON-derived `offer_info.min_age` follows the same boundary; Partners declare
audience age only through `targeting[].eligibility.min_age`. The
Partner carrier requires stable `source_offer_id`;
AON resolves it within the configured Partner identity namespace and never
serializes it as canonical `offer_id`.
`offer_info.status`, `offer_info.audit_status`, and `offer_info.priority` are
internal policy keys and are rejected by both public and Partner Offer schemas.
They are never silently serialized into the Agent response.

## Supply profile extensions

`offer_info.details` is an optional, closed supply-profile envelope. The stable
v1.0 registry at `offer-profile-registry-v1.0.json` recognizes only `flight`,
`hotel_rate`, and `game`; each profile selects one closed `details.data` shape. Generic
Offers omit `details`. A producer must not use an unregistered profile name or
a free-form domain payload.

Flight schedules use required airport-local `departure.local_at` and
`arrival.local_at` strings without UTC offsets or timezone identifiers. Every
segment supplies a required positive `duration_minutes`; producers must not
invent timezone data to derive duration or compare departure and arrival as
absolute instants. Array order and chronology within the same connecting
airport remain normative. An airport change between segments requires explicit
`connections` facts matching that boundary.
These Flight schedule rules are governed by
[RFC-0005](https://github.com/agentoffernetwork/rfcs/blob/main/rfcs/RFC-0005-flight-local-schedule-times.md).

These fields are canonical facts for Public Offer, Partner Offer, and Provider
success carriers. Ordinary Hosted Query and MCP responses may carry registered
Flight or Hotel details and their required commercial facts, including on
non-real-time requests. Supplied details are validated by their Offer profile
and do not imply a live lookup. Typed Flight Query additionally requires full
Flight details and paired hard-condition matching under the
[Query API](query-api.md#typed-flight-query). Runtime support requires its own
certified rollout; it is not selected by a new header or Offer version.

## Response display price

`offer_info.commercial.display_price` is an optional, closed object allowed on
the Public Offer, Generic Query Offer, and typed Flight Query Offer carriers. It is owned by the AON Query
response projection and requires exactly a canonical non-negative decimal
string `amount` and a three-uppercase-ASCII-letter `currency`. It must not
contain `unit`, `tax_status`, `quote`, `fulfillment_note`, or another member.

When present, it requires `commercial.price`, uses a currency different from
the current price, and preserves zero-value consistency: zero source prices
have zero display prices, while positive source prices have positive display
prices. Only complete absence permits fallback to `price`; a present but
invalid value is a contract error.

Consumers form the presentation value by overlaying only `amount` and
`currency` onto `price`. Existing `price.unit` and available
`price.tax_status` remain source-price qualifiers. `display_price` is scoped to
the current response and is never checkout, settlement, or
transaction-authoritative. See
[RFC-0004](https://github.com/agentoffernetwork/rfcs/blob/main/rfcs/RFC-0004-offer-display-price.md)
and the field-semantics reference for the complete consumption, freshness, and
carrier rules.

## Public field groups

| Group | Meaning |
| --- | --- |
| `offer_info` | Display, category, commercial and descriptive content; `commercial.price` is the current price, `commercial.original_price` is the optional pre-discount price, optional `commercial.display_price` is response-scoped presentation data, optional `min_age` is the AON-derived minimum audience age, and optional `details` carries a registered supply profile |
| `entity` | The merchant, brand, provider or publisher responsible for the offer |
| `listing_source` | Explicit observed platform/site metadata, never inferred from an action URL |
| `action` | The destination and operation offered to the user |
| `material` / `claims` | User-facing creative and bounded advertiser statements, not AON endorsement |
| `goals` | Public conversion event identity and public pricing declaration. AON returns goals in the array order supplied by the source and preserves that source order; the order has no business meaning (it does not indicate primary/secondary goals or funnel stage). |
| `match_reason` | AON-generated, per-request match explanation controlled by `thinking_mode` |

`offer_id` is the AON-issued, globally unique inventory identity.
`offer_instance_id` identifies one public-response dispatch and must be
propagated unchanged through click and conversion attribution. It is generated
fresh for a later dispatch of the same Offer.

`listing_source` is supplemental source metadata, not a replacement for
`entity`. When present, `listing_source.logo` and `entity.logo` must be absolute
HTTPS URIs without userinfo. `entity.website` and every `material[].url` follow
the same resource rule. `action.payload.url` uses the type-aware safe URI policy
defined in the field-semantics reference; executable `javascript`, `data`,
`vbscript`, and `file` schemes are always invalid. `listing_source.logo` is never inferred from `entity.logo`,
`action.payload.url`, or `material[]`; when it is absent, consumers use
`listing_source.name` as the display and accessibility fallback.
`listing_source.url` remains outside the closed public object.

## Recommendation semantics

`offer_info.recommendation_reason` is Partner/provider-authored static Offer
copy. It may be shown to the user but is not an AON match explanation, ranking
input, or a `thinking_mode` control surface. `match_reason` is AON-authored,
per-request user-facing match copy. It is omitted when
`response_options.thinking_mode` is `false` and must not expose internal
reasoning or private ranking data. The canonical vectors define both fields in
[`recommendation-semantics.json`](https://github.com/agentoffernetwork/schema/blob/main/v1.0/fixtures/recommendation-semantics.json).

## Strict stable-v1.0 conformance

After JSON Schema validation, canonical conformance applies the v1.0 semantic
validator. It requires the stable-v1.0 language-tag profile, registered and
internally consistent supply profiles when `details` is present, unique Goal events,
strictly positive CPA amounts and CPS rates, ordered `start_at`/`expire_at`, safe
resource and action URIs, valid display-pattern tokens, decimal price grammar,
display-price ownership and cross-field consistency,
and Taxonomy v1 membership/branch correctness. Partner payloads additionally
reject AON projection fields, empty targeting dimensions, empty conversion
rules, and non-positive minimum amounts. The executable rejection corpus is
published with the v1.0 semantic vectors and validators.

## Goal commission basis

`offer_info.commercial.price` is the current selling price.
Its optional sibling `offer_info.commercial.original_price` is the price before
discounts. Both use the same price object. Omit the original price when unknown.
An optional `offer_info.commercial.display_price` changes only which amount and
currency a consumer presents for the current response; it never replaces the
source price for checkout, Goal commission, attribution, or settlement.
`goals[].pricing` in a Public Offer is the share of the Developer whose
application made the request, for an approved, attributed Goal event. AON
derives it from the commission the Partner declares and the AON platform fee
that applies to that application; the Partner-declared gross basis and the fee
are not disclosed, and `goals[].description` is omitted. CPA is a fixed
positive amount and currency. CPS is a positive percentage, no greater than
100 and with at most four fractional digits, applied to the gross conversion
amount and currency reported by the Partner. Neither branch is a final
settlement record; refunds, holds, disputes, and adjustments remain settlement
lifecycle data. See "Carrier-scoped Goal pricing" in
`offer-field-semantics-v1.0.md`.

The current contract deliberately does not define `decision_factors`. It uses
`engagement.refinements` for narrowing the current intent and
`engagement.followup_topics` for adjacent exploration.

## Flight Query price-basis extension

The [Flight price and itinerary facts](offer-field-semantics.md#flight-price-and-itinerary-facts)
require explicit reference versus itinerary_total in typed results, retain legacy
traveler quote semantics on omission, and define conditional travelers and
quote.observed_at, source leg duration and known/unknown/name-only stops.
The [typed Flight Query](query-api.md#typed-flight-query) contract defines paired
matching, age/seat facts, success/error states and runtime capability boundaries.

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

Flight endpoints also MAY carry `airport_full_name: {text, language}` and a
nonblank `terminal`; segments MAY carry
`planned_aircraft: {name: {text, language}, source: "supplier_reported"}`;
stops MAY carry `name_language` only with `name`. `und` marks unverified source
language. These optional source facts use the closed Flight registry shapes;
see [Flight source facts](offer-field-semantics.md#flight-source-reported-airport-aircraft-and-stop-names).
