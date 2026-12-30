# Taha Klai

Software engineer working on databases, developer tools and distributed systems.

I build tools that make it easier to see what a program is doing. My latest projects let you follow a SQL query down to a disk page, a function call down to a stack frame, or a cache eviction through a restart.

## Systems you can explore

| **[MiniDB](https://github.com/TahaKlai/MiniDB)** · C++20 | **[AtlasLang](https://github.com/TahaKlai/AtlasLang)** · OCaml | **[PulseDB](https://github.com/TahaKlai/PulseDB)** · Go |
| --- | --- | --- |
| [![Query plan comparison](https://raw.githubusercontent.com/TahaKlai/MiniDB/v0.1.0/desktop.png)](https://github.com/TahaKlai/MiniDB/blob/v0.1.0/desktop.png) | [![Bytecode debugger](https://raw.githubusercontent.com/TahaKlai/AtlasLang/main/docs/desktop.png)](https://github.com/TahaKlai/AtlasLang/blob/main/docs/desktop.png) | [![Cache eviction console](https://raw.githubusercontent.com/TahaKlai/PulseDB/main/docs/desktop.png)](https://github.com/TahaKlai/PulseDB/blob/main/docs/desktop.png) |
| Compare two query plans | Step through recursion | Watch a key get evicted |

### [MiniDB](https://github.com/TahaKlai/MiniDB) · C++20, Linux, database internals

I built a SQL engine with a persistent B+ tree and full-page redo logging. In the 10,000-order Studio demo, a range query returned the same eight rows with 2 logical page visits through the index and 189 through a scan.

[Download v0.1.0](https://github.com/TahaKlai/MiniDB/releases/tag/v0.1.0) · [See Studio](https://github.com/TahaKlai/MiniDB/blob/v0.1.0/desktop.png) · [Reproduce the benchmarks](https://github.com/TahaKlai/MiniDB/blob/v0.1.0/BENCHMARKS.md)

### [AtlasLang](https://github.com/TahaKlai/AtlasLang) · OCaml, compilers, virtual machines

I implemented two ways to run the same statically typed language. One evaluator walks the syntax tree, while a compiler emits instructions for a stack machine. I compare their results to catch mistakes in the compiler and VM. The debugger lets you replay a recursive call and see where each return value lands.

[Trace a program](https://github.com/TahaKlai/AtlasLang/blob/main/LEARNING.md) · [Compare execution methods](https://github.com/TahaKlai/AtlasLang/blob/main/BENCHMARKS.md)

### [PulseDB](https://github.com/TahaKlai/PulseDB) · Go, TCP, in-memory storage

What happens if a write evicts a key and the server restarts? PulseDB records the eviction and replacement together in its append-only log. The console shows which keys leave the cache, and a restart experiment checks what comes back.

[Run the recovery demo](https://github.com/TahaKlai/PulseDB/blob/main/LEARNING.md) · [Explore the benchmarks](https://github.com/TahaKlai/PulseDB/blob/main/BENCHMARKS.md)

## More selected work

### [FerrumHTTP](https://github.com/TahaKlai/FerrumHTTP) · Rust, TCP, HTTP/1.1

I built a loopback HTTP server from TCP sockets using Rust’s standard library. A bounded queue hands connections to a fixed thread pool. Each worker parses requests incrementally and keeps unread bytes for the next request. The embedded HTML, CSS and JavaScript console shows live counters and lets you inspect GET, HEAD and POST responses. I used flate2 for gzip compression.

Across 2,400 verified local requests, moving from one worker to four raised median throughput with connection reuse from 4,220 to 5,248 requests/s. With fresh connections it fell from 2,389 to 2,175 requests/s. These short Windows trials measure client and server together. The server supports a subset of HTTP/1.1 and excludes TLS and chunked request bodies.

[Download v0.1.0](https://github.com/TahaKlai/FerrumHTTP/releases/tag/v0.1.0) · [Reproduce the benchmarks](https://github.com/TahaKlai/FerrumHTTP/blob/v0.1.0/BENCHMARKS.md) · [Trace a request](https://github.com/TahaKlai/FerrumHTTP/blob/v0.1.0/LEARNING_GUIDE.md)

[![FerrumHTTP browser console showing a live health request](https://raw.githubusercontent.com/TahaKlai/FerrumHTTP/v0.1.0/console.png)](https://github.com/TahaKlai/FerrumHTTP)

### [NovaShell](https://github.com/TahaKlai/NovaShell) · C17, Linux, POSIX

I built a Unix shell to explore how processes share pipes and how the terminal routes Ctrl+C to a foreground job. The learning guide traces a command from quoted arguments to file descriptors, and the tests exercise job control in a pseudo-terminal.

[Download v0.1.0](https://github.com/TahaKlai/NovaShell/releases/tag/v0.1.0) · [Read the learning guide](https://github.com/TahaKlai/NovaShell/blob/main/LEARNING_GUIDE.md) · [See the terminal demo](https://github.com/TahaKlai/NovaShell#terminal-demo)

### [CodeAtlas](https://github.com/TahaKlai/CodeAtlas) · Rust, Tree-sitter, React, TypeScript

I built a local architecture explorer for Java and TypeScript. It links dependencies to source lines, finds cycles and traces potential change impact. The browser simulator lets you remove an edge and see which components remain reachable without editing the repository.

On a synthetic 5,000-file Java project, my parallel scanner achieved a 3.03× median speedup over the sequential baseline. I also measured where incremental parsing helped and where it cost more than a fresh scan.

[Download v0.1.0](https://github.com/TahaKlai/CodeAtlas/releases/tag/v0.1.0) · [View the explorer](https://github.com/TahaKlai/CodeAtlas/blob/main/docs/screens/explorer.png) · [Reproduce the experiments](https://github.com/TahaKlai/CodeAtlas/blob/main/BENCHMARKS.md)

### [ClusterFlow](https://github.com/TahaKlai/ClusterFlow) · Go, gRPC, React, TypeScript

A distributed computing platform built with Go, gRPC, React and TypeScript, featuring fault-tolerant execution, adaptive scheduling, real-time monitoring and reproducible performance experiments.

I built an interactive distributed fractal renderer that lets you interrupt a worker and watch automatic recovery. The platform supports six computational workloads. I evaluated five scheduling policies across 22,920 timed jobs on a single host and published the raw measurements.

[Download v0.1.0](https://github.com/TahaKlai/ClusterFlow/releases/tag/v0.1.0) · [Watch the demo](https://github.com/TahaKlai/ClusterFlow/releases/download/v0.1.0/ClusterFlow.mp4) · [Reproduce the benchmarks](https://github.com/TahaKlai/ClusterFlow/blob/main/BENCHMARKS.md)

### [NeuroVision](https://github.com/TahaKlai/NeuroVision) · Python, PyTorch, Flask

I built an interactive lab for exploring how a convolutional network reads handwritten digits. On the same 360 held-out images, the CNN classified 353 correctly and logistic regression classified 344. The lab lets you inspect the seven CNN errors, compare class scores and adjust a Grad-CAM overlay.

[View the experiment and reproduction steps](https://github.com/TahaKlai/NeuroVision#digit-experiment)

### [RustSeek](https://github.com/TahaKlai/rustseek) · Rust, Axum, Tokio

A search engine for local documents with an explainable ranking system. I implemented the inverted index and word-frequency scoring in Rust. The browser interface also supports in-tab folder search and a separate internet mode.

**Try it** · Clone the [repository](https://github.com/TahaKlai/rustseek) and run this from the project root.

```sh
cargo run -- search examples/corpus "rust ownership" --explain
```

### Vita Digital CRM · Java 17, Spring Boot, Angular, MySQL

For my software engineering graduation project, I built a CRM for a language training centre. Administrators can review a proposed timetable before publishing it. Students can see their progress and the reasons behind course suggestions.

I separated the rules that rank courses from the local Ollama assistant that answers questions about aggregate indicators. That lets the two features be tested independently.

## What I'm exploring

How do we measure whether a change to a search algorithm actually improves the results? My next RustSeek experiment compares term frequency with BM25 on the same set of queries.
