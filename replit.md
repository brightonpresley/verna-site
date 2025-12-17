# BoardingHub - Student Boarding House Finder

## Overview
BoardingHub is a comprehensive platform connecting students with boarding house accommodation. The platform supports three user roles:
- **Students**: Browse properties, save favorites, schedule tours, and apply for enrollment
- **Owners**: List and manage properties, handle tour requests and applications
- **Agents**: Facilitate tours, process enrollment applications, help students find homes

## Tech Stack
- **Frontend**: React 18 + TypeScript, Vite, TailwindCSS, Shadcn/UI
- **Backend**: Express.js + TypeScript
- **State Management**: TanStack Query (React Query v5)
- **Routing**: Wouter
- **Styling**: TailwindCSS with custom glassmorphism theme

## Design System
- **Colors**: Dark blue (#1e293b base), Orange accent (#f97316), Gray neutrals
- **Fonts**: Inter (body), Space Grotesk (headings/display)
- **Theme**: Gen Alpha aesthetic with glassmorphism, glass cards, gradient accents
- **Components**: See `design_guidelines.md` for detailed specifications

## Project Structure
```
├── client/src/
│   ├── components/       # Reusable UI components
│   │   ├── ui/           # Shadcn base components
│   │   ├── Navigation.tsx
│   │   ├── PropertyCard.tsx
│   │   ├── SearchBar.tsx
│   │   ├── AuthModal.tsx
│   │   ├── StatCard.tsx
│   │   ├── TourCard.tsx
│   │   └── EnrollmentCard.tsx
│   ├── pages/            # Page components
│   │   ├── Landing.tsx
│   │   ├── Properties.tsx
│   │   ├── PropertyDetail.tsx
│   │   ├── StudentDashboard.tsx
│   │   ├── OwnerDashboard.tsx
│   │   └── AgentDashboard.tsx
│   ├── lib/              # Utilities
│   ├── hooks/            # Custom hooks
│   └── App.tsx           # Main app with routing
├── server/
│   ├── routes.ts         # API endpoints
│   ├── storage.ts        # In-memory data storage
│   └── index.ts          # Server entry
└── shared/
    └── schema.ts         # Shared types and schemas
```

## API Endpoints
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/properties` - List all properties
- `GET /api/properties/:id` - Get single property
- `POST /api/properties` - Create property (owner)
- `PATCH /api/properties/:id` - Update property
- `DELETE /api/properties/:id` - Delete property
- `GET /api/saved-properties/:userId` - Get saved property IDs
- `POST /api/saved-properties` - Save property
- `DELETE /api/saved-properties/:propertyId` - Unsave property
- `GET /api/tours/:userId` - Get user's tours
- `POST /api/tours` - Schedule tour
- `PATCH /api/tours/:id` - Update tour status
- `GET /api/enrollments/:userId` - Get user's enrollments
- `POST /api/enrollments` - Submit application
- `PATCH /api/enrollments/:id` - Update enrollment status

## Data Models
- **User**: id, email, password, name, role, phone, avatar
- **Property**: id, ownerId, title, description, address, city, price, bedrooms, bathrooms, amenities, images, available, featured, propertyType, nearbyUniversity
- **Tour**: id, propertyId, studentId, agentId, scheduledDate, scheduledTime, status, notes
- **Enrollment**: id, studentId, propertyId, agentId, status, applicationDate, moveInDate, documents, notes
- **SavedProperty**: id, studentId, propertyId

## Running the Project
```bash
npm run dev
```
This starts both the Express backend and Vite frontend on port 5000.

## Demo Accounts
The app includes seeded demo data:
- Owner: owner@example.com / password123
- Agent: agent@example.com / password123
- Create your own student account via signup
