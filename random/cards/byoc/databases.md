# Databases

# Supabase

Supabase is an open-source Firebase alternative that provides a comprehensive suite of backend tools designed to scale with your application. It is primarily known for offering a hosted PostgreSQL database, built-in Authentication, and Edge Functions, allowing frontend developers to manage complex backends without writing custom server code.

---

# Architecture

```mermaid
erDiagram
    PLAYERS ||--o{ CARDS : "links to"
    SETS ||--o{ VARIATIONS : "defines"
    VARIATIONS ||--o{ CARDS : "links to"
    SETS ||--o{ CARDS : "references"

    PLAYERS {
        uuid id PK
        string name
        string team
        string league
        string sport
    }

    SETS {
        uuid id PK
        int year
        string brand
        string series
    }

    VARIATIONS {
        uuid id PK
        uuid setId FK
        string name
        string type
        string rarity
        int printRun
    }

    CARDS {
        uuid id PK
        uuid playerId FK
        uuid setId FK
        uuid variationId FK
        int serialNum
        string queryString
    }
```

---

# Table

## 1. Players Table

Independent table to manage athlete metadata.

| **Display Property** | **DB Property Name** | **Type** | **UI Element** | **Description** | **API Integration** | **Examples** |
| --- | --- | --- | --- | --- | --- | --- |
| **User ID** | `userId` | UUID | Hidden | Unique identifier for the account owner. | Auth Provider | `user_123...` |
| **Player ID** | `id` | UUID | Hidden | Unique identifier for the player. | Internal DB | `550e8400...` |
| **Name** | `name` | String | Input (Text) | Full name of the athlete. | TheSportsDB | `Masataka Yoshida` |
| **Sport** | `sport` | String | Hardcoded Dropdown | The sport category. (See Options below) | TheSportsDB | `Baseball` |
| **League** | `league` | String | Hardcoded Dropdown | Primary league. (See Options below) | TheSportsDB | `MLB` |
| **Total Owned** | `totalOwned` | Number | Badge | Calculated sum of user's inventory. | Internal Logic | `4` |

### Hardcoded Options

- **sportsOptions:** `Baseball`, `Basketball`, `Football`, `Hockey`, `Soccer`, `Racing`, `MMA`, `Wrestling`, `Golf`, `Tennis`, `Boxing`, `Cricket`, `Other`
- **leagueOptions:** `MLB`, `NPB`, `NBA`, `NFL`, `NHL`, `MLS`, `EPL`, `F1`, `NASCAR`, `UFC`, `PGA`, `NCAA`, `Other`

## 2. Sets Table

Independent table to manage product release metadata.

| **Display Property** | **DB Property Name** | **Type** | **UI Element** | **Description** | **API Integration** | **Examples** |
| --- | --- | --- | --- | --- | --- | --- |
| **User ID** | `userId` | UUID | Hidden | Unique identifier for the account owner. | Auth Provider | `user_123...` |
| **Set ID** | `id` | UUID | Hidden | Unique identifier for the set. | Internal DB | `721f9511...` |
| **Year** | `year` | Number | Hardcoded Dropdown | The release year of the product. | SportsCardsPro | `2024` |
| **Brand** | `brand` | String | Hardcoded Dropdown | Manufacturer name. (See Options below) | SportsCardsPro | `Bowman` |
| **Series** | `series` | String | Input (Text) | Specific product line. | SportsCardsPro | `Baseball` |
| **Total Owned** | `totalOwned` | Number | Badge | Calculated sum of all cards in this set. | Internal Logic | `15` |

### Hardcoded Options

- **brandOptions:** `Topps`, `Panini`, `Upper Deck`, `Bowman`, `BBM`, `Donruss`, `Leaf`, `Pinnacle`, `Fleer`, `Skybox`, `Epoch`, `Score`, `O-Pee-Chee`, `Other`

## 3. Variations Table

