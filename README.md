# Zenayura

**An AI-powered Ayurvedic healthcare platform.**

Zenayura is a full-stack healthcare platform designed to improve access to Ayurvedic healthcare through digital practitioner discovery, appointment management, user health profiles, and AI-assisted health information.

The project combines traditional Ayurvedic healthcare concepts with modern web technologies to provide an accessible and organized healthcare experience.

## Overview

Zenayura aims to simplify the process of discovering Ayurvedic practitioners and accessing healthcare-related information through a centralized digital platform.

The application provides functionality for users to explore practitioners, manage their profiles, interact with an AI-assisted health information system, and access appointment-related services.

## Features

### User Management and Authentication
- User registration and authentication.
- Google OAuth integration.
- Protected application routes.
- User profile management.
- Secure session handling.

### Doctor Discovery
- Browse Ayurvedic practitioners.
- View practitioner profiles and specialties.
- Access consultation-related information.
- Discover available healthcare services.

### Appointment Management
- Appointment request functionality.
- Appointment status management.
- Doctor-side appointment workflows.
- User appointment management.

### AI-Assisted Healthcare
- Conversational health information assistance.
- Ayurvedic wellness information.
- General lifestyle and wellness guidance.
- AI-assisted responses to health-related queries.

### User Profiles
- Personalized user profiles.
- Health-related information management.
- Profile updates.
- Profile image management.

## Technology Stack

| Category | Technology |
|---|---|
| Framework | Next.js |
| Frontend | React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Authentication | NextAuth.js |
| Database | PostgreSQL |
| ORM | Prisma |
| AI Integration | Google Generative AI |
| Image Management | Cloudinary |
| Monitoring | Sentry |
| Deployment | Vercel |

## System Architecture

Zenayura follows a full-stack application architecture using Next.js.

The frontend communicates with backend API routes, which handle application logic, authentication, database operations, and third-party service integrations.

### High-Level Architecture

    Client Application
           |
           v
    Next.js Application
           |
           v
    Backend API Layer
           |
           +-------------------+
           |                   |
           v                   v
    Authentication       Application Logic
           |                   |
           |                   v
           |              Prisma ORM
           |                   |
           |                   v
           |               PostgreSQL
           |
           +-------------------+
           |
           v
    External Integrations
           |
           +-- Google Generative AI
           +-- Cloudinary
           +-- Sentry

## Getting Started

Follow the instructions below to set up the project locally.

### Prerequisites

Ensure that the following tools are installed:

- Node.js
- npm
- Git
- PostgreSQL

Access to the required third-party services and API credentials may also be necessary.

### 1. Clone the Repository

    git clone https://github.com/Rohansalunke69/Zenayura.git

    cd Zenayura

### 2. Install Dependencies

    npm install

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

Add the environment variables required by the application.

The required variables depend on the integrations enabled in the project. Refer to the source code, Prisma configuration, and existing environment examples to identify the exact variable names.

Do not commit environment files containing credentials or secrets.

### 4. Configure the Database

Generate the Prisma client:

    npx prisma generate

Apply database migrations:

    npx prisma migrate dev

Ensure that the PostgreSQL database is running and the database connection is correctly configured.

### 5. Run the Development Server

    npm run dev

Open the application:

    http://localhost:3000

## Available Scripts

| Command | Description |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the development server |
| `npm run build` | Build the application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npx prisma generate` | Generate Prisma client |
| `npx prisma migrate dev` | Run database migrations |

## Project Structure

The project uses a Next.js application structure.

    Zenayura/
    |
    |-- .github/
    |   |-- workflows/
    |
    |-- prisma/
    |   |-- schema.prisma
    |   |-- migrations/
    |
    |-- public/
    |   |-- static assets
    |
    |-- scripts/
    |
    |-- src/
    |   |-- app/
    |   |   |-- API routes
    |   |   |-- application pages
    |   |   |-- authentication
    |   |   |-- dashboards
    |   |
    |   |-- components/
    |   |
    |   |-- middleware.ts
    |
    |-- Dockerfile
    |-- docker-compose.yml
    |-- package.json
    |-- prisma.config.ts
    |-- next.config.ts
    |-- README.md

Refer to the repository for the complete and current directory structure.

## Development Guidelines

Contributors are encouraged to follow these practices:

- Write maintainable and readable code.
- Follow consistent TypeScript conventions.
- Validate incoming API requests.
- Implement appropriate authentication and authorization checks.
- Avoid hardcoded credentials and sensitive information.
- Handle errors appropriately.
- Test changes before submitting pull requests.
- Keep dependencies and documentation up to date.

## Security Considerations

Security is an important part of healthcare-related applications.

The project should follow these principles:

- Secure authentication and session management.
- Role-based authorization.
- Server-side input validation.
- Secure handling of environment variables.
- Protection of sensitive user information.
- Appropriate error handling and logging.
- Restricted access to healthcare-related user data.

## Current Development Status

Zenayura is under active development.

Some application workflows and integrations may require further implementation, testing, and validation before production deployment.

Contributions and technical feedback are welcome.

## Future Improvements

Potential areas of development include:

- Complete doctor onboarding and verification.
- Improved appointment booking and management.
- Real-time appointment notifications.
- Enhanced practitioner discovery and filtering.
- Improved AI assistant reliability and safety.
- Automated application and API testing.
- Improved accessibility and multilingual support.
- Enhanced monitoring and production observability.

## Contributing

Contributions are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Commit your changes with a descriptive message.
6. Submit a pull request.

For bugs, feature requests, or technical discussions, use the GitHub Issues section.

Repository Issues:

https://github.com/Rohansalunke69/Zenayura/issues

## Medical Disclaimer

Zenayura provides healthcare-related information and digital services intended to support access to Ayurvedic practitioners.

Information generated by AI systems is not a substitute for professional medical diagnosis, treatment, or emergency medical care.

Users should consult qualified healthcare professionals before making medical decisions.

## License

Refer to the repository's LICENSE file for licensing information.

## Author

**Rohan Salunke**

GitHub: https://github.com/Rohansalunke69

---

**Zenayura**  
An intersection of traditional Ayurvedic healthcare and modern technology.
