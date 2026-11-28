# Architecture

## Documentation

For documentation, we have chosen [**Notion**](https://www.notion.so/) as our central knowledge hub. Notion is a versatile workspace tool that combines notes, docs, and project management into a single platform, and we selected it because its flexible "block" system is the industry standard for creating interconnected technical wikis. All project documentation, including technical proposals and API blueprints, will be stored within a private workspace to ensure a centralized and organized source of truth.

## Design

For the design phase, we have selected [**Figma**](https://www.figma.com/) to build our interface. Figma is a collaborative web-based interface design tool used to create high-fidelity prototypes, and it was chosen because its vector-based environment is currently the dominant platform for UI/UX professionals globally. The entire user experience for the application will be designed here to ensure a polished product and seamless handoff to development.

## Codebase

For our codebase management, we have chosen [**GitHub**](https://github.com/). GitHub is a cloud-based hosting service for version control that allows developers to manage and track code using Git; it is the most widely used platform in the world, offering robust security features and a massive ecosystem of integrations. The source code will be housed in a private repository located at [https://github.com/namitoyokota/byoc](https://github.com/namitoyokota/byoc) to ensure all intellectual property remains secure.

## Database

For our data persistence, we have chosen [**Supabase**](https://supabase.com/) (PostgreSQL) as our primary database engine. Supabase provides a hosted relational database that is widely recognized for its "backend-as-a-service" capabilities; developers can find detailed implementation guides in the [**Supabase Documentation**](https://supabase.com/docs). We selected this platform because it allows us to build a structured, relational schema while providing instant, real-time data syncing.

## Authentication

For our identity management, we have chosen [**Supabase Auth**](https://supabase.com/auth). Supabase Auth is a complete user management system that handles everything from registration to OAuth integrations; technical details can be found in the [**Auth Reference**](https://supabase.com/docs/guides/auth). By using this service, we can ensure that every user has a unique identifier (`userId`) that acts as the primary key for protecting their private collection data.

## File Storage

For our digital asset management, we have chosen [**Supabase Storage**](https://supabase.com/storage). Supabase Storage is an object storage solution built on top of AWS S3 designed to serve large files like card photos; integration steps are available in the [**Storage Guides**](https://supabase.com/docs/guides/storage). This unified security model allows us to easily restrict image access so that a user’s uploaded card photos are only viewable by them.

## Domain

For our domain registration, we have chosen [**Namecheap**](https://www.namecheap.com/). Namecheap is a popular ICANN-accredited domain registrar known for its user-friendly interface and reliable DNS performance. We have secured [**www.bringyourowncards.com**](http://www.bringyourowncards.com) through this platform at a rate of **$14.98/yr**, ensuring our domain routing remains stable and cost-effective.

## Frontend Server

For our frontend hosting, we have selected [**Vercel**](https://vercel.com/). Vercel is a cloud platform specifically optimized for speed and modern frontend frameworks like React; detailed deployment workflows are documented in the [**Vercel Docs**](https://vercel.com/docs). We chose Vercel because it is the gold standard for frontend deployment, offering an incredible global "Edge" network.

## Backend Server

For our server-side logic, we have chosen [**Vercel Serverless Functions**](https://vercel.com/docs/functions) as our primary execution environment. This "Zero-Server" architecture allows us to run backend code in response to specific events—such as fetching market data from [**Card Hedge AI**](https://www.google.com/search?q=https://www.cardhedge.com/)—without managing a 24/7 server instance. We utilize the [**Vercel Supabase Integration**](https://vercel.com/marketplace/supabase) to automatically sync environment variables (like our `SUPABASE_URL` and `SERVICE_ROLE_KEY`), ensuring a secure, encrypted connection between our logic and our data. This setup provides the scalability of a professional backend while maintaining the ease of use and low overhead of a frontend deployment.

## Architecture

For our system visualization, we use [**Mermaid**](https://mermaid.js.org/). Mermaid is a tool that renders Markdown-style text into visual flowcharts, and it is the preferred choice for developers because it allows diagrams to be version-controlled just like code.

```mermaid
graph TD
    User((User))
    
    subgraph Vercel_Cloud [Vercel: All-in-One Host]
        UI[React App / UI]
        API[Vercel /api Functions]
        V_Edge[Vercel Edge Network]
    end

    subgraph Supabase_Ecosystem [Data Layer]
        Auth[Supabase Auth]
        DB[(PostgreSQL Database)]
        Storage[File Storage]
    end

    subgraph External_APIs [Data Sources]
        T_DB[TheSportsDB]
        C_H[Card Hedge AI]
    end

    %% Connections
    User -->|HTTPS| V_Edge
    V_Edge --> UI
    
    %% UI to Backend logic
    UI -->|Internal Fetch| API
    
    %% API Logic to Data/External
    API -->|Secure API Key| C_H
    API -->|Admin Queries| DB
    
    %% Direct UI to Data (via RLS)
    UI -->|JWT Auth| Auth
    UI -->|Direct Queries| DB
    UI -->|Image Uploads| Storage
```