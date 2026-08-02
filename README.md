# Smart Concrete Job Manager

Smart Concrete Job Manager is a full-stack business management application designed for concrete contractors and construction crews.

The application will centralize jobs, customers, employees, schedules, concrete calculations, estimates, payments, materials, deliveries, notes, photos, and documents.

Its main goal is to reduce the time, stress, paperwork, calculations, and mental effort required to manage concrete work.

## Project Goals

- Keep all job information in one organized location
- Make daily work easier to understand and manage
- Reduce repetitive calculations and data entry
- Help owners track jobs, crews, materials, payments, and deadlines
- Provide employees with simple access to assigned work
- Create a mobile-friendly and low-clutter user experience
- Store useful historical job data for future reporting and recommendations

## Intended Users

### Owner

The owner can:

- Create and manage customers
- Create and manage jobs
- Assign employees
- Track tasks and schedules
- Perform concrete calculations
- Manage estimates and payments
- Upload job files and photos
- Review business-wide information

### Crew Leader

The crew leader will eventually be able to:

- View assigned jobs
- Manage assigned crew tasks
- Update job progress
- Add notes and photos
- Report delays, damage, or other issues

### Employee

Employees will be able to:

- View assigned jobs
- View their schedules
- Complete assigned tasks
- Add limited notes and photos
- Record work progress

## Planned Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS

### Backend

- Python
- FastAPI
- SQLAlchemy
- Alembic

### Database

- PostgreSQL

### Testing

- pytest
- Vitest
- React Testing Library
- Playwright

### Infrastructure

- Docker
- Docker Compose
- GitHub Actions
- S3-compatible file storage for production

## Initial MVP Features

- User authentication
- Owner and employee roles
- Customer management
- Job management
- Employee assignments
- Tasks and checklists
- Job notes
- Photo and document uploads
- Concrete slab calculations
- Waste and truck-load calculations
- Basic payment tracking
- Search and filters
- Owner dashboard
- Employee assignment view

## Project Structure

The project will use a monorepo containing:

- A React frontend
- A FastAPI backend
- Documentation
- Infrastructure configuration
- Automated tests

The frontend and backend will remain separate applications while sharing one Git repository.

## Development Approach

This project will be built incrementally.

Each feature will be:

1. Planned
2. Implemented
3. Tested
4. Debugged
5. Documented
6. Committed to Git

The project will begin with transparent rules and calculations. More advanced predictive features will only be considered after enough reliable historical job data has been collected.