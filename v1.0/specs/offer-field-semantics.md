# Offer and Query Response Field Semantics v1.0

> **Final canonical field-level reference**

This reference defines the meaning, authority, and cross-field behavior of every
public Offer, normalized Partner Offer, and Query response property in final
v1.0. The `description` annotation on each JSON Schema `properties` entry is
normative. This document supplies the shared rules and value glossaries that do
not fit in one field annotation.

## Authority and reading rules

| Layer | Authority | Use |
| --- | --- | --- |
| Public Offer fields | `offer-schema-v1.0.json` property descriptions | Agent-facing Offer content, dispatch identity, and public Goal commission declarations |
| Partner Offer fields | `offer-partner-schema-v1.0.json` property descriptions | Normalized Partner supply content, targeting, and attribution configuration |
| Query response fields | `offer-query-response-v1.0.json` property descriptions | Response envelope, ordering, guidance, and no-result semantics |
| Cross-field constraints | v1.0 semantic validator and this specification | Rules that JSON shape alone cannot express |

An omitted optional field means that the producer makes no declaration for that
field. Stable v1.0 does not use `null` as a substitute for omission. Empty arrays
and empty objects are invalid when they would carry no information. Consumers
must not infer omitted provenance, targeting, pricing, eligibility, freshness,
or private ranking data.

Optional descriptive strings defined with `minLength: 1` must be omitted when
the producer has no content; an empty string is not a declaration. This applies
to recommendation, entity, action, display-unit/template, and Goal-description
copy.

The public Offer is a user-facing projection. `targeting` and
`conversion_rule` belong only to the Partner artifact. Operational status,
audit, priority, resolved supply provenance, eligibility decisions, freshness evaluation,
affiliate parameters, negotiated overrides, fee splits, settlement state, and
refund state remain internal policy. The Partner-only `source_offer_id` is the
one declared source identity and is removed from the public projection.

## Identity and authority

| Field | Normative meaning |
| --- | --- |
| `offer_id` | AON-issued, globally unique inventory identity for one logical Offer. It is stable across dispatches. Partner source ids, database row ids, and request ids must not be serialized into this field. |
| `offer_instance_id` | AON-issued identity for one dispatch of an Offer in a public response. It changes for a later dispatch of the same `offer_id` and is propagated unchanged through click and conversion attribution. |
| `source_offer_id` | Partner-issued stable opaque identity for one logical source Offer within the identity namespace configured for that integration. It exists only in the Partner supply carrier. |
| `version` | Schema-bound Offer payload marker. Its allowed value is fixed by the applicable public or Partner Offer JSON Schema; consumers must not use it for transport negotiation. |

The Partner Offer requires `source_offer_id`. AON resolves `(Partner, identity
namespace, source_offer_id)` to its own canonical `offer_id` before ranking or
public projection. Partner Offers never carry `offer_id`, `offer_instance_id`,
or `match_reason`; AON adds those fields only when it creates a public Query
response projection. Producers must not rotate `source_offer_id` for an
unchanged logical source Offer or reuse it for a different Offer in the same
namespace.

A consumer must preserve `offer_id` as the inventory identity and
`offer_instance_id` as the attribution identity. Neither value may be replaced
with `request_id`, an action URL, a source id, or a click id.

## Language profile

`content_language` and response `language` use the stable-v1.0 BCP-47 profile:

- the primary language subtag has two or three ASCII letters;
- extlang, script, region, variant, extension, and private-use subtags are
  allowed in their BCP-47 order;
- matching is case-insensitive, while producers should use canonical casing;
- labels such as `english` and underscore forms such as `en_US` are invalid;
- extension-bearing tags such as `en-US-u-hc-h12` are valid.
- each extension singleton appears at most once; for example,
  `en-u-ca-gregory-u-nu-latn` is invalid because `u` is repeated.

`content_language` describes Offer copy. Partner `targeting[].language` is a
separate two-letter lowercase ASCII primary-language eligibility constraint.
The targeting field validates this syntax profile only and does not assert ISO
639 registry membership. Neither field selects the protocol version.

## Public Offer content

### Supply profile facts

`offer_info.details` is optional. When present, it is the closed
`{ profile, data }` envelope in the v1.0 Supply Offer Profile Registry. The
only registered profile names are `flight`, `hotel_rate`, and `game`; producers must not
serialize a free-form profile. These facts may appear on Public Offer, Partner
Offer, Provider success and ordinary Query/MCP results, including non-real-time
requests. Their presence does not imply live retrieval. Typed Flight Query
requires full Flight details and strict paired-request matching.

Registered profiles are independent of category.id. Any valid AON Taxonomy v1 category
may carry a registered profile when its content satisfies that profile. Category
classifies the Offer for discovery; profile selects the closed structured data
shape. Neither primary nor secondary category is a profile eligibility gate.
Choose category from the actual subject and profile from the supplied facts;
do not rewrite category to enable a profile. Category validity, request category
filters, and each profile's existing field, action and commercial rules still apply.

