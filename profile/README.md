# Distributed Computing

This organisation contains the source code for **Townhall**, a distributed messaging application developed as part of a Year 4 Distributed Computing course. The project demonstrates the design and integration of a custom application-layer protocol over TLS, a layered REST backend, and a browser-based client — all containerised and orchestrated with Docker Compose.

---

## System Overview

The system is composed of three independently deployable services.

### SMP Server (`echo-server`)

A multithreaded TCP server written in Java 21 that implements the **Short Message Protocol (SMP)** — a line-delimited, text-based protocol transported over TLS. The server manages user authentication against an in-memory user store and persists messages in memory on a per-session basis. Multiple client sessions are handled concurrently via threads.

### Backend API (`Backend`)

A .NET 10 ASP.NET Core REST API that acts as an intermediary between HTTP clients and the SMP server. The project follows a clean layered architecture:

| Layer | Responsibility |
|---|---|
| `Backend.API` | HTTP controllers, filters, dependency injection |
| `Backend.Application` | Command and query handlers (use cases) |
| `Backend.Domain` | Aggregates, value objects, domain logic |
| `Backend.Infrastructure` | SMP TCP/TLS client, in-memory repository |
| `Backend.Console` | Interactive CLI client for direct server interaction |

The API performs certificate pinning on every TLS connection to the SMP server, comparing thumbprints against the server's exported certificate.

### Frontend (`townhall`)

A Next.js 16 / React 19 single-page application written in TypeScript. It consumes the Backend REST API and provides the user-facing messaging interface. The frontend is built with Tailwind CSS v4 and shadcn/ui components.

---

## Repositories

| Repository | Language / Stack | Purpose |
|---|---|---|
| [`echo-server`](https://github.com/SDJVDF-Distributed-Computing/echo-server) | Java 21, Maven | SMP protocol server over TLS |
| [`Backend`](https://github.com/SDJVDF-Distributed-Computing/Backend) | C#, .NET 10, ASP.NET Core | REST API bridging HTTP clients to the SMP server |
| [`townhall`](https://github.com/SDJVDF-Distributed-Computing/townhall) | TypeScript, Next.js 16, React 19 | Web frontend |
| [`infra`](https://github.com/SDJVDF-Distributed-Computing/infra) | Docker Compose | Full-stack local orchestration |

---

## Running the Full Stack

Prerequisites: Docker with Compose v2.

```bash
git clone https://github.com/SDJVDF-Distributed-Computing/infra.git
cd infra
cp .env.example .env
docker compose up -d
```

Services start in dependency order — `smp-server` → `backend` → `frontend` — each waiting for the previous to pass its health check. Once up:

| Service | Address |
|---|---|
| Frontend | `http://localhost:3000` |
| Backend API | `http://localhost:1234` |
| SMP Server | internal only (`8443`) |

---

## SMP Protocol Reference

SMP is a line-delimited text protocol over TLS/TCP. A typical session proceeds as follows:

```
→ HELO <username>
← 201 <challenge>

→ AUTH <username> <password>
← 200 OK

→ UPLD <message content>
← 200 OK

→ DNLD
← 202 <message>
← 202 <message>
← 203 EndMessages

→ QUIT
← 200 OK
```

**Command reference:**

| Command | Description |
|---|---|
| `HELO <username>` | Initiate login; server responds with a challenge |
| `AUTH <username> <password>` | Complete authentication |
| `UPLD <message>` | Store a message on the server |
| `DNLD` | Retrieve all stored messages; ends with `203 EndMessages` |
| `QUIT` | Terminate the session |
