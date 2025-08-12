# Smart Receipt Barter

## Overview

Smart Receipt Barter is a sustainability-focused web platform that helps users track grocery purchases, monitor expiration dates, and exchange items with community members to reduce food waste. The application features comprehensive receipt upload options (camera, file upload, manual entry), AI-powered smart assistant for expiry management and product matching, and facilitates bartering through a community-driven marketplace. Users earn rewards for sustainable practices and successful trades.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React + TypeScript**: Modern React application with full TypeScript support for type safety
- **Vite**: Fast development server and build tool for optimal performance
- **Tailwind CSS**: Utility-first CSS framework with custom design system colors for light/dark themes
- **shadcn/ui Components**: Pre-built, accessible UI component library based on Radix UI primitives
- **React Query**: Server state management for efficient API data fetching and caching
- **Wouter**: Lightweight client-side routing solution
- **Theme System**: Comprehensive light/dark mode support with custom eco-friendly color palette

### Backend Architecture
- **Express.js**: Node.js web framework handling API routes and middleware
- **TypeScript**: Full type safety across the entire backend
- **In-Memory Storage**: Current implementation uses memory-based storage for development
- **Database Ready**: Configured for PostgreSQL with Drizzle ORM for production deployment
- **RESTful API**: Clean REST endpoints for user management and feedback systems

### Data Storage Design
- **Drizzle ORM**: Type-safe database queries and schema management
- **PostgreSQL**: Production database (configured but not yet implemented)
- **Schema-First Design**: Centralized schema definitions in shared directory
- **Zod Validation**: Runtime type validation for API inputs using schema-derived validators

### Component Architecture
- **Atomic Design**: Modular component structure with reusable UI primitives
- **Section-Based Layout**: Homepage divided into discrete, scrollable sections
- **Upload System**: Multi-option receipt upload (camera, file, manual entry) with comprehensive form validation
- **AI Chat Assistant**: Smart conversational interface with contextual responses for website help, expiry tracking, and product matching
- **Custom Hooks**: Specialized hooks for scroll animations, mobile detection, and theme management
- **Accessibility First**: Built on Radix UI for comprehensive accessibility support

### Development Features
- **Hot Reload**: Fast development with Vite HMR
- **Replit Integration**: Specialized plugins for Replit development environment
- **Type Safety**: End-to-end TypeScript coverage from frontend to backend
- **Path Aliases**: Clean import paths using @ aliases for better code organization

## External Dependencies

### Core Framework Dependencies
- **React 18**: Frontend framework with modern hooks and concurrent features
- **Express.js**: Backend web server framework
- **Vite**: Build tool and development server
- **TypeScript**: Type system for both frontend and backend

### UI and Styling
- **Tailwind CSS**: Utility-first CSS framework
- **shadcn/ui**: Component library built on Radix UI
- **Radix UI**: Accessible, unstyled UI primitives
- **class-variance-authority**: Type-safe utility for component variants
- **Lucide React**: Icon library for consistent iconography

### Database and Validation
- **Drizzle ORM**: Type-safe database toolkit
- **@neondatabase/serverless**: PostgreSQL database driver for serverless environments
- **Zod**: Runtime type validation and schema parsing
- **drizzle-zod**: Integration between Drizzle schemas and Zod validation

### State Management and Data Fetching
- **@tanstack/react-query**: Server state management and caching
- **React Hook Form**: Form state management with validation

### Development and Build Tools
- **esbuild**: Fast JavaScript bundler for production builds
- **tsx**: TypeScript execution for development
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay
- **@replit/vite-plugin-cartographer**: Replit-specific development features

### Additional Features
- **date-fns**: Date manipulation and formatting
- **embla-carousel-react**: Carousel component for interactive content
- **cmdk**: Command menu component for search functionality