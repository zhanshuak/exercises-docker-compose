# Exercise 2.11: Containerized Development Environment

## Overview
For this exercise, I set up a containerized development environment for a Node.js backend application with a PostgreSQL database using Docker Compose (`docker-compose.yaml` in this directory).

## What Was Done
1. **Live Code Reloading (Bind Mount):** Mounted the local project directory (`./:/usr/src/app`) into the `app` container and configured `nodemon` so that any code changes made on the host machine automatically restart the server without rebuilding the image.
2. **Isolated Dependencies (Named Volume):** Added a named volume (`node_modules:/usr/src/app/node_modules`) to keep container-installed dependencies separate from the host filesystem and prevent conflicts.
3. **Containerized Database:** Added a `postgres:18` service (`db`) with persistent storage via a named volume (`db_data`) so a local PostgreSQL installation is not required on the host machine.
4. **Service Networking:** Connected the backend to the database using Docker Compose's internal DNS (`db:5432`) via environment variables.

## Usage
Start the development environment:
```bash
docker compose up
```
