# TrackSecure

### Intelligent Fleet Tracking & Management Platform

TrackSecure is a real-time fleet tracking and management platform designed to provide centralized visibility into vehicle operations, trip activities, driver assignments, and fleet performance.

The platform combines interactive geospatial visualization, real-time communication, backend services, and database management to help fleet operators monitor vehicles and manage transportation activities efficiently.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Core Modules](#core-modules)
- [Database Design](#database-design)
- [API Documentation](#api-documentation)
- [Real-Time Communication](#real-time-communication)
- [Caching and Message Processing](#caching-and-message-processing)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [Technical Considerations](#technical-considerations)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---

## Overview

Fleet management involves monitoring multiple vehicles, coordinating drivers, tracking transportation activities, and maintaining operational visibility.

TrackSecure aims to simplify these operations through a centralized dashboard that provides real-time vehicle information, trip management capabilities, and geographical visualization.

### Problem Statement

Traditional fleet management approaches can make it difficult to:

- Monitor multiple vehicles simultaneously.
- Obtain updated vehicle location information.
- Track ongoing transportation activities.
- Manage vehicle and driver assignments.
- Maintain visibility into trip history.
- Coordinate fleet operations efficiently.

### Solution

TrackSecure provides a centralized platform that integrates vehicle tracking, trip management, and fleet monitoring into a single application.

---

## Key Features

### 1. Real-Time Vehicle Tracking

- Interactive vehicle tracking using Leaflet and OpenStreetMap.
- Live vehicle location updates.
- Vehicle movement visualization.
- Vehicle speed and operational status monitoring.
- Dynamic vehicle markers.
- Vehicle search and status-based filtering.
- Individual vehicle information panels.

### 2. Vehicle Management

- Register and manage fleet vehicles.
- Maintain vehicle information.
- Associate vehicles with drivers.
- Monitor vehicle availability.
- Track vehicle operational status.

Vehicle statuses:

- Running
- Idle
- Stopped

### 3. Trip Management

- Create and manage trips.
- Assign vehicles and drivers.
- Define trip origin and destination.
- Visualize routes on an interactive map.
- Monitor ongoing trips.
- Maintain completed trip records.

### 4. Driver Management

- Maintain driver records.
- Associate drivers with vehicles.
- Assign drivers to trips.
- Track driver-related trip information.

### 5. Geospatial Visualization

- Interactive map interface.
- Vehicle location visualization.
- Route rendering.
- Origin and destination representation.
- Address search and geocoding.

---

## Technology Stack

| Technology    | Purpose                         |
| ------------- | ------------------------------- |
| React.js      | Frontend application            |
| Node.js       | Backend runtime                 |
| Express.js    | REST API development            |
| MongoDB       | Persistent data storage         |
| Mongoose      | MongoDB object modeling         |
| Socket.IO     | Real-time communication         |
| Redis         | Caching                         |
| RabbitMQ      | Asynchronous message processing |
| Leaflet.js    | Interactive map rendering       |
| OpenStreetMap | Geographical map data           |
| Nominatim     | Geocoding                       |
| OSRM          | Route calculation               |

*Note: The above lists the project's intended/previously discussed integrations. Confirm their current implementation before describing them as production-ready.*

---

## System Architecture

TrackSecure follows a client-server architecture with separate frontend and backend responsibilities.

### High-Level Architecture

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]

    FE -->|REST API| BE[Node.js + Express]
    FE <-->|Real-Time Events| RT[Socket.IO]

    BE --> RT
    BE --> DB[(MongoDB)]
    BE --> CACHE[(Redis)]
    BE --> MQ[RabbitMQ]

    MQ --> WORKER[Background Workers]
    WORKER --> DB

    BE --> MAP[External Mapping Services]
    MAP --> OSM[OpenStreetMap]
    MAP --> GEO[Nominatim]
    MAP --> ROUTE[OSRM]
```

### Architecture Components

**Frontend Layer**

Responsible for:

- User interface rendering.
- Dashboard interactions.
- Vehicle and trip management interfaces.
- Map visualization.
- Real-time data presentation.

**Backend Layer**

Responsible for:

- REST API processing.
- Business logic.
- Vehicle and driver management.
- Trip lifecycle management.
- Database interactions.
- Real-time event communication.

**Data Layer**

MongoDB serves as the primary persistent storage system for vehicle, driver, and trip information.

Redis supports frequently accessed data through caching.

**Messaging Layer**

RabbitMQ supports asynchronous communication between backend components and background processing services where implemented.

**External Services**

- OpenStreetMap for map data.
- Nominatim for geocoding.
- OSRM for route calculations.

---

## Core Modules

### Vehicle Module

Manages vehicle information and current operational state.

Conceptual vehicle attributes:

| Field         | Description                   |
| ------------- | ----------------------------- |
| vehicleNumber | Unique vehicle identification |
| model         | Vehicle model                 |
| driver        | Associated driver reference   |
| lat           | Current latitude              |
| lng           | Current longitude             |
| speed         | Current speed                 |
| status        | Operational status            |
| trips         | Associated trip records       |

### Trip Module

Responsible for managing individual transportation journeys.

Conceptual attributes:

- Vehicle reference.
- Driver reference.
- Origin coordinates.
- Destination coordinates.
- Trip status.
- Start timestamp.
- Completion timestamp.
- Route information.

### Driver Module

Maintains driver information and relationships with vehicles and trips.

*Refer to the actual Mongoose schemas for the authoritative field definitions.*

---

## Database Design

MongoDB is used to store fleet-related information.

### Primary Collections

| Collection | Responsibility                        |
| ---------- | ------------------------------------- |
| Vehicles   | Vehicle information and current state |
| Drivers    | Driver information                    |
| Trips      | Trip details and journey history      |

### Relationships

```mermaid
erDiagram
    DRIVER ||--o{ VEHICLE : assigned_to
    VEHICLE ||--o{ TRIP : participates_in
    DRIVER ||--o{ TRIP : operates

    DRIVER {
        ObjectId _id
        string name
    }

    VEHICLE {
        ObjectId _id
        string vehicleNumber
        string model
        number lat
        number lng
        number speed
        string status
    }

    TRIP {
        ObjectId _id
        ObjectId vehicle
        ObjectId driver
        string status
        datetime startTime
        datetime endTime
    }
```

*This diagram represents the conceptual relationships, not necessarily the exact current schema.*

---

## API Documentation

The backend exposes RESTful endpoints for fleet operations.

### Vehicle APIs

| Method | Endpoint             | Description                 |
| ------ | -------------------- | --------------------------- |
| GET    | `/api/vehicles`      | Retrieve vehicles           |
| GET    | `/api/vehicles/live` | Retrieve live tracking data |
| GET    | `/api/vehicles/:id`  | Retrieve vehicle details    |
| POST   | `/api/vehicles`      | Register a vehicle          |
| PUT    | `/api/vehicles/:id`  | Update vehicle information  |
| DELETE | `/api/vehicles/:id`  | Remove a vehicle            |

### Trip APIs

| Method | Endpoint         | Description             |
| ------ | ---------------- | ----------------------- |
| GET    | `/api/trips`     | Retrieve trips          |
| GET    | `/api/trips/:id` | Retrieve trip details   |
| POST   | `/api/trips`     | Create a trip           |
| PUT    | `/api/trips/:id` | Update trip information |

### Driver APIs

| Method | Endpoint           | Description               |
| ------ | ------------------ | ------------------------- |
| GET    | `/api/drivers`     | Retrieve drivers          |
| GET    | `/api/drivers/:id` | Retrieve driver details   |
| POST   | `/api/drivers`     | Register a driver         |
| PUT    | `/api/drivers/:id` | Update driver information |

*These endpoint tables are proposed documentation examples. Verify actual route definitions, supported methods, validation rules, and HTTP response codes before publishing.*

---

## Real-Time Communication

Socket.IO enables real-time communication between the backend and frontend.

### Vehicle Update Flow

```mermaid
sequenceDiagram
    participant GPS as Location Source
    participant BE as Backend
    participant DB as MongoDB
    participant FE as React Frontend

    GPS->>BE: Vehicle location update
    BE->>DB: Persist location
    BE-->>FE: Emit vehicle-update
    FE->>FE: Update vehicle marker
```

### Expected Responsibilities

**Backend**

- Receive location updates.
- Validate incoming coordinates.
- Update vehicle information.
- Broadcast relevant events.

**Frontend**

- Establish Socket.IO connection.
- Listen for vehicle updates.
- Identify vehicles using stable IDs.
- Update existing markers.
- Prevent duplicate marker creation.

Actual event names and persistence behavior should match the implementation.

---

## Caching and Message Processing

### Redis

Redis can be used to:

- Cache frequently requested vehicle information.
- Reduce repeated database queries.
- Improve API response times.
- Manage cache invalidation when relevant data changes.

The MongoDB database should remain the source of truth for persistent vehicle and trip information.

### RabbitMQ

RabbitMQ can support asynchronous processing of operations such as:

- Vehicle update processing.
- Trip-related background tasks.
- Notifications.
- Event-driven backend workflows.

A typical messaging workflow:

```mermaid
flowchart LR
    API[Backend API] --> P[Message Producer]
    P --> Q[RabbitMQ Queue]
    Q --> C[Consumer / Worker]
    C --> DB[(MongoDB)]
```

The actual queue names, exchanges, routing keys, retry policies, and consumer responsibilities should be documented once verified.

---
## Project Structure

TrackSecure follows a modular project structure, separating frontend application modules from backend services and business logic.

### Backend Structure

```text
Backend/
│
├── config/              # Application and service configuration
├── controllers/         # Request handling and business logic
├── models/              # Database models and schemas
├── routes/              # REST API route definitions
├── utils/               # Shared utility functions
├── workers/             # Background processing
│
├── server.js            # Backend entry point
├── package.json         # Dependencies and scripts
└── package-lock.json
```

### Frontend Structure

```text
Frontend/
│
├── DriversPage/         # Driver management
├── Login/               # Authentication interface
├── TrackingMap/         # Live vehicle tracking and map visualization
├── TripReports/         # Trip reports and reporting interface
├── Trips/               # Trip management
├── VehiclesPage/        # Vehicle management
├── alerts/              # Alerts interface
├── dashboard/           # Main dashboard
├── global/              # Shared application components
├── maintenance/         # Vehicle maintenance module
└── settings/            # Application settings
```

### Architectural Organization

**Backend:** Organized using a controller-model-route architecture, with separate configuration, utility, and worker modules.

**Frontend:** Organized around functional application modules, separating vehicle management, driver management, tracking, trips, reports, alerts, maintenance, and settings.

This modular organization helps maintain separation of concerns and makes individual application features easier to develop and maintain.

*Note: Directory names and descriptions reflect the repository structure. Internal files and responsibilities should be verified against the implementation.*

## Getting Started

### Prerequisites

Install the following:

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Redis (if enabled)
- RabbitMQ (if enabled)

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd TrackSecure
```

### 2. Install Dependencies

Install frontend and backend dependencies separately, according to the actual repository structure.

```bash
cd client
npm install
```

```bash
cd server
npm install
```

### 3. Configure Environment Variables

Create the required `.env` files using the environment variable examples below.

### 4. Start the Application

Start the backend and frontend in separate terminals.

Use the scripts defined in each package.json.

---

## Environment Variables

Example configuration (adapt names to the actual application):

```env
# Backend
PORT=5000
MONGODB_URL=your_mongodb_connection_string

# Redis
REDIS_URL=your_redis_connection_string

# RabbitMQ
RABBITMQ_URL=your_rabbitmq_connection_string

# Frontend
VITE_API_URL=http://localhost:5000
```

Never commit actual credentials, API keys, or connection strings.

---

## Running the Application

Frontend:

```bash
cd client
npm run dev
```

Backend:

```bash
cd server
npm run dev
```

Check the package scripts before using these commands.

---

## Technical Considerations

The following engineering considerations guide the development of TrackSecure.

### Data Integrity

- Maintain consistency between vehicle, driver, and trip records.
- Keep current vehicle coordinates separate from trip origin coordinates.
- Validate vehicle and driver availability before assignments.
- Preserve completed trip history.

### Real-Time Reliability

- Prevent duplicate Socket.IO listeners.
- Update existing map markers instead of creating duplicates.
- Handle connection interruptions.
- Re-establish connections when necessary.
- Validate incoming location updates.

### Database Performance

- Use appropriate MongoDB indexes.
- Avoid unnecessary database queries.
- Use pagination for large datasets.
- Apply Redis caching where appropriate.

### Error Handling

- Validate incoming API requests.
- Handle database connection errors.
- Use consistent API response structures.
- Log errors without exposing sensitive information.

### Security

- Protect sensitive endpoints using authentication and authorization.
- Validate and sanitize incoming data.
- Store secrets in environment variables.
- Apply appropriate CORS policies.
- Implement rate limiting where necessary.

---

## Future Enhancements

Potential areas for future development:

- Advanced fleet analytics.
- Historical vehicle route playback.
- Geofencing and location-based alerts.
- Fuel consumption monitoring.
- Driver behavior analytics.
- Predictive vehicle maintenance.
- Automated trip optimization.
- Role-based access control.
- Advanced reporting and operational insights.

---

## License

Specify the project's license before public distribution.

---

**TrackSecure – Intelligent Fleet Tracking & Management Platform**

Built to improve fleet visibility, operational efficiency, and transportation management.
