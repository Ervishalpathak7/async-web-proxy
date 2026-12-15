# ⚡ Async Web Proxy in Rust

> A high-performance, event-driven web server and reverse proxy written from scratch in Rust with built-in TLS Termination , Request Forwarding , Rate Limiting , LRU Cache and Load Balancing capabilities.
> It is a **build-to-learn** project: every feature starts with studying the concepts behind it, then building it yourself.

---

## 🎯 Vision

The goal is a small, very fast **asynchronous** web server, in the same family as nginx, HAProxy or Envoy

```
            ┌──────────────────────────────────────────────┐
 Client ──► │  TLS termination ─► HTTP parser ─► Router    │
 (HTTPS)    │                                   │          │
            │                       ┌── LRU Cache (hit) ──►│──► Response
            │                       │                      │
            │                       └── Load Balancer ─────│──► Backend 1
            │                                              │──► Backend 2
            │                                              │──► Backend N
            └──────────────────────────────────────────────┘
```

## ✨ Core Features

| Feature | What it means |
|---|---|
| **Async I/O engine** |  |
| **Reverse proxy** | Forwards client requests to upstream servers, rewrites headers (`X-Forwarded-For`, `Host`, hop-by-hop headers), streams bodies, and reuses upstream connections from a pool. |
| **Load balancing** | Round robin, weighted round robin, least connections, and consistent hashing, with active and passive health checks. |
| **LRU caching** | In-memory response cache built from a hash map and a doubly linked list. It follows HTTP caching rules (`Cache-Control`, `ETag`, TTL) and is sharded so threads don't block each other. |
| **SSL/TLS termination** | HTTPS on the front end using OpenSSL with non-blocking handshakes, SNI (one certificate per host) and session resumption. |
| **HTTP/1.1, HTTP/2, HTTP/3** | One protocol-neutral request pipeline behind three frontends|
| **Status endpoint** | `GET /__status` returns JSON counters: connections, requests, cache hits, per-upstream health. |
| **Rate Limiting** | Tocken Bucket Algorithm

### Stretch goals
async logging, graceful reload, `sendfile` zero-copy static files, WebSocket proxying, response compression, TLS to upstreams.


## 🏗️ Target Architecture

```

```

## 📁 Layout

```
.

```

## 🛠️ Tech Stack

- **Language:** Rust

## 🚀 Build & Run



### 1. Requirements

| What | Version | Needed for |
|---|---|---|


#### Install the dependencies

**macOS (Homebrew)**

```bash
```




### 2. Build

### 5. Tests and debug builds

### 6. Troubleshooting

## 📊 Performance Goals

### Running the benchmarks


## 📚 Core Reading List


## 📜 License

MIT
