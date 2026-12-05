# Enigma – Secure Self-Destructing Notes

**A DevOps-focused deployment of a secure, self-destructing note-sharing application**

## Overview

Enigma is a privacy-focused, self-hostable application that allows users to share sensitive information through temporary, encrypted notes. Users can create a note, generate a unique sharing link, and send it to anyone. Once the note reaches its configured view limit or expiration time, its contents are automatically destroyed.

Built with a **DevOps-first approach**, this project focuses on containerization, deployment automation, service orchestration, and infrastructure management while providing a practical use case for modern DevOps tools and workflows.

The application uses client-side encryption, ensuring that sensitive note contents are encrypted before reaching the server. The encryption key is shared through the URL rather than being transmitted to the backend.

## Why Enigma?

Sharing sensitive information through conventional messaging platforms, emails, or cloud-based documents often means leaving behind permanent copies of information that should only be temporary.

Enigma addresses this problem by providing:

- **Privacy:** Notes are encrypted on the client side before transmission.
- **Controlled Access:** Limit how many times a note can be viewed.
- **Automatic Destruction:** Notes expire after a configured duration or view limit.
- **Self-Hosting:** Run your own instance and maintain control over your infrastructure.
- **Minimal Data Retention:** Temporary information does not need to remain accessible indefinitely.

Beyond the application itself, Enigma demonstrates how a modern application can be packaged, deployed, configured, and maintained using DevOps practices.

## Key Features

- End-to-end encrypted note sharing.
- Self-destructing notes with configurable expiration.
- View-count restrictions for shared notes.
- Unique, shareable links for every note.
- Docker-based containerization.
- Redis-backed temporary data storage.
- Self-hosted deployment.
- Easy service management through Docker Compose.

## 🛠️ Technology Stack

| Technology     | Purpose                                       |
| -------------- | --------------------------------------------- |
| Rust           | Backend application                           |
| Svelte         | Frontend interface                            |
| Redis          | Temporary in-memory data storage              |
| Docker         | Application containerization                  |
| Docker Compose | Multi-container orchestration                 |
| Linux          | Deployment environment                        |
| AWS            | Cloud infrastructure (deployment environment) |

## 🏗️ Architecture

Enigma follows a containerized, multi-service architecture consisting of the application and Redis.

```text
             User / Browser
                   |
                   v
          +------------------+
          |      Enigma      |
          |  Frontend + API  |
          +------------------+
                   |
                   v
          +------------------+
          |      Redis       |
          |  Temporary Data |
          +------------------+
```

The application and Redis run as separate containers, communicating through an internal Docker network.

Docker Compose manages the services, making deployment and lifecycle management straightforward.

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/)

### 1. Clone the Repository

```bash
git clone https://github.com/harrythe13th/enigma.git
cd enigma
```

### 2. Start the Application

Build and start the containers using Docker Compose:

```bash
docker compose up -d
```

This command builds the required images (if necessary), creates the containers, configures the network, and starts the application in detached mode.

### 3. Verify the Deployment

Check whether the containers are running:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

### 4. Access Enigma

Open the application in your browser:

```text
http://localhost:8000
```

Replace `PORT` with the port configured in your `docker-compose.yml`.

### 5. Stop the Application

```bash
docker compose down
```

To remove associated Compose-managed volumes as well:

```bash
docker compose down -v
```

**Note:** Removing volumes permanently deletes their stored data.
