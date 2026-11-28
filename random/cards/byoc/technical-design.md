# Technical Design

**Status:** Draft | **Owner:** Project Lead

## 1. Executive Summary

**BYOC** is a web-based card collection management system specifically engineered for advanced and experienced sports card collectors. Unlike entry-level trackers, BYOC is designed for power users who already have a clear strategy and know exactly which players, sets, and variations they are targeting. It provides a "Bring Your Own Data" model, allowing collectors to maintain ownership of their records via a flexible database while leveraging a React-based interface for precise market comps, multi-platform search generation, and public portfolio sharing.

## 2. System Architecture

The application will be a Single Page Application (SPA) built with a focus on high-speed data manipulation and customizability.

- **Frontend:** React (Vite) + Tailwind CSS + Shadcn UI.
- **State Management:** TanStack Query.
- **Charts**: Recharts.
- **Database:** Google Sheets API (User-owned) or Supabase (Platform-owned).
- **Deployment:** Vercel.
- **Codebase**: GitHub.

## 3. Data Schema & Database Logic

To achieve the precision required by advanced collectors, the system uses a relational approach to build a "Master Card Table."

### 3.1 Relational Tables

- **Players:** User-defined list of athletes (e.g., Ichiro Suzuki, Shohei Ohtani).
- **Sets:** User-defined sets (e.g., 2001 Upper Deck, 2018 Topps Chrome).
- **Variations:** Specific parallels or inserts (e.g., Gold Refractor, Holofoil, Auto).

### 3.2 Master Cards Table

By combining the above entities, the system generates a unique **Cards** list. Each entry tracks:

- **Quantity & Condition:** Ownership totals segmented by Raw, PSA 10, PSA 9, and other grading services.
- **Platform Queries:** Dynamic search strings for buying platforms (eBay, Yahoo Auctions, Alt, etc.).
- **Valuation Logic:** Dedicated query strings specifically for fetching market comps.

### 3.3 Table Schema & Property Definitions

#### **Table 1: Players**

*The source of truth for athletes in your collection.*

- **Player ID:** (UUID) Unique identifier.
- **Name:** Full name (e.g., "Ichiro Suzuki").
- **Japanese Name:** (Optional) For searching Yahoo Auctions Japan.
- **League/Sport:** (e.g., "MLB", "NPB").
- **Total Ownership Count:** (Calculated) Total cards owned for this player.

#### **Table 2: Sets**

*The source of truth for specific card releases.*

- **Set ID:** (UUID) Unique identifier.
- **Year:** (e.g., "2001").
- **Manufacturer:** (e.g., "Upper Deck", "Topps").
- **Set Name:** (e.g., "Chrome", "Victory").
- **Set Type:** (e.g., "Base", "Insert", "Update").

#### **Table 3: Variations**

*Defines the specific parallel or unique attribute of a card.*

- **Variation ID:** (UUID) Unique identifier.
- **Variation Name:** (e.g., "Refractor", "Gold Border", "Auto").
- **Print Run / Numbering:** (e.g., "/99", "/5").
- **Rarity Tier:** (Optional) Custom tag for filtering.

#### **Table 4: Master Cards (The "Central Hub")**

*This table joins the three above to create a specific card profile.*

- **Card ID:** (UUID) Unique identifier.
- **Relational Links:** `Player ID`, `Set ID`, `Variation ID`.
- **Ownership Data (Objects):**
    - **Raw:** (Integer) Count of un-graded cards.
    - **PSA Grades:** (JSON/Array) e.g., `{ "PSA_10": 2, "PSA_9": 1 }`.
    - **Other Graders:** (JSON/Array) e.g., `{ "BGS_9.5": 1, "SGC_10": 0 }`.
- **Cost Basis Total:** Total amount spent on this card entry across all copies.
- **Value Query String:** The specific string used to pull market data.
- **Platform Links:** Generated URLs for eBay, Yahoo Auctions, Alt, etc.

#### **Table 5: Comp History (Performance Tracking)**

*Used to generate the Box Plot and historical charts.*

- **Comp ID:** (UUID).
- **Card ID:** Reference to Master Cards.
- **Sale Price:** The numeric price of a recent sale.
- **Sale Date:** When the transaction occurred.
- **Grade of Sale:** The grade of the specific sale (Raw vs PSA 10).
- **Platform Source:** Where the sale took place (eBay, Goldin, etc.).

## 4. Core Features & Requirements

### 4.1 Advanced Comp Engine

- **Market Precision:** Integration with eBay Browse API and Card Ladder to pull recent sold data.
- **Statistical Analysis:** A visual "Box Plot" style chart for each card. This will display the range between the lowest and highest comps, allowing the user to filter out outliers and determine the most accurate "Estimated Value" at a glance.

### 4.2 Multi-Platform Search Generator

- Provides one-click navigation to eBay, Yahoo Auctions, Fanatics Collect, Alt, and Goldin.
- Generates deep-links using user-defined parameters for player, set, and grade.

### 4.3 Public Portfolio

- A read-only, gallery-style interface (similar to a photographer’s portfolio) to showcase a user’s collection to the public or potential trade partners.

## 5. Research & Brainstorming (Immediate Next Steps)

- **Multi-Query Logic:** Research the optimal UX for managing multiple search queries per card. A single card entry may require distinct strings for buying (e.g., searching for "Raw" to grade) vs. comping (e.g., tracking "PSA 10" market moves).
- **API Rate Limiting:** Evaluate the limitations of connecting Google Sheets with live market APIs to ensure data remains "live" without hitting usage caps.
- **UX/UI Mockup & Portfolio Aesthetic:** Design a high-fidelity mockup that balances the "dense information" needs of a spreadsheet with the "visual prestige" of a professional portfolio. Research should focus on:
    - **The "Dual-View" Toggle:** Designing a seamless transition between a "Data-Dense List View" (for active management and comp analysis) and a "High-Resolution Gallery View" (for public showcasing).
    - **The Box Plot Integration:** Determining the most intuitive way to overlay statistical sale data (low, high, and median) without cluttering the card detail view.
    - **Mobile Utility:** Creating a "Quick-Add" mobile interface optimized for use at live card shows, allowing for rapid entry of Players, Sets, and Variations.

## 6. Implementation Phases

### Phase 1: The Foundation

- Establish React environment and Shadcn UI components.
- Implement Google OAuth 2.0 or Supabase connection.
- Build the core "Data Grid" for managing the Players, Sets, and Variations tables.

### Phase 2: The Intelligence Layer

- Develop the logic to merge relational tables into the Master Cards Table.
- Build the `SearchQueryBuilder` utility for multi-platform deep-linking.
- Integrate market APIs to populate the initial "Comp" data points.

### Phase 3: Visualization & Portfolio

- Develop the Box Plot visualization for comp data.
- Create the dynamic routing system for public-facing portfolio URLs.
- Refine the mobile-responsive UI for "on-the-go" checking at card shows.