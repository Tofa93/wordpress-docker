# WordPress Project Checklist

## 1. Repository

### Required Files

- [x] .gitignore is available.
- [x] docker-compose.yaml is available.
- [x] README.md is available.
- [x] All repository files are documented.

### Docker Compose

- [x] Two services are defined: wordpress and db.
- [x] Environment variables are configured.
- [x] Database credentials are not hardcoded.
- [x] Database data is persisted using volumes.
- [x] Both services share the same network.

### README

- [x] Table of Contents
- [x] Repository Description
- [x] Quickstart
- [x] Usage

## 2. Documentation

- [x] Project documentation is provided in README.md.
- [x] Documentation is written in English.

## 3. Security

- [x] No SSH keys are stored in the repository.
- [x] No hardcoded passwords, tokens or usernames.
- [x] No sensitive IP addresses are stored.
- [x] Sensitive configuration is stored in .env.
- [x] .env is excluded from version control.

## 4. Code Conventions

- [x] Environment variables use UPPER_CASE_WITH_UNDERSCORE.
- [x] Variable references use ${VARIABLE} notation.
- [x] Default values are provided where appropriate.

## 5. Testing

- [x] WordPress is accessible on the cloud VM via port 8080.
- [x] Administrator login works.
- [x] Data persists after container recreation.
- [x] WordPress restarts automatically.
- [x] MariaDB restarts automatically.

## 6. Additional Features

- [x] Persistent WordPress storage.
- [x] Environment configuration template.
- [x] Required environment variable validation.
- [x] Database port is not publicly exposed.