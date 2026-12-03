# Real-time Chat App

> **Personal project**: a microservice-based chat application built to learn real-time messaging, service-to-service communication and Redis.

A real-time chat built with Spring Boot microservices and a React frontend. Messages are delivered over WebSocket/STOMP with delivery and read receipts, typing indicators, reactions and replies. Online presence is shared between services through Redis Pub/Sub, all traffic goes through an API gateway that validates JWT tokens, and message sending is rate-limited with a Redis-backed token bucket.

## Screenshots
<img width="901" height="441" alt="chat (1)" src="https://github.com/user-attachments/assets/c995a2a2-15e4-4693-9f63-4e8ede522114" />
<img width="901" height="442" alt="profile-themes" src="https://github.com/user-attachments/assets/cf009e9e-2cbf-4859-b01c-5d52aee70425" />
<img width="901" height="439" alt="typing-online" src="https://github.com/user-attachments/assets/3e1f24c3-f2db-47f9-8d66-ff3fb12f06d1" />


## Features

- **Real-time messaging** over WebSocket (STOMP + SockJS)
- **Message status**: `SENT` → `DELIVERED` → `SEEN` (read receipts)
- **Typing indicators**, **reactions** and **replies** to specific messages
- **Online presence and last seen**, broadcast between services with Redis Pub/Sub
- **Media sharing**: image uploads stored on Cloudinary
- **Authentication**: registration and login with JWT, validated centrally in the API gateway
- **Rate limiting**: token bucket algorithm stored in Redis (per user)
- **User search** and profile avatars

## Architecture

```
                         ┌──────────────┐
  React frontend ──────► │  API Gateway │  (JWT validation, routing)
                         └──────┬───────┘
        ┌───────────────┬───────┴───────┬────────────────┐
        ▼               ▼               ▼                ▼
   ┌─────────┐    ┌──────────┐    ┌─────────┐     ┌──────────┐
   │  Auth   │    │ Message  │    │  Media  │     │ Presence │
   └────┬────┘    └────┬─────┘    └────┬────┘     └────┬─────┘
        ▼              ▼               ▼               ▼
    PostgreSQL     PostgreSQL      PostgreSQL        Redis
                   + Redis         + Cloudinary
```

| Service    | Port | Responsibility |
|------------|------|----------------|
| `gateway`  | 8090 | Single entry point, routes requests and validates JWT for every request |
| `auth`     | 8080 | Registration, login, JWT issuing, user profiles and search |
| `message`  | 8081 | Conversations, messages, WebSocket/STOMP, read receipts, reactions, rate limiting |
| `media`    | 8082 | File uploads to Cloudinary |
| `presence` | 8083 | Online/offline status and last seen, publishes changes to Redis |
| `front`    | 5173 | React client |

Each service has its own database (database-per-service).
<img width="1132" height="770" alt="architecture" src="https://github.com/user-attachments/assets/d0b1d99d-6ee8-460c-be0e-fcb164ee6137" />


## Tech Stack

- **Backend:** Java, Spring Boot, Spring Cloud Gateway, Spring WebSocket (STOMP), Spring Data JPA, Spring Security, JWT
- **Data:** PostgreSQL (one per service), Redis (presence, Pub/Sub, rate limiting)
- **Storage:** Cloudinary
- **Frontend:** React, Vite, STOMP.js, SockJS
- **Infrastructure:** Docker, Docker Compose

## How to Run

Requires Docker and Docker Compose.

1. Create a `.env` file in the project root (see `.env.example`) and fill in your values. A Cloudinary account is needed for media uploads.
2. Build and start everything:
   ```bash
   docker-compose up --build
   ```
3. Open `http://localhost:5173`, register two users (e.g. in two browser windows) and start chatting.

## Project Structure

```
auth/       authentication and user service
gateway/    API gateway
message/    messaging service (WebSocket, conversations, rate limiter)
media/      media upload service
presence/   presence service
front/      React frontend
```
