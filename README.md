# Atlas of Opportunity: Full-Stack Spatial Mobility Intelligence Platform

[![MIT Connection Science](https://img.shields.io/badge/Research-MIT%20Connection%20Science-red.svg)](https://connection.mit.edu/)
[![Python](https://img.shields.io/badge/Backend-Python%203.9%2B-blue.svg)](https://www.python.org/)
[![API Layer](https://img.shields.io/badge/API-Django%20REST-green.svg)](https://www.django-rest-framework.org/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL%20%2B%20PostGIS-blue.svg)](https://postgis.net/)
[![Orchestration](https://img.shields.io/badge/DevOps-Docker%20Compose-cyan.svg)](https://www.docker.com/)

The **Atlas of Opportunity** is an enterprise level geospatial data visualization and analytics platform originally conceptualized by **MIT Connection Science** to improve the accessibility of cutting-edge human mobility metrics.

This platform showcases advanced spatial-temporal data science research revealing that community movement patterns are critical indicators of local economic growth and human mobility. By processing multi-million record transactional footprints, the system quantifies demographic diversity metrics—proving that urban spaces hosting more diverse cross-pollinated transit trajectories show significantly higher near-future economic development.

---

## Platform System Architecture

The application is built as an orchestrated, multi-tier microservice architecture to isolate data ingestion, statistical computation, api routing, and map rendering components:

```text
       ┌────────────────────────┐
       │   Frontend Dashboard   │  (Node.js Runtime on Port 3000)
       └────────────────────────┘
                    │
            HTTPS   ▼   REST JSON
       ┌────────────────────────┐
       │   Backend API Server   │  (Django REST Framework on Port 8000)
       └────────────────────────┘
                    │
         psycopg2   ▼   SQL Queries
┌──────────────────────────────────────┐
│      PostGIS Spatial Database        │  (PostgreSQL Container on Port 5432)
└──────────────────────────────────────┘
                    ▲
                    │   ETL Pipeline Ingestion
       ┌────────────────────────┐
       │ Automated Postprocessor│ (Batch Shapefile Ingestion Scripts)
       └────────────────────────┘
```
---

## Decoupled Service Ecosystem
- **Frontend Web Dashboard (`frontend/`)**: A high-performance Node.js application built with interactive GIS mapping libraries, allowing users to run visual spatial queries across localized tracts.

- **Backend API Engine (`backend/`):** A Python Django REST Framework application layer. Built with `GeoPandas`, `SciPy`, `NumPy`, and `Scikit-Learn` to dynamically filter transactions, calculate Shannon entropy vectors, and execute predictive modeling components.

- **Geospatial Database Layer (`data/`):** A persistent PostgreSQL instance extended with PostGIS spatial indexing routines. This layer computes spatial-temporal data constraints (such as coordinates, bounding polygons, and multi-modal transit distances) directly inside the database engine.

- **Automated Postprocessor (`data/postprocessor/`):** A dedicated container layer handling automated Extract, Transform, and Load (ETL) routines. It cleans geographic `.geojson` or `.shp` files on startup, injecting parsed variables straight into relational tables.

---

## Local Development Quickstart
This entire ecosystem is fully containerized, allowing engineers to spin up the multi-tier microservice stack locally using a single configuration command.

### Installation Prerequisites
Ensure you have Docker and Docker Compose installed on your host machine, then execute:

```Bash
# Clone the standalone portfolio repository
git clone [https://github.com/mohsen-bahrami/atlas-of-opportunity.git](https://github.com/mohsen-bahrami/atlas-of-opportunity.git)
cd atlas-of-opportunity

# Launch the entire microservice cluster
docker-compose up --build
```

Once initialized, the platform endpoints can be evaluated locally at these interfaces:

- Interactive Analytics Map: `http://localhost:3000/`
- Django REST API Endpoint Explorer: `http://localhost:8000/api/`
- PostGIS Database Port Connection: `localhost:5432`

Detailed environmental configurations, manual dataset loading operations, and alternative architecture specs are available in the dedicated [Documentation Sub-directory](docs).

## Production Azure Migration Blueprint
To optimize structural uptime while eliminating background server upkeep expenses, the application is being refactored to deploy within **Microsoft Azure’s Free Developer Ecosystem**:

1. **Frontend Web Services**: Migrating static client assets to **Azure Static Web Apps (Free Plan)** to provide high-speed globally distributed content delivery and automated SSL certificates at $0 cost.

2. **Dynamic API Microservices**: Packaging the Python Django REST API container onto **Azure App Service (Linux F1 Compute Tier)**. This scales computational runtime down automatically during periods of inactivity to maintain budget bounds.

3. **Managed Geospatial Storage**: Provisioning an **Azure Database for PostgreSQL (Burstable Server Instance)**, explicitly activating the underlying `postgis` database extensions to run high-speed coordinate queries on the cloud.



