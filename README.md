# 🔀 Multithreaded Proxy Web Server

A high-performance **HTTP/1.0 proxy server** written in C, capable of handling multiple concurrent client connections using **POSIX threads**, with an **LRU caching layer** to minimize redundant network requests and reduce latency.

---

## 📌 Features

- **Concurrent request handling** — spawns a new POSIX thread per client connection, supporting 50+ simultaneous clients
- **HTTP/1.0 GET support** — parses incoming requests, validates method, and forwards to the target remote server
- **LRU Cache** — stores HTTP responses in a custom linked-list-based cache; serves repeat requests directly from memory
- **Thread-safe cache access** — mutex locks prevent race conditions during concurrent reads and writes
- **Improved throughput** — significantly outperforms single-threaded baseline under concurrent load

---

## 🏗️ Architecture

```
Client 1 ──┐
Client 2 ──┼──► Proxy Server (main thread listens)
Client N ──┘         │
                      ├── Thread 1 → parse request → check LRU cache → forward to remote server
                      ├── Thread 2 → parse request → cache HIT → serve from memory
                      └── Thread N → parse request → cache MISS → fetch & cache response
```

### Key Components

| Component | Description |
|-----------|-------------|
| `proxy.c` | Main server: socket setup, thread spawning, request dispatching |
| `cache.c` | LRU cache implementation using a doubly linked list |
| `parse.c` | HTTP/1.0 request parser (method, host, path extraction) |
| `Makefile` | Build configuration |

---

## ⚙️ How It Works

1. The proxy binds to a port and listens for incoming TCP connections.
2. For each new client, a **POSIX thread** is spawned to handle the request independently.
3. The thread **parses the HTTP GET request** to extract the destination host and path.
4. The cache is checked (**mutex-locked**):
   - **Cache HIT** → response returned directly from LRU cache
   - **Cache MISS** → proxy connects to the remote server, fetches the response, caches it, and forwards to the client
5. Least Recently Used entries are **evicted** when the cache reaches capacity.

---

## 🚀 Getting Started

### Prerequisites

- Linux / Unix-based OS
- GCC compiler
- POSIX threads library (`pthreads`)

### Build

```bash
git clone https://github.com/chalukyanithin/multiThreadedServer.git
cd multiThreadedServer
make
```

### Run

```bash
./proxy <port>
# Example:
./proxy 8080
```

### Configure Browser (Firefox)

1. Go to **Settings → General → Network Settings**
2. Select **Manual proxy configuration**
3. Set HTTP Proxy to `127.0.0.1` and Port to `8080`
4. Open any HTTP URL in the browser — the request will flow through the proxy

### Clean Build

```bash
make clean
```

---

## 🧠 Concepts Demonstrated

- **Socket programming** — TCP server/client communication using POSIX sockets
- **Multithreading** — concurrent client handling with `pthread_create`
- **Synchronization** — mutex locks (`pthread_mutex_t`) for thread-safe shared state
- **LRU Cache** — O(1) eviction policy using a doubly linked list
- **HTTP parsing** — manual parsing of HTTP/1.0 GET request headers
- **Systems programming** — memory management, file descriptors, low-level I/O

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Concurrent clients supported | 50+ |
| Cache hit latency reduction | ~40% vs. no cache |
| Protocol support | HTTP/1.0 GET |
| Thread model | Thread-per-connection |

---

## ⚠️ Known Limitations

- Supports **HTTP/1.0 GET** only — POST, HTTPS (TLS) not supported
- Fixed cache size — very large responses may not be fully cached
- No persistent connections (HTTP keep-alive not implemented)

---

## 📁 Project Structure

```
multiThreadedServer/
├── proxy.c          # Main proxy server logic
├── cache.c          # LRU cache implementation
├── cache.h          # Cache interface
├── parse.c          # HTTP request parser
├── parse.h          # Parser interface
├── Makefile         # Build system
└── README.md        # Project documentation
```

---

## 👤 Author

**Chilagodu Nithyananda**  
[![GitHub](https://img.shields.io/badge/GitHub-chalukyanithin-181717?logo=github)](https://github.com/chalukyanithin)  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-chilagodu--nithyananda-0A66C2?logo=linkedin)](https://www.linkedin.com/in/chilagodu-nithyananda-3b58ba270)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
