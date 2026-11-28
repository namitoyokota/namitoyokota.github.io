# User Interface

## Technology

We are using a modern, utility-first stack that prioritizes speed, type safety, and a premium developer experience.

- **React:** A JavaScript library for building user interfaces; it serves as the core framework for our application logic and component-based architecture.
- **Tailwind CSS:** A utility-first CSS framework used for rapid UI development; it is the industry standard for maintaining design consistency without writing custom CSS files.
- **Shadcn/UI:** A collection of re-usable components built using Radix UI and Tailwind; it allows us to "own" the component code rather than relying on an external library.
- **Recharts:** The charting library integrated with Shadcn/UI; it provides a composable way to build data visualizations like collection value over time.
- **Lucide React:** The default icon library for Shadcn/UI; it provides a clean, consistent set of vector icons for the entire platform.
- **TanStack Query (React Query):** An asynchronous state management library used for fetching, caching, and updating data; it is essential for handling the complex data synchronization between Supabase and the UI.

---

## File Structure

We follow the **Bulletproof React** architecture, which is a scalable and maintainable pattern for React applications. This standard groups code by **feature** rather than file type. Each feature folder (like `cards` or `players`) is a self-contained module containing its own UI components and internal API logic. This keeps the codebase modular, making it significantly easier to navigate as the "Bring Your Own Cards" platform expands.

```
src/
├── assets/            # Static files (images, icons, etc.)
├── components/        # Shared global UI (Buttons, Inputs, Modals)
├── config/            # Global constants and environment variables
├── features/          # Feature-based modules (The core logic)
│   ├── players/       # Player management feature
│   │   ├── api/       # player-service.ts: Internal Supabase calls for players
│   │   ├── components/# Player-specific UI (Profile cards, stats)
│   │   └── types/     # TypeScript interfaces for player data
│   ├── cards/         # Card inventory feature
│   │   ├── api/       # card-service.ts: Internal Supabase calls for inventory
│   │   └── components/# Inventory grids, card detail views, and filters
│   └── auth/          # Authentication and user profile logic
│       └── api/       # auth-service.ts: Login/Signup/Session logic
├── hooks/             # Shared custom React hooks
├── lib/               # Shared library configs (supabase-client.ts)
├── providers/         # Global context providers (QueryClient, Theme)
├── routes/            # Application Page Entry Points
│   ├── login.tsx      # Entry: Traditional and Magic Link login
│   ├── signup.tsx     # Entry: New user registration
│   ├── dashboard.tsx  # View: High-level stats and collection value
│   ├── inventory.tsx  # View: Searchable table of owned cards
│   ├── players.tsx    # View: Players library and transition tracker
│   └── settings.tsx   # View: Profile and API preference management
├── services/          # External API Integration Layer (Third-Party)
│   ├── sportsdb.ts    # Logic for TheSportsDB (Player/Team metadata)
│   ├── cardhedge.ts   # Logic for Card Hedge AI (Market intelligence)
│   ├── sportscard.ts  # Logic for SportsCardsPro (Quick appraisals)
│   └── entity.ts      # Logic for Entity Sport (NPB data & transitions)
├── types/             # Global TypeScript type definitions
└── utils/             # Global utility functions (formatters, calculations)
```