# Overview

This is a professional financial modeling application that provides a comprehensive analysis of Vista Equity Partners' $1.94B acquisition of Apptio Inc. The application serves as an interactive LBO (Leveraged Buyout) analysis tool, allowing users to explore deal mechanics, modify financial assumptions, and visualize the impact on returns through dynamic projections and sensitivity analysis.

The application demonstrates real-world private equity deal analysis by reverse-engineering an actual transaction, providing insights into deal terms like go-shop periods, termination fees, sources & uses of funds, and exit scenarios. It's designed as both an educational tool for understanding PE transactions and a portfolio piece showcasing advanced financial modeling capabilities.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript for type safety and component-based architecture
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent, professional UI design
- **State Management**: TanStack Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
- **Runtime**: Node.js with Express framework for RESTful API endpoints
- **Language**: TypeScript for full-stack type safety
- **Data Storage**: In-memory storage implementation with interface for easy database migration
- **API Design**: RESTful endpoints for LBO analysis data and model calculations

## Data Storage Solutions
- **Current Implementation**: Memory-based storage for rapid prototyping and demonstration
- **Database Ready**: Drizzle ORM configured with PostgreSQL schema definitions
- **Schema Design**: Structured for financial data including deal information, assumptions, projections, and scenario analysis

## Core Features
- **Interactive Model Controls**: Real-time adjustment of LBO assumptions with immediate recalculation
- **Financial Projections**: 5-year forward-looking financial statements with automated calculations
- **Sensitivity Analysis**: IRR sensitivity matrices showing impact of key variables
- **Deal Documentation**: Integration with SEC filing analysis and document library
- **Sources & Uses Analysis**: Detailed capital structure breakdown with debt-to-EBITDA calculations

## External Dependencies

- **UI Components**: Radix UI primitives for accessible, unstyled components
- **Database**: Neon PostgreSQL (configured but not actively used in current implementation)
- **ORM**: Drizzle with PostgreSQL dialect for type-safe database operations
- **Validation**: Zod for runtime type validation and schema enforcement
- **Development Tools**: Replit-specific plugins for development environment integration
- **Styling**: Google Fonts (Inter, JetBrains Mono) for professional typography

The architecture prioritizes type safety, performance, and maintainability while providing a foundation for scaling to handle multiple deal analyses and user management features.