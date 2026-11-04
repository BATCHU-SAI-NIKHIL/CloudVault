# CloudVault - Docker Deployment Guide

This guide explains how to build and run the CloudVault Migrator using Docker and Docker Compose. This deployment method containerizes both the Spring Boot backend and the React frontend, ensuring a consistent environment across different systems.

## Prerequisites
- **Docker Engine** (or Docker Desktop on Windows/Mac)
- **Docker Compose**
- A valid `backend/.env` file containing your Google OAuth credentials:
  ```env
  GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
  GOOGLE_CLIENT_SECRET=your-client-secret
  TOKEN_ENCRYPTION_KEY=your-32-character-secret-key!!!!!
  ```

## Running the Application

To start the entire stack in the background, run the following command from the root of the project:

```bash
docker compose up --build -d
```

### What this does:
1. **Backend Build**: Compiles the Spring Boot application using Maven and packages it into a `cloudvalut-backend` image.
2. **Frontend Build**: Compiles the React + Vite frontend using Node.js and packages it into an NGINX container (`cloudvalut-frontend`).
3. **Starts Services**:
   - Backend API available at `http://localhost:9090`
   - Frontend UI available at `http://localhost:5173`
   - Maps a persistent volume (`backend-data`) so your H2 database survives container restarts.

## Stopping the Application

To gracefully stop and remove the containers:

```bash
docker compose down
```
If you also want to remove the database volume and reset the application state:
```bash
docker compose down -v
```

## Viewing Logs

To view the live logs from both containers:
```bash
docker compose logs -f
```
To view logs for a specific service:
```bash
docker compose logs -f backend
# or
docker compose logs -f frontend
```

## Networking Details
Thanks to dynamic host routing, you can access the frontend from other devices on your local network using your machine's IP address (e.g., `http://192.168.x.x:5173`). The OAuth redirects will automatically resolve to the correct URL.