Independent table to manage release parallels, inserts, or styles linked to a parent set.

| **Display Property** | **DB Property Name** | **Type** | **UI Element** | **Description** | **API Integration** | **Examples** |
| --- | --- | --- | --- | --- | --- | --- |
| **User ID** | `userId` | UUID | Hidden | Unique identifier for the account owner. | Auth Provider | `user_123...` |
| **Variation ID** | `id` | UUID | Hidden | Unique identifier for the variation line. | Internal DB | `910d1122...` |
| **Set ID** | `setId` | UUID | Dropdown | Link to parent Internal Set record. | Internal DB | `721f9511...` |
| **Name** | `name` | String | Input (Text) | Parallel/Insert design line variant name. | SportsCardsPro | `Anime` |
| **Type** | `type` | String | Hardcoded Dropdown | Category of print style. (See Options below) | SportsCardsPro | `Insert` |
| **Rarity** | `rarity` | String | Input (Text) | Rarity marker tags. | SportsCardsPro | `Case Hit` |
| **Print Run** | `printRun` | Number | Input (Number) | Total target production volume (denominator). | SportsCardsPro | *null* |
| **Total Owned** | `totalOwned` | Number | Badge | Calculated sum of user's cards matching this style. | Internal Logic | `2` |

### Hardcoded Options

- **variationTypeOptions:** `Base`, `Parallel`, `Insert`, `Autograph`, `Relic`, `Auto-Relic`, `Printing Plate`, `Buyback`, `Other`

## 4. Cards Table

The main inventory repository linking actual user card assets directly to player, set, and variation metadata.

| **Display Property** | **DB Property Name** | **Type** | **UI Element** | **Description** | **API Integration** | **Examples** |
| --- | --- | --- | --- | --- | --- | --- |
| **User ID** | `userId` | UUID | Hidden | Unique identifier for the account owner. | Auth Provider | `user_123...` |
| **Card ID** | `id` | UUID | Hidden | Unique identifier for entry. | Internal DB | `112e3344...` |
| **Player** | `playerId` | UUID | Dropdown | Link to Internal Player record. | Internal DB | `550e8400...` |
| **Set** | `setId` | UUID | Dropdown | Link to Internal Set record. | Internal DB | `721f9511...` |
| **Variation** | `variationId` | UUID | Dropdown | Link to Internal Variation record. | Internal DB | `910d1122...` |
| **Serial Number** | `serialNum` | Number | Input (Number) | Stamped production identifier (numerator). | Manual | *null* |
| **Image URL** | `imageUrl` | String | Image Picker | Display asset thumbnail path. | Card Hedge AI | `https://...` |
| **Query String** | `queryString` | String | Input (Text) | Master string utilized for automated price fetches. | Card Hedge AI | `Masataka Yoshida 2024 Bowman Anime` |

---

# Example Data

### Players

| **id (UUID)** | **name** | **team** | **league** | **sport** |
| --- | --- | --- | --- | --- |
| `p-suzuki` | Seiya Suzuki | Chicago Cubs | MLB | Baseball |
| `p-toritani` | Takashi Toritani | Chiba Lotte Marines | NPB | Baseball |
| `p-yoshida` | Masataka Yoshida | Boston Red Sox | MLB | Baseball |
| `p-imanaga` | Shota Imanaga | Chicago Cubs | MLB | Baseball |
| `p-yamamoto` | Yoshinobu Yamamoto | Los Angeles Dodgers | MLB | Baseball |
| `p-ichiro` | Ichiro Suzuki | Seattle Mariners | MLB | Baseball |
| `p-imai` | Tatsuya Imai | Saitama Seibu Lions | NPB | Baseball |
| `p-murakami` | Munetaka Murakami | Tokyo Yakult Swallows | NPB | Baseball |
| `p-sugano` | Tomoyuki Sugano | Yomiuri Giants | NPB | Baseball |

### Sets

