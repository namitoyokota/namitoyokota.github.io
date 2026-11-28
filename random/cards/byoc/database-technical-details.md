# Database Technical Details

### Schema Overview

The system utilizes a relational structure to ensure that a change in one area (e.g., correcting a player's name) reflects globally across the user's collection.

| Table | Primary Properties |
| --- | --- |
| **Players** | Player ID, Name, Japanese Name, League, Sport. |
| **Sets** | Set ID, Year, Manufacturer, Set Name, Set Type. |
| **Variations** | Variation ID, Name, Print Run (/99, /5), Rarity Tier. |
| **Master Cards** | Card ID, Relational Links, Ownership JSON, Cost Basis, Query Strings. |
| **Comp History** | Comp ID, Card ID, Sale Price, Sale Date, Grade, Platform Source. |

**Ownership JSON Structure:**
To handle multiple grades for a single card without creating hundreds of rows:
`{ "raw": 5, "psa": { "10": 1, "9": 2 }, "sgc": { "10": 1 } }`