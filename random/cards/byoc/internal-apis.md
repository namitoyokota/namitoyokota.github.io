# Internal APIs

This document defines the interface for interacting with our primary data layer hosted on Supabase. Unlike traditional REST APIs where you manually define every route, Supabase provides an auto-generated, high-performance API that is accessible through a dedicated client-side SDK. This allows our frontend to execute complex queries and mutations directly, leveraging PostgreSQL's full relational power without the need for an intermediate boilerplate backend. By using the Supabase SDK, we benefit from built-in TypeScript support, which ensures that our frontend services (as defined in our User Interface document) stay perfectly in sync with our database schema.

---

## Authentication & Security

All internal API calls are governed by **Row-Level Security (RLS)**. The Supabase SDK automatically attaches the user's **JSON Web Token (JWT)** to every request once they are logged in via Supabase Auth. This means we do not need to manually pass a `userId` in our query parameters; the database implicitly filters the results so that a user can only interact with rows where the `owner_id` matches their authenticated session.

---

## 1. Players Table

The `players` table serves as the directory for all athletes a user is currently tracking. This table acts as a parent record for the specific cards in their inventory.

| **Action (SDK Method)** | **Method** | **Filters / Body** | **Expected Response Object** |
| --- | --- | --- | --- |
| **Fetch All Players** | `.select()` | `*` | `[{ id, name, team, league, status }]` |
| **Add New Player** | `.insert()` | `{ name, team, npb_id, mlb_id }` | `{ id, created_at, ... }` |
| **Update Status** | `.update()` | `{ status: 'transitioned' }` | `{ id, status, updated_at }` |
| **Remove Player** | `.delete()` | `.eq('id', player_id)` | `null` (Success) |

---

## 2. Cards Table

The `cards` table is the heart of the "Bring Your Own Cards" inventory. It stores the metadata for each individual card and links back to the `players` table.

| **Action (SDK Method)** | **Method** | **Filters / Body** | **Expected Response Object** |
| --- | --- | --- | --- |
| **Get Inventory** | `.select()` | `*, players(*)` | `[{ id, item_name, year, grade, players: {...} }]` |
| **Add Card to Box** | `.insert()` | `{ player_id, card_id_ext, grade }` | `{ id, player_id, item_name }` |
| **Edit Card Info** | `.update()` | `{ grade, notes, personal_value }` | `{ id, grade, notes }` |
| **Delete Card** | `.delete()` | `.eq('id', card_uuid)` | `null` (Success) |

---

## 3. Valuations Table

The `valuations` table stores a historical record of price points for cards in the user's inventory. This table is updated via our Vercel Serverless Functions when they fetch data from external price providers.

| **Action (SDK Method)** | **Method** | **Filters / Body** | **Expected Response Object** |
| --- | --- | --- | --- |
| **Get Price History** | `.select()` | `card_id, price, date` | `[{ date, price, provider }]` |
| **Log New Price** | `.insert()` | `{ card_id, price, provider }` | `{ id, price, recorded_at }` |
| **Get Latest Value** | `.select()` | `*` (Order by date desc, limit 1) | `{ price, recorded_at }` |

---

## 4. User Profiles Table

This table stores application-specific settings that are not part of the core Supabase Auth system, such as display preferences or custom collection names.

| **Action (SDK Method)** | **Method** | **Filters / Body** | **Expected Response Object** |
| --- | --- | --- | --- |
| **Get Settings** | `.select()` | `preferences, username` | `{ username, preferences: { theme: 'dark' } }` |
| **Update Settings** | `.update()` | `{ preferences: { theme: 'light' } }` | `{ preferences: { ... } }` |