`flight` describes one priced itinerary: its declared trip topology, traveller
composition (when applicable), and ordered segments must agree. Each endpoint `local_at` is the
source schedule in that airport's local clock, serialized exactly as
`YYYY-MM-DDTHH:mm:ss` without an offset or timezone. A producer may normalize a
source value such as `2026-02-05 20:55:00` by replacing the space with `T`, but
must not infer a timezone or convert the value to an instant. Each segment also
requires the source-provided positive `duration_minutes`; duration is not
derived by subtracting two airport-local values. Consequently an arrival
`local_at` may be lexically earlier than its departure `local_at` on a
westbound or date-line-crossing flight. Adjacent segments still require the
same connecting airport unless the leg supplies an explicit `connections`
entry with `airport_change: true` for that segment boundary. When both
segments use the same airport, their local values at that airport must be
chronological. `connections[].duration_minutes` is an evidenced elapsed
transfer time, not a subtraction of local clocks at different airports.

The optional Flight display fields have distinct scopes:

| Field | Meaning and evidence requirement |
| --- | --- |
| `marketing_carrier.logo_url`, `operating_carrier.logo_url` | Stable HTTPS brand asset for that carrier, with display rights. Neither is the booking platform's `listing_source.logo`. Omit an unverified or unavailable asset. |
| `operating_carrier`, `operating_flight_number` | Verified operator and optional operator-local number for this dated segment. An unverified codeshare flag or associated marketing number does not establish either value. |
| `standard_aircraft_type` | Verified IATA or ICAO planned equipment code. `planned_aircraft.name` remains the untranslated supplier label; neither value guarantees the actual aircraft flown. |
| `departure.timezone`, `arrival.timezone` | Verified IANA airport time zone. The source `local_at` values remain offset-free; date-specific time zone rules are needed for cross-airport elapsed time. |
| `legs[].connections` | Ordered entries for every adjacent segment boundary when present. Each zero-based `after_segment_index` and `airport_change` must match the segments. Airport changes require an entry; a connection is distinct from an intermediate stop within one segment. |
| `cabin_amenities` | Confirmed for this segment and cabin. `false` means confirmed unavailable, while omission means unknown. Equipment changes can invalidate an earlier observation. |
| `emissions` | Whole-itinerary CO2e estimate with calculation time and methodology; signed comparison uses a comparable-route typical flight. It is not an observed actual emission. |
| `fare_details` | Terms of the same traveler-composed seller quote as `commercial.price`, never a reference price or airline-wide policy. Components point to a real segment and quoted traveler type. Baggage, refund/change, seat fees and ticketing facts are omitted unless verified for that quote. |

The current `commercial.price`, `tax_status` and `commercial.quote` still
state the quoted amount and observation time. `fare_details` does not turn a
reference search into a payable checkout price. Optional fees in fare terms
are quoted amounts under the accompanying conditions and do not replace a
seller's final payment calculation. Operational delay, gate and boarding
information require a separately refreshed flight-status source; passenger
orders and boarding passes are not public Offer facts.

`hotel_rate` describes a hotel property and a rate observation. It requires an explicit property location
(`location_id` plus uppercase `country_code`) and uses
`reference_starting_nightly` only for a single-night reference or starting
price. Its `book` action is a source jump and does not assert an available room,
a chosen stay, or a confirmed total.

For `hotel_rate`, `stay` and `room` are independently optional. A producer that
does not know exact dates or a room type omits the entire corresponding object;
it must not send `null`, empty strings, placeholder dates, or a partial stay.
When `stay` is present, `check_in` and `check_out` are both required and
`check_out` is later than `check_in`. When `room` is present, `room.name` is a
non-empty source-provided name.

`game` carries descriptive facts about a game, independently of the Offer's
category. Its only
field, required `downloads`, is the source-reported cumulative download or
install count as a positive integer. When the source publishes a range or
threshold such as `1M+`, the producer sends its lower bound (`1000000`) and
must not round up, estimate, or combine counts from different sources.
`downloads` is descriptive content: it is not an AON endorsement or a ranking
signal, and it is not duplicated in `offer_info.properties`. Unlike `flight` and
`hotel_rate`, `game` imposes no `offer_type`, action, or commercial
requirement.

`commercial.price.tax_status` states whether the displayed supply price includes
taxes and mandatory fees. `commercial.quote` records an observed-price time and,
when supplied, a future validity limit; it is valid only with
`commercial.price`, and its `valid_until` must be later than `observed_at`.
Neither field itself promises external inventory or availability. Quote times
describe only the current `price`; they do not establish freshness for a
response-derived display amount or its FX conversion.

### Offer information

