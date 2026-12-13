## PROJECT:
For this exercise, I used the ToDO application from Full Stack Open Part 12 (https://github.com/gus25888/fullstackopen-containers.git).
The application consists of React frontend and a Node.js/Express backend.

The goal was to create a containerized development environment using Docker and Docker compose.

## Dockerfiles

I created a separate Dockerfile for the frontend and backend.

Both Dockerfiles use a Node.js base image and perform the following steps:

- Set the working directory inside the container.
- Copy package.json and package-lock.json.
- Install dependencies using npm ci.
- Copy the application source code.
- Start the application in development mode.

The frontend runs using Vite. The backend uses Nodemon to restart the server when source files change.

## Docker Compose

The docker-compose.yml file defines five services:

- **frontend:** builds and runs the React development server.
- **backend:** builds and runs the Node.js/Express server.
- **mongo:** stores Todo items.
- **redis:** provides the supporting Redis service required by the backend.
- **nginx:** acts as a reverse proxy and provides a single entry point to the application.

Docker Compose automatically creates a network for the services. They communicate with each other using their service names.
The frontend and backend are built from their respective Dockerfiles using the build option.
Environment variables configure the frontend API address and the backend database connections.

The **depends_on** option defines the startup order of the backend and Nginx services in relation to their dependencies.

## Nginx reverse proxy

Nginx is used as the single entry point to the application.

It forwards requests as follows:

- `/` to the frontend on port 5173.
- `/api/` to the backend on port 3000.

Only the Nginx port is published to the host:
`8081:80`

The application is available at:
-- http://localhost:8081

## Development with Bind Mounts

Bind mounts connect the local source code directories to the corresponding directories inside the frontend and backend containers.
The frontend uses Vite Hot Module Replacement to update the browser automatically when frontend files change.

The backend uses Nodemon to restart the server automatically when backend files change.
Separate named volumes are used for the node_modules directories so that installed dependencies remain inside the containers.

As a result, source code changes do not require rebuilding Docker images.

## Persistent data

MongoDB uses a named Docker volume mounted at `/data/db`.
This keeps Todo data when containers are removed and recreated.

## Running the environment

From the 2_11 directory, start the development environment with:

```bash
docker compose up
