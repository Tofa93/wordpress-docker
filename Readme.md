# WordPress Docker Deployment

A containerized WordPress deployment using Docker Compose and MariaDB, developed as part of the DevSecOps training program.

## Table of Contents

- [Description](#description)
- [Repository Structure](#repository-structure)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [Security](#security)
- [Testing](#testing)

## Description

This repository provides a Docker Compose setup for running WordPress with a MariaDB database.

### Features

- Official WordPress and MariaDB Docker images
- Environment-based configuration
- Persistent database and WordPress storage
- Shared Docker bridge network
- Automatic container restarts
- Local and cloud deployment

## Repository Structure

| File | Description |
|---|---|
| `docker-compose.yaml` | Defines services, volumes, and networking. |
| `.gitignore` | Excludes sensitive and unnecessary files. |
| `example.env` | Template for environment variables. |
| `README.md` | Project documentation. |

The `.env` file must be created locally and is excluded from version control.

## Quickstart

### Prerequisites

- Git
- Docker
- Docker Compose v2

### Installation

Clone the repository:

```bash
git clone https://github.com/tofa93/wordpress-docker.git
cd wordpress-docker
```

Create the environment configuration:

```bash
cp example.env .env
```

On Windows PowerShell:

```powershell
Copy-Item example.env .env
```

Configure the required database credentials in `.env`.

Start the application:

```bash
docker compose up -d
```

Open WordPress in your browser:

- Local: `http://localhost:8080`
- Cloud: `http://<SERVER-IP>:8080`

Complete the WordPress installation wizard and create an administrator account.

## Usage

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `WORDPRESS_PORT` | External WordPress port | `8080` |
| `DB_NAME` | Database name | `wordpress` |
| `DB_USER` | Database username | Required |
| `DB_PASSWORD` | Database user password | Required |
| `DB_ROOT_PASSWORD` | Database root password | Required |

Modify the `.env` file to customize the deployment.

Database initialization variables are applied when the database volume is first created. Changing credentials after initialization requires updating the existing database configuration.

### Container Management

Start the services:

```bash
docker compose up -d
```

Stop the services:

```bash
docker compose down
```

Restart the services:

```bash
docker compose restart
```

Check the container status:

```bash
docker compose ps
```

View container logs:

```bash
docker compose logs -f
```

### Persistent Storage

The following Docker volumes are used:

- `wordpress_data`: Stores WordPress files, plugins, themes, and uploads.
- `db_data`: Stores MariaDB database contents.

Data is preserved when containers are restarted or recreated.

**Warning:** Running `docker compose down -v` permanently removes the associated volumes and their data.

### Networking

Both services communicate through the dedicated `wordpress_network` bridge network.

Only the WordPress service exposes a port to the host. The database is not directly accessible from outside the Docker network.

## Security

- Credentials are configured through environment variables.
- The `.env` file is excluded from version control.
- No credentials or sensitive IP addresses are hardcoded.
- Database ports are not publicly exposed.
- Required credentials are validated by Docker Compose.
- HTTPS is recommended for permanent public deployments.

## Testing

The following tests were successfully performed locally and on a cloud VM:

- [x] WordPress accessibility on port 8080
- [x] Database connectivity
- [x] Administrator login
- [x] Data persistence after container recreation
- [x] Automatic WordPress container restart
- [x] Automatic MariaDB container restart

The deployment meets the functional requirements of the project checklist.# WordPress Docker Deployment

A containerized WordPress deployment using Docker Compose and MariaDB, developed as part of the DevSecOps training program.

## Table of Contents

- [Description](#description)
- [Repository Structure](#repository-structure)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [Security](#security)
- [Testing](#testing)

## Description

This repository provides a Docker Compose setup for running WordPress with a MariaDB database.

### Features

- Official WordPress and MariaDB Docker images
- Environment-based configuration
- Persistent database and WordPress storage
- Shared Docker bridge network
- Automatic container restarts
- Local and cloud deployment

## Repository Structure

| File | Description |
|---|---|
| `docker-compose.yaml` | Defines services, volumes, and networking. |
| `.gitignore` | Excludes sensitive and unnecessary files. |
| `example.env` | Template for environment variables. |
| `README.md` | Project documentation. |

The `.env` file must be created locally and is excluded from version control.

## Quickstart

### Prerequisites

- Git
- Docker
- Docker Compose v2

### Installation

Clone the repository:

```bash
git clone https://github.com/tofa93/wordpress-docker.git
cd wordpress-docker
```

Create the environment configuration:

```bash
cp example.env .env
```

On Windows PowerShell:

```powershell
Copy-Item example.env .env
```

Configure the required database credentials in `.env`.

Start the application:

```bash
docker compose up -d
```

Open WordPress in your browser:

- Local: `http://localhost:8080`
- Cloud: `http://<SERVER-IP>:8080`

Complete the WordPress installation wizard and create an administrator account.

## Usage

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `WORDPRESS_PORT` | External WordPress port | `8080` |
| `DB_NAME` | Database name | `wordpress` |
| `DB_USER` | Database username | Required |
| `DB_PASSWORD` | Database user password | Required |
| `DB_ROOT_PASSWORD` | Database root password | Required |

Modify the `.env` file to customize the deployment.

Database initialization variables are applied when the database volume is first created. Changing credentials after initialization requires updating the existing database configuration.

### Container Management

Start the services:

```bash
docker compose up -d
```

Stop the services:

```bash
docker compose down
```

Restart the services:

```bash
docker compose restart
```

Check the container status:

```bash
docker compose ps
```

View container logs:

```bash
docker compose logs -f
```

### Persistent Storage

The following Docker volumes are used:

- `wordpress_data`: Stores WordPress files, plugins, themes, and uploads.
- `db_data`: Stores MariaDB database contents.

Data is preserved when containers are restarted or recreated.

**Warning:** Running `docker compose down -v` permanently removes the associated volumes and their data.

### Networking

Both services communicate through the dedicated `wordpress_network` bridge network.

Only the WordPress service exposes a port to the host. The database is not directly accessible from outside the Docker network.

## Security

- Credentials are configured through environment variables.
- The `.env` file is excluded from version control.
- No credentials or sensitive IP addresses are hardcoded.
- Database ports are not publicly exposed.
- Required credentials are validated by Docker Compose.
- HTTPS is recommended for permanent public deployments.

## Testing

The following tests were successfully performed locally and on a cloud VM:

- [x] WordPress accessibility on port 8080
- [x] Database connectivity
- [x] Administrator login
- [x] Data persistence after container recreation
- [x] Automatic WordPress container restart
- [x] Automatic MariaDB container restart

The deployment meets the functional requirements of the project checklist.