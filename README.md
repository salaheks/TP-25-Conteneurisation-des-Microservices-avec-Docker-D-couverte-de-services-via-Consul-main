# Microservices Containerization with Docker & Consul

This project demonstrates the containerization of microservices using Docker, service discovery via Consul, and an API Gateway for routing. It includes two business microservices (`Client` and `Voiture`) and a centralized database.

## Architecture

The system follows a microservices architecture:
- **API Gateway**: Entry point for all requests, providing routing to internal services.
- **Client Service**: Manages client entities.
- **Voiture Service**: Manages vehicle entities.
- **Consul**: Used for service registration and discovery.
- **MySQL**: Persistent storage for all services.
- **phpMyAdmin**: Web interface for database management.

```mermaid
graph TD
    ClientApp[User/Browser] --> Gateway[API Gateway :8888]
    Gateway --> ClientSvc[Client Service :8088]
    Gateway --> VoitureSvc[Voiture Service :8089]
    ClientSvc --> MySQL[(MySQL :3310)]
    VoitureSvc --> MySQL
    ClientSvc -.-> Consul[Consul :8500]
    VoitureSvc -.-> Consul
    Gateway -.-> Consul
```

## Technologies

- **Java 17** & **Spring Boot 3**
- **Spring Cloud Gateway**
- **Spring Cloud Consul** (Discovery)
- **Spring Data JPA** & **Hibernate**
- **Docker** & **Docker Compose**
- **MySQL**

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop) installed and running.

## Getting Started

### 1. Build and Start Services
Run the following command in the root directory:
```bash
docker-compose up --build -d
```

![Docker Desktop Containers](scann/docker_desktop.png)

> [!NOTE]
> The MySQL host port is mapped to **3310** to avoid conflicts with potential local MySQL instances running on the default port 3306.

### 2. Verify Infrastructure
- **Consul UI**: [http://localhost:8500](http://localhost:8500) - Check if all services are registered.

![Consul Services](scann/consul_services.png)

- **phpMyAdmin**: [http://localhost:8081](http://localhost:8081) - Manage the `Micro_ClientDB` and `Micro_VoitureDB`.

![phpMyAdmin Database](scann/phpmyadmin.png)

## API Endpoints

### Gateway (Entry Point)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `http://localhost:8888/client-service/clients` | List all clients |
| GET | `http://localhost:8888/voiture-service/voitures` | List all vehicles |

### Individual Services
- **Client Service**: `http://localhost:8088/clients`
- **Voiture Service**: `http://localhost:8089/voitures`