| **id (UUID)** | **year** | **brand** | **series** |
| --- | --- | --- | --- |
| `s-topps-21` | 2021 | Topps | NPB |
| `s-bowman-24` | 2024 | Bowman | Baseball |
| `s-bowman-25` | 2025 | Bowman | Baseball |
| `s-bbm-17` | 2017 | BBM | Rookie Edition |
| `s-bbm-16` | 2016 | BBM | Rookie Edition |
| `s-bbm-18` | 2018 | BBM | Rookie Edition |
| `s-bnpb-22` | 2022 | Bowman | NPB |

### Variations

| **id (UUID)** | **setId (UUID)** | **name** | **type** | **rarity** | **printRun** |
| --- | --- | --- | --- | --- | --- |
| `v-21topps-1of1` | `s-topps-21` | 1/1 Rayfoil | Parallel | 1/1 | 1 |
| `v-21topps-1986` | `s-topps-21` | 1986 Insert Rayfoil | Insert | Short Print | *null* |
| `v-24bowman-anime` | `s-bowman-24` | Anime | Insert | Case Hit | *null* |
| `v-25bowman-anime` | `s-bowman-25` | Anime | Insert | Case Hit | *null* |
| `v-17bbm-base` | `s-bbm-17` | Base Rookie | Base | Base | *null* |
| `v-16bbm-base` | `s-bbm-16` | Base Rookie | Base | Base | *null* |
| `v-18bbm-base` | `s-bbm-18` | Base Rookie | Base | Base | *null* |
| `v-22bnpb-saikou` | `s-bnpb-22` | Saikou Insert | Insert | Insert | *null* |

### Cards

| **id (UUID)** | **playerId (UUID)** | **setId (UUID)** | **variationId (UUID)** | **serialNum** | **queryString** |
| --- | --- | --- | --- | --- | --- |
| `c-001` | `p-suzuki` | `s-topps-21` | `v-21topps-1of1` | 1 | Seiya Suzuki 2021 Topps NPB 1/1 Rayfoil |
| `c-002` | `p-toritani` | `s-topps-21` | `v-21topps-1of1` | 1 | Takashi Toritani 2021 Topps NPB 1/1 Rayfoil |
| `c-003` | `p-yoshida` | `s-topps-21` | `v-21topps-1986` | *null* | Masataka Yoshida 2021 Topps NPB 1986 Rayfoil |
| `c-004` | `p-yoshida` | `s-bowman-24` | `v-24bowman-anime` | *null* | Masataka Yoshida 2024 Bowman Anime |
| `c-005` | `p-imanaga` | `s-bowman-24` | `v-24bowman-anime` | *null* | Shota Imanaga 2024 Bowman Anime |
| `c-006` | `p-yamamoto` | `s-bowman-24` | `v-24bowman-anime` | *null* | Yoshinobu Yamamoto 2024 Bowman Anime |
| `c-007` | `p-ichiro` | `s-bowman-25` | `v-25bowman-anime` | *null* | Ichiro Suzuki 2025 Bowman Anime |
| `c-008` | `p-imai` | `s-bbm-17` | `v-17bbm-base` | *null* | Tatsuya Imai 2017 BBM Rookie Edition |
| `c-009` | `p-imanaga` | `s-bbm-16` | `v-16bbm-base` | *null* | Shota Imanaga 2016 BBM Rookie Edition |
| `c-010` | `p-murakami` | `s-bbm-18` | `v-18bbm-base` | *null* | Munetaka Murakami 2018 BBM Rookie |
| `c-011` | `p-yoshida` | `s-bnpb-22` | `v-22bnpb-saikou` | *null* | Masataka Yoshida 2022 Bowman NPB Saikou |
| `c-012` | `p-sugano` | `s-bnpb-22` | `v-22bnpb-saikou` | *null* | Tomoyuki Sugano 2022 Bowman NPB Saikou |