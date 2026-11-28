# External APIs

This document outlines the third-party data providers that power the advanced automation features of the **Bring Your Own Cards (BYOC)** application platform. Integrating these specialized APIs moves the system beyond manual data entry, enabling autocomplete searching, universal condition analysis, and real-time portfolio market valuations.

## 1. TheSportsDB

[**TheSportsDB**](https://www.thesportsdb.com/) handles our athlete metadata layer. It is used to run fuzzy text searches against real-world rosters to instantly auto-populate and standardize our local **Players Library** with official athlete names, sports, leagues, and thumbnail headshots.

- **Authentication:** API Key (via X-API-KEY header for v2 or URL path for v1).
- **Cost:** Free for non-commercial development (using test key 123); $10/month via Patreon for a production API key.

| **Endpoint** | **Method** | **Params / Body** | **Expected Response (Key Fields)** |
| --- | --- | --- | --- |
| /searchplayers.php | GET | p (Player Name query string) | players: [{ idPlayer, strPlayer, strTeam, strSport, strThumb }] |
| /lookupplayer.php | GET | id (TheSportsDB Player ID) | players: [{ strBiographyEN, strHeight, strWeight, strPosition }] |

## 2. SportsCardsPro

[**SportsCardsPro**](https://www.sportscardspro.com/) provides our structured release catalog. It handles fuzzy text queries for product names to auto-populate our global **Sets Library** and its nested **Variations table** with exact release years, manufacturers, brand lines, card numbers, and parallel types.

- **Authentication:** Static Token (via t query parameter).
- **Cost:** Premium Subscription required (~$30/month for active API endpoint access).

| **Endpoint** | **Method** | **Params / Body** | **Expected Response (Key Fields)** |
| --- | --- | --- | --- |
| /api/products | GET | t (Token), q (Fuzzy query string) | products: [{ id, product-name, console-name (Used for Set classification) }] |
| /api/product | GET | t (Token), id (SportsCardsPro item ID) | { "status": "success", "id": "...", "product-name": "...", "year": "..." } |

## 3. GemRate Partner API

[**GemRate**](https://www.gemrate.com/partner) acts as our universal population and authentication data layer. It aggregates grading figures across all major services (PSA, BGS, SGC, CGC) to display a card's aggregate **total population counts** and calculate its **Gem Rate percentage** (how frequently a version scores a perfect 10).

- **Authentication:** Secret Token via Authorization headers.
- **Cost:** Commercial Partner API pricing tier (available upon custom inquiry).

| **Endpoint** | **Method** | **Params / Body** | **Expected Response (Key Fields)** |
| --- | --- | --- | --- |
| /v1/cert-lookup | POST | { "grader": string, "cert": string } | { gemrate_id, universal_gemrate_id, grade, total_population, gem_rate } |
| /v1/hybrid-population-data | POST | { "gemrate_id": string } | { total_population, grade_distribution: { g10: int, g9: int }, gem_rate } |

## 4. Card Hedge AI

[**Card Hedge AI**](https://api.cardhedger.com/docs) serves as our high-frequency valuation framework. Once a physical card is logged to a user's collection, this API maps the unified system query strings to real-time secondary marketplace sales indexes to pull live **market pricing** metrics (Market Low, High, Median, and Last Sold).

- **Authentication:** API Key (via X-API-Key header).
- **Cost:** $99.99/year for Platinum level access; custom tier options for commercial distribution.

| **Endpoint** | **Method** | **Params / Body** | **Expected Response (Key Fields)** |
| --- | --- | --- | --- |
| /v1/cards/card-match | POST | { "search": string } | match: { card_id, confidence_score, suggested_price, fmv } |
| /v1/prices/get-by-id | POST | { "card_id": string } | { marketLow, marketHigh, marketMedian, mostRecent } |