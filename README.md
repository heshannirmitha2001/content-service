# Content Service

A NestJS API for maintaining educational concepts and their relationships in Neo4j.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)

## Overview

Curriculum authors can model how concepts are composed and which concepts learners should understand first. The [concept module](src/concepts) implements three administrator operations: create a concept, update its properties or parent, and add a prerequisite. The repository contains a backend API and shared TypeScript models. Resources, syllabus content, quizzes, questions, and contests appear in the [shared model](src/libs/shared-types/graph-model.ts) as type definitions.

## Architecture

```mermaid
flowchart LR
    Client["API client"] --> Auth["Mock identity middleware and role guard"]
    Auth --> Controller["Concept controller and DTO validation"]
    Controller --> Service["Concept service"]
    Service --> Driver["Neo4j service"]
    Driver -->|Cypher over Bolt| DB[("Neo4j")]
    Client --> Health["Root and health controllers"]
```

| Component | Responsibility |
| --- | --- |
| Concept controller and DTOs | Accept JSON payloads, transform inputs, enforce the allowed fields and concept types, and call the service layer. |
| Concepts service | Check referenced concepts, write concept properties, and manage parent and prerequisite relationships. |
| Neo4j service | Own the driver lifecycle, execute parameterized Cypher, and close sessions after read and write operations. |
| Role middleware and guard | Populate development request identity and enforce controller role metadata. |
| Health and logging | Expose process health and use Pino plus a global exception filter to record failures and format HTTP errors. |

## Graph model

```mermaid
flowchart LR
    Parent["Concept (parent)"] -->|CONSISTS| Child["Concept (child)"]
    Child -->|HAS_PREREQUISITE| Earlier["Concept (prerequisite)"]
```

A `Concept` node carries a caller-supplied `id`, `name`, and `type`. The accepted types are `Matter`, `Molecule`, `Atom`, and `Particle`. Both relationship types connect nodes with the same `Concept` label.

- A parent link expresses composition. An update that supplies `parentId` first removes the existing incoming parent links and adds a replacement if a nonempty parent ID is provided. Omitting the field leaves the existing links in place.
- A prerequisite edge points from the dependent concept to the required concept. The service checks both endpoints and rejects duplicate prerequisite edges in application logic.
- Creating a node and attaching its parent, or updating its properties and replacing its parent, involves separate database calls. A later relationship write can fail after an earlier write has succeeded.

## HTTP API

| Method | Endpoint | Purpose | Access |
| --- | --- | --- | --- |
| GET | `/` | Service greeting | Public |
| GET | `/health` | Process status and timestamp | Public |
| POST | `/concepts` | Create a concept with an optional parent | `admin` |
| PUT | `/concepts/:id` | Update a concept and optionally replace or clear its parent | `admin` |
| POST | `/concepts/:id/prerequisites` | Add a prerequisite edge | `admin` |

In development and test environments, the mock middleware defaults to an administrator identity and can read a JSON `user` header for role tests. In production the middleware skips identity injection, so protected routes require an integration that populates `request.user`. The repository contains the role guard and development identity middleware. Swagger decorators describe DTOs and controller operations in source.

## Getting started

Use Docker with Compose for the full local stack.

```sh
docker compose up --build
curl http://localhost:3000/health
```

The API listens on port `3000`, Neo4j Browser on `7474`, and Bolt on `7687`. The development Compose file configures both sides of the Neo4j connection and persists database files in named volumes.

For a host Node.js 20 setup, use pnpm and run only Neo4j in Docker or provide a separate Neo4j 5 instance.

```sh
docker compose up -d neo4j
pnpm install --frozen-lockfile
pnpm start:dev
```

Before starting the host service, set these keys in a root `.env`.

| Variables | Configuration |
| --- | --- |
| `NODE_ENV`, `PORT` | Use development mode for local testing. The API defaults to port `3000`. |
| `NEO4J_URI` | Bolt URI reachable from the service process. Use `bolt://localhost:7687` for the local Compose database. |
| `NEO4J_USERNAME`, `NEO4J_PASSWORD` | Match the Neo4j instance credentials. |

### Verification and deployment

```sh
pnpm build
pnpm test
pnpm test:e2e
```

Jest covers controllers, the role guard, exception handling, and the Neo4j adapter. Supertest is used for HTTP tests. Run the concept HTTP suites against a disposable Neo4j database because the suites create and clean up graph records. The real-database integration suite is marked skipped by default. See the [Neo4j testing notes](src/common/neo4j/TESTING.md) for the optional live checks.

The [production Compose file](docker-compose.prod.yml) runs the API image and expects a reachable Neo4j instance. The [GitHub Actions workflow](.github/workflows/deploy-to-aws-ecr.yaml) builds and publishes the container image to Amazon ECR.

## Repository map

```text
src/
  app/                 Nest application composition
  auth/roles/          Role metadata and guard
  common/              Neo4j, request identity, and exception handling
  concepts/            Controller, DTOs, and graph writes
  health/              Process health endpoint
  libs/shared-types/   Shared graph types
test/                  HTTP test suites
```

## Status

The implemented scope is concept graph authoring through the three write endpoints. Production identity integration and the type-only content domains remain outside the implemented API.

The package declares `UNLICENSED`.