| Field group | Meaning |
| --- | --- |
| `offer_info.title`, `short_description`, `description` | `title` identifies the Offer; optional `short_description` is compact preview copy, while required `description` is the full user-facing explanation. Neither description field is AON ranking or per-request matching rationale. |
| `offer_info.category.id`, `secondary_category_ids` | Primary and additional AON Taxonomy v1 classifications. Secondary entries must be disjoint from the primary and one another. |
| `offer_info.tags` | Optional descriptive labels. They do not replace taxonomy, eligibility, or targeting. |
| `offer_info.rating.*` | Source-provided rating value on a five-point scale, with optional positive observation count and source. `count` is omitted when no observation count is available; zero is not a meaningful represented sample. It is not an AON endorsement. |
| `offer_info.min_age` | AON-derived minimum audience age in years, projected from Partner `targeting[].eligibility.min_age` under [Minimum audience age](#minimum-audience-age). It is a Partner declaration, not an AON-certified age rating, store content rating, or legal-compliance determination. Absence means no declared minimum, not "suitable for all ages". |
| `offer_info.properties[]` | Structured user-facing facts. `display_pattern` may use only `${type}`, `${value}`, and `${unit}` from the same item. |
| `offer_info.recommendation_reason` | Static Partner/provider-authored Offer copy. It is not per-request reasoning, is not a ranking input, and is unaffected by `thinking_mode`. |
| `offer_info.commercial.*` | Current selling price, optional pre-discount price, optional response-scoped display price, and fulfillment presentation. All are distinct from Goal commission and final settlement. |
| `offer_info.start_at`, `expire_at` | Inclusive user-visible availability bounds. When both are present, `expire_at` must not precede `start_at`. |

When supplied, `offer_info.short_description` remains serialized exactly as
provided but must contain at most 500 Unicode code points. Semantic validation
normalizes it to NFC and trims ECMAScript whitespace for validation only. An
empty normalized value is rejected with `short_description_blank`; otherwise,
the value may contain at most 50 `isWordLike` segments from
`Intl.Segmenter("und", { granularity: "word" })`, or it is rejected with
`short_description_word_limit`. These shared `offer_info` rules apply to both
public Offers and Partner Offers through the shared public Offer schema.

### Offer type values

| Value | Meaning |
| --- | --- |
| `physical_product` | A tangible good delivered, collected, or used physically. |
| `digital_goods` | A purchased or licensed digital item, such as software, an asset, or downloadable media. |
| `content` | Editorial, educational, entertainment, or other consumable content where access to the content is the primary offer. |
| `online_service` | A service primarily delivered through a website, application, API, or other online channel. |
| `offline_service` | A service primarily fulfilled at a physical location or through an offline appointment. |

### Entity type values

| Value | Meaning |
| --- | --- |
| `merchant` | Party that sells or contracts the offered good or service. |
| `brand` | Brand owner or named brand represented by the Offer. |
| `provider` | Party that performs or delivers the offered service. |
| `publisher` | Party that publishes or controls the offered content. |
| `other` | Responsible party that does not fit the preceding roles; producers should prefer a specific value when one applies. |

### Listing source kind values

| Value | Meaning |
| --- | --- |
| `platform` | Intermediary platform that presents or distributes listings but is not necessarily a transaction marketplace. |
| `marketplace` | Multi-seller venue where the listing is presented and a transaction can ordinarily be initiated. |
| `merchant_site` | Site controlled by the merchant responsible for the Offer. |
| `official_site` | Official site controlled by the represented brand, provider, or publisher. |
| `other` | Explicit source outside the preceding classes. |

`entity` identifies the responsible party. `listing_source` identifies where
listing information was observed. `action` identifies what is invoked after the
user chooses the Offer. They are not interchangeable.

## URI policy

Resource URIs (`entity.website`, `entity.logo`, `listing_source.logo`, and
`material[].url`) must be absolute HTTPS URIs, must contain a host, and must not
contain URI userinfo. Non-ASCII components are percent-encoded. Producers omit
an optional resource rather than substituting HTTP, relative, credential-bearing,
or executable content URIs.

`action.payload.url` is executable and follows `action.type`:

| Action type | URI rule |
| --- | --- |
| `open_url` | Absolute HTTPS URI with a host and no userinfo. |
| `deep_link` | Safe absolute application or universal-link URI recognized by the consumer. |
| `open_app` | Safe absolute URI whose purpose is to launch an installed application or application route. |
| `custom` | Safe absolute integration-specific URI; consumers execute it only when they explicitly recognize the scheme and contract. |

`javascript`, `data`, `vbscript`, and `file` schemes are forbidden for every
action type. A consumer must not execute an unrecognized `custom`, `deep_link`,
or `open_app` scheme.

### Consumer action values

| Value | User intent |
| --- | --- |
| `learn_more` | Read more information before committing. |
| `buy` | Purchase a product or service. |
| `book` | Reserve a time, place, stay, ticket, or service. |
| `subscribe` | Start a recurring or continuing subscription. |
| `download` | Retrieve software, content, or another digital asset. |
| `claim` | Accept or redeem an available benefit or offer. |
| `sign_up` | Create an account or register interest. |
| `open` | Open the destination without asserting a more specific user intent. |

`consumer_action` describes the user-facing call to action. It does not identify
a billable conversion event; `goals[].event` does that.

### Destination type values

| Value | Destination surface |
| --- | --- |
| `web` | Browser or web surface. |
| `app` | Native or installed application surface. |
| `phone` | Telephone call or dialer surface. |
| `email` | Email composition or email destination. |

### Material format values

| Value | Meaning |
| --- | --- |
| `image` | Static image resource. |
| `video` | Video resource. |
| `html5` | HTML5 creative package retrieved over HTTPS; its contents remain untrusted and require consumer sandboxing. |

### Claim kind values

| Value | Meaning |
| --- | --- |
| `advertiser_claim` | Statement made by the advertiser, Partner, or responsible entity. |
| `user_benefit` | Source-provided statement of a potential user benefit. |
| `availability` | Source-provided statement about availability, timing, or stock. |

Claims remain source-provided statements and must not be presented as AON
verification or endorsement.

## Public price and Goal commission

`offer_info.commercial.price` is the current selling price in the source currency.
The optional sibling `offer_info.commercial.original_price` records the price
before discounts when the source provides it. Both prices require a decimal
string `amount` and a `currency` and may specify `unit` and `tax_status`.

When `offer_info.commercial.display_price` is absent,
`offer_info.commercial.price` is what the user is shown as the price of the
offered good or service. When `display_price` is present, the response-scoped
display rule below overrides only the current price's `amount` and `currency`.
`goals[].pricing` is the commission basis for an approved, attributed
conversion. Whose commission it states depends on the carrier; see
"Carrier-scoped Goal pricing" below. The displayed price and Goal commission
are independent.

### Response-scoped display price

`offer_info.commercial.display_price` is optional response presentation data
owned by the AON Query projection. It is allowed in Public Offer, typed Flight Query Offer, and Generic
Query Offer carriers and prohibited in Partner Offer and OfferProvider success
carriers. It is one closed object with exactly required string `amount` and
`currency`; `unit`, `tax_status`, `quote`, `fulfillment_note`, and unknown
members are invalid.

Its `amount` follows the canonical non-negative decimal grammar with at most 12
integer digits and 6 fractional digits. Its `currency` contains exactly three
uppercase ASCII letters. Schema acceptance establishes syntax, not ISO 4217
registry membership.

When the object is present, the current `commercial.price` is required and the
two currencies differ. A zero current amount requires a zero display amount;
a strictly positive current amount requires a strictly positive display
amount. A producer must omit the object when it lacks a reliable derived
amount, lacks a target currency, selects the current currency, or obtains a
rounded zero for a positive source price.

The consumer derives the value to present as follows:

```text
effective_display_price =
  display_price exists
    ? { ...price, amount: display_price.amount, currency: display_price.currency }
    : price
```

This notation is not a wire field. Only `amount` and `currency` are overlaid.
Existing `price.unit` and any available `price.tax_status` retain only their
source-price meaning; changing currency does not create a new unit, tax, fee,
or total-price guarantee. `commercial.quote` and `fulfillment_note` remain
sibling data. Only complete absence permits fallback to `price`; a present
null, partial, malformed, same-currency, or zero-inconsistent object is a
contract error and must not be treated as absent.

`display_price` is a response-scoped presentation value. It is never a
checkout, settlement, or transaction-authoritative price and does not affect
eligibility, budget evaluation, ranking, tracking, Goal commission, or
settlement. The original `commercial.quote.observed_at` and `valid_until` do
not establish display-price or FX freshness. The wire object intentionally
carries no FX source, FX observation time, rounding method, or validity
evidence. Consumers must not infer that a conversion is correct, current, or
available for transaction.

Goal events are unique within one Offer. Each pricing branch is strictly
positive:

| Model | Basis |
| --- | --- |
| `cpa` | Fixed `amount` and `currency` for one approved occurrence of `goals[].event`. |
| `cps` | Percentage `rate`, greater than zero and no greater than 100, applied to the gross conversion amount and currency reported by the Partner for one approved sale. |

A CPS conversion cannot be settled from the public declaration alone: the
conversion report must supply a valid gross amount and currency. Pricing is
not a final invoice amount. Conversion validation,
holds, fraud review, refunds, disputes, chargebacks, currency reconciliation,
and adjustments may reduce or reverse final settlement. Those lifecycle events
are not encoded by rewriting the immutable Offer response.

### Carrier-scoped Goal pricing

The Goal object has one shape in every carrier. The party whose commission
`goals[].pricing` states depends on the carrier:

| Carrier | `goals[].pricing` states |
| --- | --- |
| Partner Offer, OfferProvider success | The gross commission the Partner declares payable to AON, before AON service fees and the Developer's share. |
| Public Offer, typed Flight Query Offer, Generic Query Offer | The share of the Developer whose application made the request. |

In the carriers AON returns to a Developer, AON derives the Developer's share
from the Partner-declared basis and the AON platform fee that applies to the
requesting application when the response is produced:

- A CPS `rate` is the declared rate multiplied by the Developer's share,
  truncated to four fractional digits. A positive declared rate never becomes
  zero.
- A CPA `amount` is what settlement would credit to the Developer for one
  occurrence at that moment, in the declared `currency`.
- `goals[].description` is omitted.

These carriers disclose neither the Partner-declared gross basis nor the AON
fee. A consumer must not reconstruct either from the Developer's share.

The Developer's share describes the terms in force when the response was
produced. It is not a promise of a final payout: the fee for a conversion is
fixed when its settlement is created, and a Provider may report the actual
commission of a CPS conversion, which then replaces the rate for that
conversion.

### Public price unit values

| Value | Meaning |
| --- | --- |
| `one_time` | One-time displayed price. |
| `night` | Price per night. |
| `day` | Price per day. |
| `week` | Price per week. |
| `month` | Price per month. |
| `year` | Price per year. |

## Partner targeting

The Partner Offer is a normalized supply/configuration artifact, not an Agent
response. `targeting` and `conversion_rule` are Partner-authored inputs. AON
evaluates them before ranking and strips them from the public Offer projection.
The response-owned `offer_info.commercial.display_price` and
`offer_info.min_age` are also prohibited in the Partner artifact and in every
OfferProvider success Offer; AON may derive them only while producing a public
projection.

Targeting uses this truth table:

1. Omitted `targeting` means no Partner targeting constraint.
2. A present `targeting` array is non-empty.
3. Every rule contains at least one non-empty declared dimension.
4. Declared dimensions within one rule are combined with AND.
5. Rules within the array are combined with OR; one matching rule makes the
   targeting expression eligible.
6. A dimension omitted from a rule is unconstrained for that rule.
7. Missing, unverified, or unknown user context fails a declared dimension and
   therefore fails that rule. Another rule may still match. The exception is
   `eligibility.min_age`: it is evaluated only when the request supplies a
   verified age, and a request without one is not age-restricted.
8. A location matches a declared location when it is that full-catalog location
   or a descendant in the resolved ACTIVE hierarchy. `geo.exclude` wins over
   `geo.include`.
9. An omitted `geo.include` means no positive include restriction. A present
   include or exclude list is non-empty.
10. Every declared `location_id` must be a numeric entry in the AON Full
    Location Catalog v1 snapshot pinned by the stable-v1.0 release; numeric
    grammar alone is not sufficient. The catalog contains every legacy AON
    Location Registry v1 country entry, so legacy country targeting semantics
    are unchanged. Unknown and non-numeric values fail closed with
    `location_registry_membership`.

`eligibility.min_age` excludes a request only when its verified age is below the
threshold. Targeting is an eligibility filter, not a substitute for independent
legal, consent, sensitive-category, or platform compliance gates; a Partner that
must withhold an Offer from unverified viewers needs such a separate gate.


## Minimum audience age

`targeting[].eligibility.min_age` is an integer from 1 through 120. Query
`verified_age_over` stays at 13 through 120, so a rule whose `min_age` is 13
or lower never fails age evaluation; such values are audience declarations
only.

A public projection derives the optional `offer_info.min_age` from every
targeting rule of the stored Offer, independent of the request:

1. If the Offer has no `targeting`, `min_age` is omitted.
2. If any rule omits `eligibility.min_age`, `min_age` is omitted, because that
   rule admits every age.
3. Otherwise `min_age` is the smallest `eligibility.min_age` across the rules.

The value is identical for every dispatch of the same stored Offer and does not
reveal which rule matched a request. Producers must not infer it from category,
title, store ratings, or other non-targeting data. Consumers should not present
the Offer to a viewer known to be younger than `min_age`, and may display it,
for example as an "18+" label. It is never a ranking, eligibility, tracking,
Goal, or settlement input.

## Partner conversion rule

`conversion_rule` is optional. When the object or one of its members is omitted,
these stable-v1.0 defaults apply:

| Field | Default | Normative behavior |
| --- | --- | --- |
| `click_window_hours` | `720` | A conversion time from the click timestamp through click timestamp plus the window is eligible. `0` disables click attribution. |
| `view_window_hours` | `0` | Same inclusive boundary for a view. `0` disables view-through attribution. |
| `attribution_model` | `last_click` | Select the latest eligible click. `first_click` selects the earliest. A qualifying click always takes precedence over a view; the same earliest/latest rule applies to views only when no click qualifies. |
| `dedup_strategy` | `first` | `first` accepts only the first qualifying distinct business conversion in scope; `all` accepts every distinct qualifying business conversion. |

The deduplication scope is Partner + resolved canonical `offer_id` + Goal event
+ stable business conversion identity. `order_id`, `partner_txn_id`, or
`event_id` supplies that identity when available. Retries of one identity are
idempotent under both strategies and never count twice.

`minimum_amount` is a strictly positive threshold on the gross reported
conversion amount. Because v1.0 has no currency member beside this field, it is
valid only for a single-currency integration whose fixed conversion currency is
declared out of band. Multi-currency integrations must omit this field and keep
currency-qualified thresholds in internal Partner policy.

### Attribution model values

| Value | Meaning |
| --- | --- |
| `last_click` | Select the latest eligible interaction in the applicable click-first source class. |
| `first_click` | Select the earliest eligible interaction in the applicable click-first source class. |

### Deduplication strategy values

| Value | Meaning |
| --- | --- |
| `first` | Only the first qualifying distinct conversion in the deduplication scope is billable. |
| `all` | Every distinct qualifying conversion in scope is billable; retries of an existing identity remain idempotent. |

## Query response

| Field | Normative meaning |
| --- | --- |
| `request_id` | Correlation id shared with the current Query request. |
| `protocol_version` | Exact transport protocol selected by the request header and echoed in the response body (`"1.0"`); it is independent of Offer payload fields. |
| `language` | Selected language of user-facing response content under the stable-v1.0 language profile. |
| `offers` | Main Generic Query or typed Flight Offer projections in descending selection priority for this request, including any successful existing force_offer fallback. Order is meaningful within one response but is neither stable nor comparable across requests. |
| `alternative_offers` | Optional independent alternatives, present only with empty main offers and an allowed empty_reason; 1–3 items, unique by stable offer.offer_id, not part of main-result counts. Omit if unavailable; null or an empty array is invalid. |
| `alternative_offers[].basis` | Required closed selection-basis value; initially only regional_popularity, meaning genuine same-country popularity rather than direct query relevance. |
| `alternative_offers[].selection_reason` | Required truthful request-specific alternative-selection disclosure in response language, 1–500 Unicode code points with at least one character outside the ECMAScript whitespace set. Retained with thinking_mode=false; static recommendation_reason is not a substitute. |
| `alternative_offers[].offer` | Complete current Generic Query Offer with unchanged identity, action, attribution and display-price rules; match_reason is prohibited in both thinking modes. |
| `engagement.refinements[]` | Suggestions that narrow the current intent. |
| `engagement.followup_topics[]` | Adjacent-topic suggestions ordered by descending `confidence`. |
| `query_helper.request_patch` | Non-null, non-destructive partial update for a subsequent Query. |
| `hooks[]` | Change cues comparing one main offers item with one explicit previous response baseline; alternative Offers are not Hook subjects. They are not watch registrations or delivery guarantees. |
| `has_more` | Present only when the paired request carried `pagination`; true means a further page exists for the same Query, false ends it (including an empty first page). |
| `next_cursor` | Opaque continuation token, required exactly when `has_more` is true; clients return it unchanged as `pagination.cursor` and never parse or construct it. |

Without typed `intent.details`, the Query/MCP `offers[]` carrier is the Generic
Offer projection. It may carry registered `offer_info.details` and profile-valid
current price, tax and quote facts. When details are supplied, all requirements
of the registered Offer profile apply. It may also carry response-owned
`commercial.display_price` under the display-price rules. Details require no
execution metadata and do not imply a live lookup; absence is not a negative
travel, tax or quote assertion. Public Query success omits `flight_search`.

The same Generic projection applies to `alternative_offers[].offer`, with the
additional prohibition on `match_reason`. Alternative item objects contain
exactly `basis`, `selection_reason`, and `offer`. Stable Offer UUID identities
are compared case-insensitively for alternative uniqueness; changing dispatch
identity or wording does not make the same Offer a distinct alternative.

See [Query API: Optional alternative Offers](query-api.md#optional-alternative-offers)
for the normative production and consumption rules. Only natural-language
relevance may be relaxed; explicit category inclusion/exclusion, budget,
eligibility, freshness, sensitive-category and action gates remain effective.
Real same-country popularity is required; unknown country or missing qualified
inventory requires omission. Catalog/placement, Browse exhaustion and public
test sandbox paths do not enter global-popularity refill. The public
`empty_reason` cannot certify real internal gates or eligibility. Payload
validation cannot prove those external facts or the truth of an explanation.
Returning alternatives neither proves actual display nor creates a new
charging event.

### Query Helper update profile

`request_patch` is not an unrestricted RFC 7386 merge patch. It is a constrained
partial update limited to `intent.signals`, `constraints.category_ids`,
`constraints.excluded_category_ids`, `constraints.offer_types`, and
`constraints.listing_source_names`:

- omission preserves the existing field;
- every supplied nested object contains at least one actual update; empty
  `intent`, `signals`, and `constraints` objects are invalid;
- objects merge recursively;
- arrays replace the previous array;
- an empty constraint array is a meaningful replacement that clears that
  constraint list; for `offer_types` and `listing_source_names`, it also prevents
  same-dimension inference from reintroducing the filter for that request;
- `null` is invalid and cannot remove a field;
- explicit current-turn user conditions win over a conflicting suggested value;
- the merged Query is validated before use.

The new filters use the same input validation in Query and Helper patches,
including raw-string uniqueness and ASCII-only source-name comparison rules.
Their normative matching and deployment-support boundaries are defined in
[Query API](query-api.md#offer-type-and-listing-source-constraints). A Helper
patch does not establish runtime support for a new constraint.

### Follow-up basis values

| Value | Meaning |
| --- | --- |
| `category_complement` | Related category that complements the current category. |
| `sequential_journey` | Likely next step in the same user journey. |
| `problem_to_product` | Product or service direction derived from the problem expressed by the user. |
| `comparison_alternative` | Alternative suitable for comparison with the current direction. |
| `user_interest` | Adjacent direction supported by explicit current or bounded session interest. |
| `seasonal` | Direction whose relevance comes from a current season or time-bound occasion. |

`confidence` is a producer-normalized relevance estimate, not a calibrated
probability. Values are comparable only among `followup_topics` in the same
response from the same producer and are ordered descending. They must not be
compared across requests, producers, or protocol versions.

### Empty result values and precedence

`empty_reason` is required exactly when `offers` is empty. If multiple causes
apply, the producer selects the first applicable value in this precedence:

| Precedence | Value | Meaning |
| ---: | --- | --- |
| 1 | `consent_missing` | Required user consent is absent, so otherwise eligible Offer processing cannot proceed. |
| 2 | `scene_suppressed` | The current product scene or policy suppresses Offer presentation. |
| 3 | `frequency_capped` | Candidate presentation is blocked by an applicable frequency cap. |
| 4 | `no_material` | Candidates exist but none has a usable action or presentation resource required by the current surface. |
| 5 | `below_relevance_threshold` | No remaining eligible candidate meets the response relevance threshold. |

Only `no_material` and `below_relevance_threshold` permit `alternative_offers`,
and only after the complete main path, including existing `force_offer`, remains
empty and real internal gates permit recommendation. The other three reasons
forbid alternatives. Their presence never removes or reinterprets the main
`empty_reason`. An alternative must still have its own usable action/resources.

### Hook values and baseline

Every Hook requires:

- `subject_offer_id`, which references a main `offers` item in the same response,
  not an `alternative_offers[].offer`;
- `baseline_request_id`, which equals the current request's
  `context.session.previous_request_id`; and
- current evidence that the named field class differs from that baseline.

| Hook kind | Meaning |
| --- | --- |
| `price_change` | Public commercial price or price unit changed. |
| `availability_change` | User-visible availability bounds or availability claim changed. |
| `eligibility_change` | The Offer's eligibility outcome for the current context changed; private targeting details remain undisclosed. |
| `content_change` | Material user-facing title, description, action copy, claim, or creative content changed. |

A Hook does not create a subscription, claim future monitoring, or guarantee
notification delivery.

## Change control

Adding or changing a public field meaning requires an RFC-governed protocol
change. Every new `properties` entry must include a non-empty normative Schema
description, update this reference when its field group or enum family changes,
and pass the field-semantics coverage test before publication.

## Flight price and itinerary facts

`details.data.price_basis` optionally declares `reference` or
`itinerary_total` on supply Offers, and is mandatory in typed Query results.
Omission preserves the existing traveler-composed itinerary quote semantics;
it never defaults to reference. Reference forbids travelers. Every other
Flight requires travelers; existing supply age/seat extensions are optional,
while typed traveler quotes require the request's sufficient age/seat facts.

Every Flight still requires `offline_service`, the admitted Flight category,
a `book` action and current `commercial.price` with explicit `tax_status`.
Unknown tax coverage uses `unknown`. Reference prices may omit the entire
`commercial.quote` when no true observation time is known; all other Flight
prices require `quote.observed_at`. This is when the producer truly observed
the quote, not necessarily a supplier-provided timestamp, and is not a source
generation timestamp. A supplied quote must still have observed_at; optional
valid_until must be later and source-supported. Never invent expiry or add an
observation merely to pass validation. Search fetched_at is a distinct batch
collection fact. Hotel Rate requirements are unchanged.

`details.data.free_baggage_included` is an optional source-reported boolean
for the same displayed fare, including a reference fare. Preserve explicit
`true` and `false`; omit the field when unknown. Never substitute `false` for
unknown, use null, or infer inclusion from another fare or carrier policy.
This boolean establishes no baggage type, weight or piece allowance. Detailed
allowances remain separate quote-specific facts under `fare_details`.

`trip_type` retains one_way with one leg, round_trip with two, and multi_city
with at least two; no new city-return inference applies. Each leg optionally
has positive source `duration_minutes`, including connection waits, at least
the sum of segment durations. Do not sum segment durations to invent a leg
elapsed duration, or subtract clocks at different airports.

Each segment optionally has `stops`. Absence means unknown; `[]` explicitly
means no intermediate stops. Entries are closed objects with `name` and/or
three-uppercase-letter `airport_code`, and optional positive source
`duration_minutes`. A name must contain a non-whitespace character and is a
source location label, possibly a city, not necessarily an airport name.
A name-only stop proves a stop exists but proves no airport identity or city
membership. Duration without a location is invalid. Unknown or zero source
duration must not be asserted as a positive duration; retain known location
facts. Stops within a segment are distinct from connections between segments.
For example `{ "name": "嘉峪关", "name_language": "und" }` preserves a source
city label without inventing an airport code or a stop duration. A source
dwell time MAY populate `duration_minutes` only when its unit is verified as
minutes and its value is a positive integer. An absent or invalid duration is
omitted while the valid location is retained.

For typed Query and Provider matching, `nonstop_only: true` requires exactly
one segment in every leg. The matcher does not consult `stops`; omitted, empty
and nonempty stop facts do not affect that constraint. Their source meanings
and structural validation remain unchanged.

### Flight source-reported airport, aircraft, and stop names

Each segment endpoint MAY carry `airport_full_name` as a closed source-text
object `{ "text": string, "language": string }` and MAY carry a nonblank
`terminal` string. The airport name belongs only to that departure or arrival
endpoint; an airport short name MUST NOT stand in for a missing full name.
Each segment MAY carry closed `planned_aircraft` with required
`name: { text, language }` and `source: "supplier_reported"`. This is the
supplier's planned equipment label, not a standardized aircraft code, actual
operating aircraft, or operating carrier.

Source text must contain a character outside Unicode White_Space plus U+FEFF.
Its language follows the stable v1.0 BCP 47 syntax; `und` declares that the
source language has not been verified. ASCII letters alone do not establish
English. The optional stop `name_language` follows the same syntax and requires
`name`; a source-reported stop label remains in the existing `name` property
so name-only stops remain visible. These source facts are separate from the
Offer `content_language` and from translated city and marketing carrier display
names. Missing facts are omitted, never null. Existing leg and segment
`duration_minutes` and stop three-state semantics remain in force.

Publish this source-facts extension as its own accepted RFC and protected v1.0
revision. Upgrade AON strict readers before producer emission. Old closed
third-party readers may reject an Offer carrying the new keys and must upgrade;
the exact `1.0` selector does not change. Source acceptance, protected
publication, reader deployment, and live producer activation require separate
evidence. Producer activation also requires verified source definitions and a
route/date coverage report approved by the product owner.

Typed Query price.unit is absent or one_time; periodic units cannot describe
reference fares or complete itinerary totals. AON may add display_price only
on public projections, including typed Flight, without changing original tax,
price basis, observation or expiry semantics. Partner and Provider offers
continue to reject display_price and public dispatch identity.

### Flight city and marketing-carrier display names

Each segment's `departure` and `arrival` MAY contain `city_code` (three uppercase
letters) and `city_name` independently. `airport_code` and `local_at` remain
required. A city name identifies the city, not the airport; a city code or name
in a response is not trusted airport-to-city membership evidence for matching.
`marketing_carrier` retains required `code` and MAY include `name`, identifying
the marketing airline rather than the operating airline or booking platform.
Names never replace codes or the carrier-local `flight_number`.

Names are optional, non-null strings containing at least one character outside
Unicode White_Space plus U+FEFF: U+0009–U+000D, U+0020, U+0085, U+00A0,
U+1680, U+2000–U+200A, U+2028, U+2029, U+202F, U+205F, U+3000, U+FEFF.
Preserve valid source text. Omit unavailable names; do not guess from codes or
substitute airport labels. Consumers may prefer names and fall back to codes.

The supplier provides names in the Offer content language. When the actual
returned content language changes, use the corresponding supplied translations
and omit each new name without a target translation. This is a scoped exception
to canonical text fallback for these new fields only. If content language does
not change, preserve source names; a different request language alone does not
prove a remote Offer was translated. When assigning a previously undeclared
content language, omit names whose language cannot be established. Existing
language detection and request fallback priority are unchanged.

The exact `v1.0` selector is unchanged. New readers accept old payloads, but old
closed readers may reject these added keys. Upgrade Schema, service and SDK
readers before producers emit names. Publish through the next unused protected
`protocol-v1.0.0-rN` release with candidate-bound extension admission. Source
merge, protocol publication, SDK distribution, deployment, adapter supply and
page adoption need separate evidence; examples prove none of those rollouts.
