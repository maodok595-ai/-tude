# Étude LINE

## Overview

Étude LINE is an educational web application built with FastAPI that serves two distinct user roles: professors and students. The platform allows professors to publish educational content (courses, exercises, solutions) organized by university, field of study, level, semester, subject, and chapter. Students can access this content freely without any payment restrictions.

The application features a complete authentication system and content management capabilities. It's designed as a simple but comprehensive educational platform that bridges the gap between professors creating content and students accessing structured learning materials.

## Recent Changes (October 2025)

- **Database Migration**: Successfully migrated from JSON file storage to PostgreSQL database
- **External Database**: Connected to user's external PostgreSQL database via EXTERNAL_DATABASE_URL
- **Bcrypt Compatibility Fix**: Downgraded bcrypt from 5.0.0 to 4.1.3 to resolve passlib compatibility issues
- **Password Hashing**: Implemented 72-byte truncation for bcrypt password length limitations
- **Migration System**: Created automatic data migration from data.json to PostgreSQL with proper hash updates

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The application uses a server-side rendered architecture with Jinja2 templates and FastAPI's built-in HTML response system. The frontend consists of four main templates:
- **index.html**: Landing page with role selection and registration options
- **login.html**: Authentication interface for both user types
- **dashboard_prof.html**: Professor interface for content management and publishing
- **dashboard_etudiant.html**: Student interface for content consumption with free access

The UI follows a modern, responsive design with CSS Grid and Flexbox, using a gradient color scheme for visual appeal.

### Backend Architecture
Built on FastAPI with a monolithic architecture pattern, the system handles:
- **Authentication & Authorization**: Uses bcrypt for password hashing and itsdangerous for secure session management via signed cookies
- **User Management**: Separate data models for professors (UserProf) and students (UserEtudiant) with role-based access control
- **Content Management**: ContentItem model supporting hierarchical organization of educational materials
- **Session Management**: Cookie-based sessions with automatic role detection and route protection

### Data Storage Solution
The application uses PostgreSQL for data persistence:
- **Database**: External PostgreSQL database (via EXTERNAL_DATABASE_URL environment variable)
- **ORM**: SQLAlchemy for database operations with proper session management
- **Data Models**: SQLAlchemy ORM models with Pydantic validation
- **Migration**: Automatic data migration system (migration.py) handles JSON to PostgreSQL conversion
- **Concurrency**: PostgreSQL's native transaction support ensures data integrity
- **Backup**: PostgreSQL built-in backup and recovery capabilities

### Authentication & Authorization
- **Dual Registration System**: Separate registration flows for professors and students with different required fields
- **Unified Login**: Single login endpoint that automatically detects user role based on stored data
- **Session Security**: URLSafeTimedSerializer creates tamper-proof session tokens
- **Route Protection**: Dependency injection system (current_user) provides automatic authentication checks

## External Dependencies

### Core Framework Dependencies
- **FastAPI**: Web framework providing async capabilities, automatic OpenAPI documentation, and built-in validation
- **Uvicorn**: ASGI server for running the FastAPI application
- **Jinja2**: Template engine for server-side HTML rendering
- **Pydantic**: Data validation and settings management using Python type annotations

### Security Dependencies
- **passlib**: Password hashing library (version 1.7.4)
- **bcrypt**: Bcrypt algorithm for password hashing (version 4.1.3 for passlib compatibility)
- **itsdangerous**: Cryptographic signing for secure session cookies and tokens

### Database Dependencies
- **SQLAlchemy**: ORM for PostgreSQL database operations (version 2.0.43)
- **psycopg2-binary**: PostgreSQL adapter for Python (version 2.9.10)
- **alembic**: Database migration tool (version 1.16.5)

### Utility Dependencies
- **python-multipart**: Form data parsing for file uploads and form submissions

### Environment Configuration
The application relies on environment variables for configuration:
- **SECRET_KEY**: Critical for session security and token signing

### File System Dependencies
- **Upload Storage**: Local file system for course materials (uploads/ directory)
- **Template Assets**: Static template files for Jinja2 rendering
- **Upload Handling**: Support for content file uploads through multipart forms