# Java Blog - head

This repository contains every microservice required to run the java blog,
it doesn't have any code besides some test configs, run scripts etc.

## Running project
### It's a first time run I don't care about anything just show me the website:
idk the project isn't finished yet have some patience

### I changed some things, give me a nice dev env
idk it's not ready yet tweak something & try to run it

## Dependencies
- Docker

## Microservices

- **auth**: Handles user authentication, JWT issuance, and validation.
- **gateway**: Routes incoming requests based on URL and subdomain. Acts as a reverse proxy.
- **content-admin**: Admin panel backend, serves admin-specific content/services.
- **content-viewer**: Public content backend for general users.
- **media**: Media api for uploads and downloads.
- **frontend-client** Client's frontend hosted in docker container.
- **frontend-admin**: Admin's frontend hosted in docker container.

## Architecture & Flow (Option 2)

### Admin routes
1. Client → Gateway → Auth Service (for admin routes)
2. Auth service validates JWT and forwards request to target microservice
3. Target microservice processes request and returns response
4. Gateway forwards response back to client

### Client routes
1. Client → Gateway → Target microservice
2. Gateway forwards response back to client


## Project architectural decisions

- Gateway is supposed to only contain logic for routing
- Auth service owns all authentication logic.
- Auth is based on JWT
- Every microservice is in a separate docker container
- Every api request is made via 'api' subdomain
- Media is stored locally on a mounted volume(support for hosted services isn't planned for now)
- The only dependencie needed should be docker
