# User Experience Details

- **The Dual-View Strategy:**
    - **Management View (The Grid):** A data-dense interface optimized for rapid editing and technical analysis.
    - **Portfolio View (The Gallery):** A visually prestigious display mode for the public, focusing on card art and "flexing."
- **Search & Filter UX:** Global command bars (CMD+K) to quickly jump between players or sets.
- **Responsive Visualization:** Box Plot charts optimized for mobile devices, specifically for use at live card shows.
- **Privacy Settings:** A "Privacy Mask" toggle to choose which data points (like Cost Basis) are hidden on public portfolios.

---

### 1. Global Navigation & Layout

We use a standard sidebar layout, built using Shadcn's navigation primitives.

Plaintext

`+-------------------------------------------------------------+
|  [BYOC Logo]                                                |
|  [CMD+K Search]              [User Profile / Public Portfolio] |
+-------------------------------------------------------------+
|            |                                                 |
| SIDEBAR    |  CONTENT AREA (Dynamically loaded based         |
| [Collection]  |               on selection)                   |
| - Cards ** |                                                 |
| - Tables   |                                                 |
|   - Players|                                                 |
|   - Sets   |                                                 |
|   - Vars   |                                                 |
|            |                                                 |
| [Tools]    |                                                 |
| - Comps    |                                                 |
| - Imports  |                                                 |
|            |                                                 |
+------------+-------------------------------------------------+`

---

### 2. Main Page: Master Cards Dashboard

This is the primary workspace. It is the only page that features the core "intelligence" views: the calculated total values, the view toggles, and the statistical Box Plot.

We implement the `Shadcn <Tabs>` component to switch between the dense **Table View** and the visual **Card View**.

### A. Master Cards (Table View / MVP Default)

This layout is optimized for bulk analysis and rapid navigation.

Plaintext

`+-----------------------------------------------------------------+
|  Header: Master Collection Dashboard                            |
|  [+ Add New Card]  [Total Value: $45,200]  [Search (CMD+K)]       |
+-----------------------------------------------------------------+
|  <TabsList> [Table View]  [Card View] </TabsList>               |
+-----------------------------------------------------------------+
|                                                                 |
|  [Shadcn <DataTable>] (TanStack Table)                          |
|  +------------------------------------------------------------+ |
|  | SELECT | IMAGE | PLAYER/SET/VAR (Merged) | OWNERSHIP | EST VALUE | COMP RANGE | LINKS | ACTIONS | |
|  +--------+-------+-------------------------+-----------+-----------+------------+-------+---------+ |
|  |   []   | [Img] | 2018 Topps Chrome       | Raw (5)   |   $850    | [Recharts] | [E]   | [...]   | |
|  |        |       | Shohei Ohtani #1 Ref    | PSA 10 (1)|           |   Min|Median|Max | [Y]   |         | |
|  +--------+-------+-------------------------+-----------+-----------+------------+-------+---------+ |
|  |   []   | [Img] | 2001 Upper Deck         | Raw (2)   |   $2,100  | [Recharts] | [E]   | [...]   | |
|  |        |       | Ichiro Suzuki #271 Base | PSA 9 (1) |           |   Min|Median|Max | [Y]   |         | |
|  +------------------------------------------------------------+ |
|                                                                 |
+-----------------------------------------------------------------+`

- **UX Note: Comp Range (Box Plot):** This is a read-only integration of **Recharts**. Within each table cell, it shows a minimal visualization: a line (the total range) and a small central marker (the median). This gives the user an instant assessment of market volatility for that specific card row.

---

### B. Master Cards (Card View / "Portfolio" Toggle)

When the user toggles to "Card View," the focus shifts to high-resolution visuals. This is a read-only portfolio layout using Shadcn's grid.

Plaintext

