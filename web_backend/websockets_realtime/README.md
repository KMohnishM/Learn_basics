# WebSockets and Real-Time Systems

A structured curriculum covering real-time web protocols, server implementations, Server-Sent Events (SSE), horizontal scaling with Pub/Sub, and production security, testing, and operations.

## Module Map

| Module | Topic | Focus Areas |
| --- | --- | --- |
| [01_realtime_protocols_and_websocket_internals](./01_realtime_protocols_and_websocket_internals/) | Protocol Internals | Polling, long polling, RFC 6455 Upgrade handshake, frames, masking, ping/pong, close codes |
| [02_server_implementations_node_python_java](./02_server_implementations_node_python_java/) | Server Implementations | Node.js (`ws` & Socket.IO), Python (FastAPI & `websockets`), Java (Spring STOMP) |
| [03_sse_and_streaming_patterns](./03_sse_and_streaming_patterns/) | SSE and Streaming | `text/event-stream`, `EventSource`, `Last-Event-ID`, LLM token streaming, SSE vs WebSockets |
| [04_scaling_pub_sub_and_state](./04_scaling_pub_sub_and_state/) | Scaling and State | Redis Pub/Sub & Streams, Kafka fan-out, sticky sessions, backpressure, presence, reconnect jitter |
| [05_security_testing_and_production_ops](./05_security_testing_and_production_ops/) | Security and Operations | Ticket auth, CSWSH/Origin checks, Token Bucket rate limiting, Nginx/ALB/K8s, pytest/Vitest/k6, Prometheus |

Each module contains:
- `README.md` — deep theory with runnable code and production configurations.
- `QnA.md` — 15 interview-grade questions with code-backed answers.
- `CHEATSHEET.md` — dense reference tables and copy-ready snippets.

## Recommended Study Order

```text
01 Protocol Internals
        |
        v
02 Server Implementations (pick Node.js, Python, or Java — or compare all three)
        |
        +-------------------------------+
        v                               v
03 SSE & Streaming Patterns     04 Scaling, Pub/Sub & State
        |                               |
        +---------------+---------------+
                        v
        05 Security, Testing & Production Ops
```

Start with Module 01 to master the wire protocol before touching any library. Build at least one server in Module 02, then complete Modules 03 and 04 in either order depending on whether you are prioritizing one-way streaming (e.g., AI tokens, dashboards) or multi-node bidirectional chat/collaboration. Finish with Module 05 before deploying any real-time endpoint to production.

## Prerequisites

- **Core:** Solid understanding of HTTP/1.1, TCP, JSON, async/await, and REST authentication (JWTs, cookies).
- **Python 3.10+:** `fastapi`, `uvicorn`, `websockets`, `redis`, `pytest`, `httpx`, `prometheus-client`, `pyjwt`.
- **Node.js 18+:** `ws`, `socket.io`, `express`, `ioredis`, `prom-client`, `vitest` (or Jest).
- **Java (optional):** JDK 17+ and Maven/Gradle for Spring Boot WebSocket/STOMP examples.
- **Infrastructure:** Docker (to run Redis locally), `k6` (optional for load tests in Module 05).
