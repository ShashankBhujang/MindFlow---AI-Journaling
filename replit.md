# MindFlow - AI Journal

## Overview

MindFlow is an AI-powered journaling and mood-tracking web application designed to help users reflect on their thoughts, track their emotional well-being, and gain insights through AI-generated summaries. The application features a clean, minimalist dark-themed interface optimized for desktop use (1440px width), with a focus on calm aesthetics and user-friendly interactions.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript, using Vite as the build tool and development server.

**Routing**: Client-side routing implemented with Wouter, a lightweight routing library. The application supports the following routes:
- Dashboard (`/`)
- Journal timeline (`/journal`)
- New entry creation (`/journal/new`)
- Entry editing (`/journal/edit/:id`)
- Analytics (`/analytics`)
- Settings (`/settings`)

**State Management**: TanStack Query (React Query) for server state management, providing caching, background updates, and optimistic updates for journal entries.

**UI Component Library**: Shadcn/ui components built on Radix UI primitives, providing accessible and customizable components. The design system follows the "new-york" style with dark theme as default.

**Styling**: Tailwind CSS with custom theme configuration, featuring:
- Dark-first color scheme with gradient backgrounds
- Custom color palette (Lavender primary, Sky Blue accent)
- Consistent spacing scale and border radius
- CSS custom properties for theming

**Form Handling**: React Hook Form with Zod validation for type-safe form inputs and validation.

### Backend Architecture

**Server Framework**: Express.js running on Node.js with TypeScript support.

**API Design**: RESTful API with the following endpoints:
- `GET /api/entries` - Retrieve all journal entries
- `GET /api/entries/:id` - Retrieve a specific entry
- `POST /api/entries` - Create a new entry
- `PUT /api/entries/:id` - Update an existing entry
- `DELETE /api/entries/:id` - Delete an entry
- `GET /api/analytics` - Retrieve analytics data for date ranges

**Data Validation**: Zod schemas for runtime type checking and validation of incoming requests.

**Development Setup**: Vite middleware integration for hot module replacement during development, with custom error overlay and dev tools.

### Data Storage

**Database**: PostgreSQL (via Neon serverless) with connection pooling.

**ORM**: Drizzle ORM for type-safe database queries and schema management.

**Schema Design**: Single table architecture for journal entries:
- `id` (UUID primary key)
- `content` (text, required)
- `mood` (enum: happy, sad, angry, anxious, neutral, excited)
- `energy` (integer 1-100)
- `keywords` (text array)
- `summary` (text, AI-generated)
- `createdAt` (timestamp)

**Migration Strategy**: Drizzle Kit for schema migrations with configuration in `drizzle.config.ts`.

### Key Features

**Journal Entry Management**:
- Create, read, update, and delete journal entries
- Mood tracking with six predefined emotions (emoji-based selection)
- Energy level tracking (1-100 scale using slider input)
- Automatic keyword extraction from entry content
- AI-generated summaries (infrastructure in place via Google GenAI integration)

**Analytics Dashboard**:
- Weekly/monthly mood trend visualization using Recharts
- Line charts for mood patterns over time
- Bar charts for energy level trends
- Date range filtering capabilities

**Data Export**:
- JSON export of all journal entries for data portability

### Design System

**Typography**: Inter font family (sans-serif) with hierarchical sizing:
- Page titles: 32px semibold
- Section headers: 24px medium
- Body text: 16px regular
- Labels: 14px regular

**Color System**:
- Primary: Lavender (#8A7BE9) for CTAs and active states
- Accent: Sky Blue (#CFE8FF) for highlights and secondary actions
- Background: Dark gradients with subtle separation
- Mood visualization: Lavender accent colors

**Component Patterns**:
- Fixed sidebar navigation with icons and labels
- Card-based layouts with consistent padding (p-6 to p-8)
- Rounded elements (8-12px border radius)
- Soft shadows for depth
- Generous whitespace for focus and clarity

## External Dependencies

**AI Services**:
- Google Generative AI (@google/genai) for text summarization and potential future AI features

**Database**:
- Neon Serverless PostgreSQL (@neondatabase/serverless) with WebSocket support for connection management

**UI Libraries**:
- Radix UI primitives for accessible component foundations
- Recharts for data visualization (charts and graphs)
- Lucide React for consistent icon system

**Development Tools**:
- Replit-specific plugins for runtime error handling and development features
- ESBuild for production bundling
- TypeScript for type safety across the stack

**Form & Validation**:
- React Hook Form for performant form state management
- Zod for schema validation and type inference
- @hookform/resolvers for Zod integration

**Utilities**:
- date-fns for date manipulation and formatting
- clsx and tailwind-merge for conditional CSS class handling
- class-variance-authority for variant-based component styling