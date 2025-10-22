# Rudra

This repository contains a multi-service application with frontend and backend components.

Quick start (development)
- Install dependencies: `yarn install`
- Start backend: `cd backend && yarn start`
- Start frontend: `cd frontend && yarn start`
- Run all with Docker Compose: `docker-compose up --build`

Structure
- backend/ — backend service (Node/Express, Python, etc.)
- frontend/ — frontend app (React, Vue, etc.)
- scripts/ — helper scripts
- terraform/ — infrastructure as code
- tests/ — integration/unit tests

CI/CD
A sample `buildspec.yml` is provided for AWS CodeBuild.

Contributing
- Create branches for features/bugs.
- Run tests and linters before opening PRs.
