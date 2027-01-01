# Two-Tier Application Deployment Using Docker

## Project Overview

Deployed a two-tier Flask and MySQL application
using Docker and Docker Compose on Red Hat Linux.

## Application Screenshot

![Docker Application](website.png.png)

## Technologies Used

- Red Hat Enterprise Linux 9.4
- Docker
- Docker Compose
- Docker Scout
- Python Flask
- MySQL 8.4
- Git and GitHub

## Project Architecture

Browser → Flask Container → MySQL Container → Docker Volume

## My Contributions

- Installed and configured Docker Engine.
- Built Docker images using Dockerfile.
- Created a custom Docker bridge network.
- Deployed Flask and MySQL containers.
- Configured persistent storage using Docker volumes.
- Verified database connectivity.
- Tested data persistence after container recreation.
- Deployed the application using Docker Compose.
- Resolved container name conflicts.
- Customized the application interface.
- Generated a software inventory using Docker Scout.

## Application Port

- Flask: 5000
- MySQL: 3306 (Internal)

## Learning Outcomes

- Containerization
- Multi-container deployment
- Docker networking
- Persistent storage
- Container troubleshooting
- Software inventory management

## Future Improvements

- CI/CD pipeline
- Kubernetes deployment
- Application monitoring

## Acknowledgements

Original application and Docker configuration
by Train With Shubham.


## Deployment and Documentation

Sachin Parmar
## 🚀 Project Architecture

```mermaid
flowchart TD
    A[Web Browser] --> B[Port 5001]
    B --> C[Flask Container]
    C --> D[Docker Bridge Network]
    D --> E[MySQL Container]
    E --> F[Persistent Docker Volume]
```

## 🛠️ Prerequisites

- Linux
- Docker Engine
- Docker Compose
- Git

## Installation and Deployment

### 1. Clone the deployment repository

```bash
git clone https://github.com/Sachinmali17/docker-two-tier-project.git
```

### 2. Download the original application source

```bash
git clone https://github.com/LondheShubham153/two-tier-flask-app.git
```

### 3. Enter the project directory

```bash
cd docker-two-tier-project
```

### 4. Build the Docker image

```bash
docker build -t sachin-flask-app:v1 -f Dockerfile ../two-tier-flask-app
```

### 5. Configure environment variables

```bash
cp .env.example .env
chmod 600 .env
vi .env
```

Replace the placeholder passwords with strong passwords.

### 6. Deploy the application

```bash
docker compose up -d
```

### 7. Verify running containers

```bash
docker compose ps
```

### 8. Access the application

http://localhost:5001

### 9. Stop the application

```bash
docker compose stop
```

## Security Practices

- Non-root Flask application user
- Environment-based password configuration
- Database port restricted to the Docker network
- Sensitive files excluded using .gitignore

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Container name conflict | Renamed existing containers |
| Database persistence | Configured Docker volumes |
| Port conflict | Used port 5001 |
| Database startup dependency | Configured MySQL health check |

## Future Improvements

- CI/CD pipeline integration
- Kubernetes deployment
- Prometheus and Grafana monitoring
- Automated testing

