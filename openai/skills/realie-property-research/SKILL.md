---
name: realie-property-research
description: Research U.S. properties with the Realie MCP tools. Use when the user asks about a specific address or parcel/APN, wants property details (owner, sales history, mortgages, liens, tax assessment, building facts, AVM value), wants to find properties matching filters or near a location, or wants comparable sales to value a property.
---

# Realie property research

The Realie MCP server returns U.S. parcel records. Each successful tool call counts toward the connected Realie plan, so pick the most specific tool and keep page sizes small.

## Pick the tool

| Need | Tool | Notes |
| --- | --- | --- |
| One property by street address | `address_lookup` | `address` + `state` required. Add the ZIP after a comma when you know it (`415 Mission St, 94105`). `city` also needs `county`; if you don't know the county, put the city in `address` (`415 Mission St, San Francisco`). |
| One property by APN or Realie ID | `parcel_lookup` | APN needs `state` + `county`. A `realieParcelId` (`{county FIPS}-{APN}`, e.g. `06075-3720-009`) works alone. |
| Properties matching filters | `property_search` | `state` required; add `county`, `city`, `zipCode`, `address`, `useCode`, `foreclosure` (any filing on record, past or present), or `transferedSince` (days). Use `zipCode` instead of `city` when you have it; the city on record can differ from the one people use. |
| Properties near a point | `location_search` | `latitude`, `longitude`, `radius` in miles (capped at 2). |
| Comparable sales / valuation | `comparables` | Subject `latitude`/`longitude`; filter by beds, baths, sqft, price, `propertyType`, `timeFrame` (months). `house` only leaves out condo units, so duplexes and apartment buildings can appear. Set a size range from the subject when you have one, and point out results that look like more than one home. |
| Properties held by a named owner | `owner_search` | Business research only (see Limits). |

## Workflow

1. Resolve the subject first. Use `address_lookup` (or `parcel_lookup` for an APN) and keep the returned `realieParcelId`, `latitude`, and `longitude`. For a landmark such as a park, use its map coordinates instead.
2. Reuse what you have. Re-fetch the same parcel with `parcel_lookup` and its `realieParcelId`; pass the subject's coordinates straight to `comparables` or `location_search`.
3. Page, don't widen. List tools return at most 10 records per call (`limit` / `maxResults` 1–10). Continue with `offset` (10, 20, ...) only when the user needs more; `comparables` has no next page. To walk a long `property_search` list, pass `cursor` `start`, then the `metadata.nextCursor` from each response. A cursor search can time out with `zipCode` or `address`, or with `city` or `transferedSince` when `useCode` is not set.
4. Report the fields the user asked for and cite the parcel (address + `realieParcelId`). Say plainly when a field is empty; some parcels (e.g. government-owned) have no assessed value.
5. Allow for recording lag. New sales can take months to appear, so a short window such as 30 or 90 days often returns nothing. Try a longer one (`transferedSince` 365, or `timeFrame` 12 or more), and tell the user recent sales may be missing instead of saying there were none.

## Errors

- **No record found (404):** not billed. For an address, retry with only the street and `state` (no city, county, or ZIP), then check the spelling and the street suffix (St, Ave, Dr). Make sure the result is in the city the user meant. If the user has the parcel number, try `parcel_lookup`. For a list, loosen one filter at a time.
- **401 / sign-in prompt:** the user needs to connect their Realie account (OAuth). No API key goes in the config.
- **`free_calls_used`:** the Realie account has used its included calls for this month. Tell the user that more calls this month need both a verified card and on-demand usage (charged per call) turned on in their account at app.realie.ai (a card alone is not enough), and that the included calls reset each month. Don't retry, link to a billing page, or suggest an upgrade.
- **Any other tool error with a `code`:** the connected Realie account cannot make API calls right now. Tell the user what the result's `error` and `action` say; do not suggest plans or upgrades.

## Limits

- Realie is not a consumer reporting agency. Do not use Realie data to decide a person's eligibility for credit, insurance, employment, or housing (including tenant screening).
- Use `owner_search` for business and property research, not to profile individuals.