`+-----------------------------------------------------------------+
|  Header: Master Collection Dashboard                            |
+-----------------------------------------------------------------+
|  <TabsList> [Table View]  [Card View] </TabsList>               |
+-----------------------------------------------------------------+
|                                                                 |
|  [Shadcn <Card> Grid Layout]                                     |
|  +--------------+  +--------------+  +--------------+           |
|  | [Image]      |  | [Image]      |  | [Image]      |           |
|  |              |  |              |  |              |           |
|  | Ohtani / #1  |  | Ichiro / #271|  | Jeter / #1   |           |
|  | Est: $850    |  | Est: $2,100  |  | Est: $15,200 |           |
|  | PSA 10 (1)   |  | Raw (2)      |  | PSA 10 (1)   |           |
|  |              |  |              |  |              |           |
|  +--------------+  +--------------+  +--------------+           |
|                                                                 |
+-----------------------------------------------------------------+`

---

### 3. Individual Table Management (Players, Sets, Variations)

As per your suggestion, every relational table owned by the user has its own page. Since these are primary metadata sources (not intelligence dashboards), they focus purely on **CRUD** (Create, Read, Update, Delete) for advanced collectors managing their own checklists.

These pages use the `Shadcn <DataTable>` component for a standard relational grid view, which the user can toggle to a list/card view if they prefer. The primary differentiator is the absence of the Box Plot, as we are managing data sources, not valuation.

### Example: Players Management Page (Grid View)

Plaintext

`+-----------------------------------------------------------------+
|  Header: Players Database                                       |
|  [+ Add New Player]  [Total Players: 154] [Search...]             |
+-----------------------------------------------------------------+
|  <TabsList> [Table View]  [List View] </TabsList>                |
+-----------------------------------------------------------------+
|                                                                 |
|  [Shadcn <DataTable>]                                            |
|  +------------------------------------------------------------+ |
|  | NAME (US)       | NAME (JA) (Optional) | SPORT / LEAGUE    | TOTAL CARDS OWNED (Calc) | ACTIONS | |
|  +-----------------+----------------------+--------------------+-------------------------+---------+ |
|  | Shohei Ohtani   | 大谷 翔平              | MLB / AL          |          120            | [...]   | |
|  +-----------------+----------------------+--------------------+-------------------------+---------+ |
|  | Ichiro Suzuki   | 鈴木 一朗              | MLB / NPB         |          310            | [...]   | |
|  +-----------------+----------------------+--------------------+-------------------------+---------+ |
|  | Derek Jeter     | N/A                  | MLB / AL          |          12             | [...]   | |
|  +-----------------+----------------------+--------------------+-------------------------+---------+ |
|                                                                 |
+-----------------------------------------------------------------+`

---

### 4. Editing & Deleting Logic

To maintain the high-speed workflow of an advanced collector, editing data needs to be immediate. We avoid navigating away from the main table, as this slows down multi-card edits.

Instead, all CREATE, EDIT, and DELETE operations will occur within a modal overlay using the `Shadcn <Dialog>` component.

### Example: The Edit Card Dialog

When a user clicks the "Actions" menu (`...`) on any row and selects "Edit," this modal appears. It contains all properties for that entry.

Plaintext

`+---------------------------------------------------------+
| [DIALOG HEADER: Edit Card Profile]                     [X] |
+---------------------------------------------------------+
|                                                         |
| [Select Player] -> (Populated by Players Table)          |
| [Select Set]   -> (Populated by Sets Table)             |
| [Select Var]   -> (Populated by Variations Table)       |
|                                                         |
| --- OWNERSHIP (JSON Editor) ---                           |
| [Raw]          : [ 5 ]                                  |
| [PSA Grade 10] : [ 1 ]                                  |
| [BGS Grade 9.5]: [ 0 ]                                  |
|                                                         |
| [Cost Basis (Total Spent)]: [ $550 ]                    |
|                                                         |
| [Value Query] : [ 2018 Topps Refractor Ohtani #1 -psa] |
|                                                         |
| [Upload Image] : [ Drag & Drop ]                        |
|                                                         |
| +-----------------------------------------------------+ |
| | [DELETE ENTRY (Red Button)]   [Cancel]  [Save Changes]| |
| +-----------------------------------------------------+ |
|                                                         |
+---------------------------------------------------------+`

- **UX Note: The Delete Action:** The "Delete" button is placed inside this dialog, requiring the user to explicitly open an entry before destroying data. This, combined with a **confirmation pop-up**, prevents accidental deletion while managing large lists.