# Traffic Simulation Platform

A real-time traffic simulation and route planning platform built with Spring Boot, PostgreSQL, WebSocket and JavaFX. Many vehicles move across a city graph at the same time, and their routes change with the live traffic.

## Features

- Dijkstra's shortest path for routes between intersections
- Congestion-aware routing: a road gets a higher weight when more vehicles are on it, so new vehicles avoid crowded roads
- Multi-threaded simulation: each vehicle moves on its own thread from an ExecutorService
- Live updates over WebSocket (STOMP): vehicle positions are sent to all connected clients
- REST API for intersections, roads and simulations
- PostgreSQL in a Docker container
- Two clients:
  - a web dashboard (HTML, CSS, JS) with a live vehicle table
  - a JavaFX desktop dashboard that draws the intersections and moving vehicles on a canvas

## Built with

- Java 21, Spring Boot 4
- Spring Data JPA and PostgreSQL (Docker)
- Spring WebSocket (STOMP over SockJS)
- JavaFX
- Maven

## Architecture

```
Client (Web / JavaFX)
        |
        v
REST API + WebSocket (Spring Boot)
        |
        v
RouteService (Dijkstra + congestion weighting)
        |
        v
SimulationService (multi-threaded vehicle engine)
        |
        v
PostgreSQL (Docker)
```

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/intersections | List all intersections |
| POST | /api/intersections | Create an intersection |
| GET | /api/roads | List all roads |
| POST | /api/roads | Create a road between two intersections |
| GET | /api/route?fromId=&toId= | Shortest path between two intersections |
| POST | /api/simulation/spawn?fromId=&toId= | Spawn a vehicle on the calculated route |
| GET | /api/simulation/active | List the active vehicles |

## What I practiced

- Graph algorithms (Dijkstra) on a routing problem
- Safe concurrent code (ConcurrentHashMap, synchronized, thread pools)
- Real-time communication with WebSocket
- REST API design with Spring Boot
- A relational database in a container (Docker and PostgreSQL)
- Two different clients (web and desktop) on the same backend
