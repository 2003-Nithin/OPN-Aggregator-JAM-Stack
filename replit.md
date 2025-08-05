# OPN Aggregators

## Overview

OPN Aggregators is a comprehensive service marketplace platform that connects businesses with premium service providers across multiple industries including technology, business consulting, education, legal services, and HR consulting. The platform features a modern web application with user authentication, service discovery, partner management, and contact/application handling capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design
- **Routing**: Wouter for client-side navigation
- **State Management**: TanStack React Query for server state management
- **UI Components**: Comprehensive component library based on Radix UI primitives

### Backend Architecture
- **Framework**: Express.js with TypeScript for the API server
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: Replit OpenID Connect (OIDC) integration with Passport.js
- **Session Management**: Express sessions with PostgreSQL storage
- **API Design**: RESTful endpoints organized by feature

### Database Schema
- **Users**: Profile management for authenticated users
- **Partners**: Service provider profiles with categories and ratings
- **Service Categories**: Organized service classifications
- **Contact Submissions**: Customer inquiry management
- **Partner Applications**: New provider onboarding
- **Sessions**: Secure session storage for authentication

### Authentication & Authorization
- **Provider**: Replit OIDC for seamless platform integration
- **Session Storage**: PostgreSQL-backed sessions with configurable TTL
- **Authorization**: Route-level protection with isAuthenticated middleware
- **User Management**: Automatic user profile creation and updates

### Application Structure
- **Monorepo Layout**: Client, server, and shared code organization
- **Client Directory**: React frontend with component-based architecture
- **Server Directory**: Express API with modular routing
- **Shared Directory**: Common TypeScript definitions and schemas
- **Component System**: Reusable UI components with consistent styling

### Key Features
- **Service Discovery**: Browse and filter service providers by category
- **Partner Profiles**: Detailed provider information with ratings and project counts
- **Contact System**: Multi-purpose contact forms for inquiries and applications
- **Dashboard**: Authenticated user interface for account management
- **Responsive Design**: Mobile-first approach with adaptive layouts

## External Dependencies

### Core Dependencies
- **@neondatabase/serverless**: PostgreSQL database connectivity
- **drizzle-orm**: Type-safe database operations and migrations
- **@tanstack/react-query**: Server state management and caching
- **passport**: Authentication middleware framework
- **openid-client**: OIDC authentication implementation

### UI & Styling
- **@radix-ui/react-***: Accessible UI component primitives
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library for consistent iconography

### Development Tools
- **typescript**: Type safety across the application
- **vite**: Fast build tool and development server
- **tsx**: TypeScript execution for Node.js
- **drizzle-kit**: Database migration and introspection tools

### Runtime Environment
- **Replit Platform**: Cloud hosting with integrated development environment
- **Environment Variables**: DATABASE_URL, SESSION_SECRET, REPL_ID, ISSUER_URL
- **PostgreSQL**: Primary database for all persistent data storage