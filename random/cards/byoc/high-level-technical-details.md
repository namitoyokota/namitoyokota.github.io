# High Level Technical Details

- **Frontend:** React (Vite) + Tailwind CSS + Shadcn UI.
- **Deployment:** Vercel (for high-performance hosting and CI/CD).
- **State Management:** TanStack Query for efficient data fetching and caching.
- **Database Architecture:** A hybrid approach using **Google Sheets API** (for user-owned portability) and **Supabase** (for project-owned relational logic and auth).
- **Data Visualization:** **Recharts** (integrated via Shadcn) for the Box Plot and price distribution charts.
- **Authentication:** Google OAuth 2.0 (to grant permission to the user's Google Sheet).