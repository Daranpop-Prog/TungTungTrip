# TungTungTrip

### Group Expense-Sharing Application

Academic Team Project | 2026

## Project Overview

TungTungTrip is an academic application designed to
simplify expense tracking, cost splitting, and
financial settlement during group trips.

## My Role

Frontend Development & API Integration

My responsibilities focused on the frontend application
logic and integration with backend APIs. I collaborated
with team members responsible for backend development
and database management.

AI-assisted coding tools were used during development.

## Key Features

- User authentication and registration
- Group and member management
- Expense tracking and management
- Balance tracking
- Settlement and payment management
- Payment receipt handling
- User profile management

## Technology Stack

### Frontend
- Flutter
- Dart
- Provider (State Management)
- HTTP / REST API
- Flutter Secure Storage
- Image Picker

### Backend & Database (Team Members)
- REST API
- MySQL

### Development Tools
- Git
- GitHub

## System Architecture

The application uses a layered architecture to separate
the user interface, state management, API communication,
and backend services.

```mermaid
flowchart TD
    subgraph Frontend["Frontend & API Integration"]
        A["Flutter UI"]
        B["Provider - State Management"]
        C["Service Layer"]
        D["HTTP / REST API"]

        A --> B
        B --> C
        C --> D
    end

    subgraph Backend["Backend Team"]
        E["Backend Server"]
        F[("MySQL Database")]

        E <--> F
    end

    D <--> E

    classDef frontend fill:#3679A2,color:#fff,stroke:#3679A2
    classDef backend fill:#64748B,color:#fff,stroke:#64748B

    class A,B,C,D frontend
    class E,F backend
```

### My Scope of Work

My contribution focused on frontend application logic
and API integration, working with the backend team
to connect the application to backend services.

Backend development and database implementation
were handled by other team members.
## Frontend Project Structure

- `pages/` — Application screens
- `providers/` — State management and application logic
- `services/` — API communication
- `models/` — Application data models
- `core/config/` — API configuration
- `debug/` — Development test screens

## Project Status

Functional academic prototype demonstrated as part
of a university team project.

The application has not been publicly deployed.

## UI Design Gallery

### Authentication & Group Management

| Login & Registration | Home & Groups | Group Details |
| :---: | :---: | :---: |
| <img src="screenshots/Signup.png" width="230"> | <img src="screenshots/Home.png" width="230"> | <img src="screenshots/Group%20detail%20%232.png" width="230"> |

### Expense Tracking & Settlement

| Expense History | Balance Summary |
| :---: | :---: |
| <img src="screenshots/History.png" width="230"> | <img src="screenshots/Summary.png" width="230"> |

*UI design previews of the TungTungTrip academic project.*


## Source Code

The original team repository is private.
This repository serves as a personal project showcase
and documents my contribution to the project.
