# Environmental Monitoring & Control System

## Overview

This is a real-time environmental monitoring and control system designed for managing temperature and humidity in brooder and incubator environments. The application provides a web-based dashboard for monitoring sensor readings, controlling automated devices (heating bulbs and mist makers), and configuring environmental thresholds. The system features WebSocket-based real-time updates and automated device control based on user-defined threshold parameters.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**React SPA with Real-Time Updates**
- **Framework**: React 18 with TypeScript, using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state, combined with WebSocket hooks for real-time data
- **UI Components**: Shadcn UI component library built on Radix UI primitives with Tailwind CSS
- **Design System**: Custom environmental monitoring theme inspired by Nest Thermostat with focus on data visibility and control clarity

**Real-Time Communication**
- WebSocket connection for bidirectional communication between client and server
- Custom `useWebSocket` hook manages connection state, automatic reconnection, and message handling
- State updates broadcast to all connected clients when environmental readings change or settings are modified

**Component Structure**
- Dashboard page as the main view displaying two environment cards (Brooder and Incubator)
- Reusable components: EnvironmentCard, TemperatureDisplay, HumidityDisplay, DeviceStatus, ThresholdControls, MasterSwitch
- Visual status indicators using color-coded displays (green/optimal, amber/warning, red/danger)

### Backend Architecture

**Express.js Server with WebSocket Support**
- **Runtime**: Node.js with TypeScript
- **Web Framework**: Express for HTTP endpoints and static file serving
- **WebSocket**: ws library for real-time bidirectional communication
- **Server Structure**: Modular design separating routes, storage, and static file serving

**Data Flow**
- In-memory storage implementation (MemStorage class) maintains system state
- Simulated sensor readings update every interval when systems are enabled
- Automated device control logic calculates bulb and mist maker states based on current readings and thresholds
- State changes broadcast to all connected WebSocket clients immediately

**API Design**
- WebSocket messages for real-time state updates and system control
- Message types: `initial_state`, `state_update`, `toggle_system`, `update_thresholds`
- Type-safe message schemas defined in shared directory using Zod validation

### Data Storage Solutions

**In-Memory Storage (Current Implementation)**
- MemStorage class maintains two system states (brooder and incubator) in a Map
- Default threshold values: Brooder (30-35°C, 50-70% humidity), Incubator (37-38°C, 55-65% humidity)
- No persistence layer currently implemented - state resets on server restart

**Database Configuration (Prepared)**
- Drizzle ORM configured for PostgreSQL via @neondatabase/serverless
- Schema definitions in `shared/schema.ts` ready for database integration
- Database migrations directory configured in `drizzle.config.ts`

### Build and Deployment

**Development Workflow**
- Vite dev server with HMR for frontend development
- tsx for running TypeScript server directly in development
- Separate development and production build processes

**Production Build**
- esbuild bundles server code with selective dependencies
- Vite builds optimized client bundle
- Single deployment artifact with bundled server and static client files

**Build Optimizations**
- Server dependencies allowlist for bundling frequently used packages
- External dependencies to reduce cold start times
- Tree-shaking and code splitting for client bundle

## External Dependencies

### UI and Frontend Libraries
- **Radix UI**: Headless component primitives for accessible UI components (dialogs, switches, sliders, tooltips, etc.)
- **Tailwind CSS**: Utility-first CSS framework for styling
- **class-variance-authority (CVA)**: Type-safe component variant management
- **Lucide React**: Icon library for UI elements
- **TanStack Query**: Server state management and caching
- **Wouter**: Lightweight routing library

### Backend Libraries
- **Express**: Web application framework
- **ws**: WebSocket server implementation
- **Drizzle ORM**: Type-safe ORM for database operations
- **Zod**: Runtime type validation and schema definition
- **@neondatabase/serverless**: PostgreSQL client for Neon serverless databases

### Development Tools
- **Vite**: Build tool and dev server with HMR support
- **esbuild**: Fast JavaScript bundler for server code
- **TypeScript**: Type-safe JavaScript development
- **tsx**: TypeScript execution engine for development

### Third-Party Services
- **Neon Database**: Serverless PostgreSQL hosting (configured but not currently in use)
- **Google Fonts**: Roboto and Open Sans fonts via CDN
- **Replit Plugins**: Development tooling for Replit environment (cartographer, dev banner, runtime error overlay)