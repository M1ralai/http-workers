# http-workers

A multithreaded TCP server in **C**, built from the primitives up: a `pthread` worker pool fed by a hand-written, Go-style bounded channel. It is growing step by step into an HTTP/1.1 server.

> **Status: the concurrent TCP core works, the HTTP layer comes next.** The server accepts connections, hands them to its workers, then reads, logs and closes each one. It does not parse HTTP or send responses yet.

## Why this project?

Rather than treating concurrency and networking as black boxes, this project is an excuse to implement and understand their building blocks. It started with a Go-inspired channel experiment in C and has grown into a small worker-based server.

The focus is on learning by building, debugging, measuring, and revisiting design decisions—not on making a production-ready web server.

## Current implementation

- **Bounded pointer channel** (`src/channel/`): a circular-buffer design using `pthread_mutex_t` and two `pthread_cond_t` condition variables to coordinate producers and consumers.
- **Listener** (`src/connection/`): a loopback TCP socket on port `8080`. The main thread accepts connections and pushes each socket into the channel.
- **Backpressure**: the channel holds 8 waiting connections. When it is full, the accept loop blocks until a worker is free.
- **Fixed worker pool** (`src/connection/`): four `pthread` workers share the channel. Each takes a connection, reads up to 2048 bytes once, appends them to `request.log`, prints them and closes the socket.
- **Groundwork for HTTP**: request, response and header types, and a binary search tree that maps endpoints to handlers. Workers do not use them yet.
- **Simple logger** (`src/logger/`): a small header-based logging utility.
- **Sanitizer-enabled builds**: the Makefile uses Clang's AddressSanitizer and UndefinedBehaviorSanitizer.

### Known limitations

- No response is sent, so an HTTP client such as `curl` reports an empty reply.
- Each connection gets a single `recv()`, so a request that arrives in parts or is larger than the buffer is cut off.
- There is no graceful shutdown yet. Workers understand a shutdown token, but the accept loop never sends one. Stop the server with Ctrl-C.

## Architecture

```text
             clients on 127.0.0.1:8080
                         |
                         v
             +-----------------------+
             |      Main thread      |
             | accept() -> push(fd)  |
             +-----------+-----------+
                         |
                         v
             +-----------------------+
             | Bounded channel (8)   |
             | mutex + 2 conditions  |
             +-----------+-----------+
                         |
       +-----------+-----+-----+-----------+
       |           |           |           |
       v           v           v           v
   +--------+  +--------+  +--------+  +--------+
   |Worker 0|  |Worker 1|  |Worker 2|  |Worker 3|
   +--------+  +--------+  +--------+  +--------+
       pop(fd) -> recv() -> log -> close()
```

## Build and run

Requirements: a C compiler with pthread support, Make, and Clang sanitizer support for the current Makefile.

```sh
git clone https://github.com/M1ralai/http-workers.git
cd http-workers
mkdir -p bin
make
```

`make` currently **builds and runs** the program. From another terminal, send it something and watch a worker pick it up:

```sh
curl http://127.0.0.1:8080/hello
```

`curl` ends with "Empty reply from server", which is expected for now.

The default build uses:

```text
-g -O0 -fsanitize=address,undefined -pthread -Wall -Wextra -Wconversion -Wsign-conversion
```

## Repository layout

```text
src/
  main.c                  Entry point
  channel/
    channel.h             Channel API
    channel.c             Bounded queue and synchronization
  connection/
    connection.h          Configuration and HTTP types
    connection.c          Listener, worker pool, handler tree
  logger/
    logger.h              Logging utility
makefile                  Build and run
```

## Roadmap

The plan is deliberately incremental. Each stage should leave something that can be tested before moving to the next one.

### 0. Make the concurrency foundation reliable

- [ ] Validate allocation and `pthread_*` error paths.
- [ ] Add cleanup for workers, the server, and the channel.
- [ ] Test full/empty queue behavior and multiple producers/consumers.
- [ ] Run sanitizer-backed stress tests and investigate deadlocks.

### 1. Connect the worker pool to sockets

- [x] Create a listening TCP socket (`socket`, `bind`, `listen`, `accept`).
- [ ] Define an owned connection/job representation.
- [x] Enqueue accepted connections for workers.
- [ ] Handle reads, writes, partial I/O, and connection closure.
- [ ] Define shutdown behavior for active and queued connections.

### 2. Build a minimal HTTP/1.1 layer

- [ ] Parse request lines and headers with explicit size limits.
- [ ] Define a valid header representation and request/response lifecycle.
- [ ] Generate correct status lines, headers, and response bodies.
- [ ] Support a minimal route/handler interface.
- [ ] Add request-body handling and basic HTTP error responses.
- [ ] Explore persistent connections after basic correctness is established.

### 3. Test, measure, and refine

- [ ] Add unit tests and integration tests.
- [ ] Benchmark throughput and latency under different worker/queue sizes.
- [ ] Document memory usage and the impact of design choices.
- [ ] Compare blocking I/O with event-driven approaches (optional).
- [ ] Revisit channel storage, allocation strategies, and backpressure.

## Scope

This is a **learning project**, not a production-ready HTTP server. Security hardening, complete HTTP compliance, and high performance are not current claims.

The roadmap is a direction, not a promise: the implementation will change as the project—and my understanding of C systems programming—develops.
