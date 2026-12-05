# `mflogstream` — Agent Guide

## Overview
Stateless reactive Java 17 / Spring Boot 3.1.4 WebFlux WebSocket service (`port: 30036`) that consumes log events from RabbitMQ (`logStream`) and broadcasts them in real time to connected `mffrontend` clients. Parent POM: `de.hf.myfinance:root`.

## Key Structure (`src/main/java/de/hf/myfinance/logstream/`)
- `LogstreamApplication.java` — Spring Boot entrypoint.
- `LogStreamWebSocketConfiguration.java` — Registers WebSocket handler on `/ws/logs`.
- `LogStreamWebSocketHandler.java` & `SessionWrapper.java` — Tracks active WebSocket sessions in a `ConcurrentHashMap` (180-minute timeout) and broadcasts incoming messages.
- `events/MflogProcessorConfig.java` — Spring Cloud Function consumer forwarding `Event<String, String>` (`CREATE`) payloads as `key:data`.

## Interfaces & Contracts
- **WebSocket Endpoint**: `ws://<host>:30036/ws/logs` (consumed by `mffrontend`'s `WebsocketService`).
- **RabbitMQ Inbound (`src/main/resources/application.yaml`)**:
  - `mflogProcessor-in-0` ← `logStream` (`logPublisherGroup`) — receives audit/log events published by all backend services via `mfframework`.
- **DB**: None.

## Build & Test
- **Tests**: 1 test file (`src/test/java/de/hf/myfinance/logstream/LogstreamApplicationTests.java` — basic `@SpringBootTest` `contextLoads()`).
- **Commands**:
  - Test: `mvn clean test -s settings.xml`
  - Image: `jib-maven-plugin` → `holgerfischer/myfinance-mflogstream:${project.version}`

## Specs & Maintenance
- Update this `AGENTS.md` whenever WebSocket paths, payload formats, or tests change.
