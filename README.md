# Taha Klai

**Software engineer · Backend systems, developer tools and applied machine learning**

I build software that shows how it works. You can interrupt a worker in ClusterFlow, step through a recursive call in AtlasLang or inspect a misclassified digit in NeuroVision.

[Distributed systems](#distributed-systems-and-networking) · [Databases](#database-engines) · [Developer tools](#developer-tools-and-languages) · [Machine learning and search](#machine-learning-and-search) · [Applications](#applications)

## Distributed systems and networking

| **[ClusterFlow](https://github.com/TahaKlai/ClusterFlow)** · Go · gRPC · React | **[FerrumHTTP](https://github.com/TahaKlai/FerrumHTTP)** · Rust · TCP |
| --- | --- |
| [![Distributed Mandelbrot renderer](https://raw.githubusercontent.com/TahaKlai/ClusterFlow/main/docs/images/mandelbrot.jpg)](https://github.com/TahaKlai/ClusterFlow/blob/main/docs/images/mandelbrot.jpg) | [![HTTP console](https://raw.githubusercontent.com/TahaKlai/FerrumHTTP/main/console.png)](https://github.com/TahaKlai/FerrumHTTP/blob/main/console.png) |
| Interrupt a worker mid-render and watch another worker finish its assignment. I compared five scheduling policies across 22,920 timed jobs on one host. | Follow an HTTP request from socket to worker thread. In 2,400 local requests, four workers improved median throughput with connection reuse but slowed fresh connections. |
| [Watch demo](https://github.com/TahaKlai/ClusterFlow/releases/download/v0.1.0/ClusterFlow.mp4) · [Benchmarks](https://github.com/TahaKlai/ClusterFlow/blob/main/BENCHMARKS.md) · [Download](https://github.com/TahaKlai/ClusterFlow/releases/tag/v0.1.0) | [Trace a request](https://github.com/TahaKlai/FerrumHTTP/blob/main/LEARNING_GUIDE.md) · [Benchmarks](https://github.com/TahaKlai/FerrumHTTP/blob/main/BENCHMARKS.md) · [Download](https://github.com/TahaKlai/FerrumHTTP/releases/tag/v0.1.0) |

## Database engines

| **[MiniDB](https://github.com/TahaKlai/MiniDB)** · C++20 · Linux | **[PulseDB](https://github.com/TahaKlai/PulseDB)** · Go · RESP2 |
| --- | --- |
| [![Query plans](https://raw.githubusercontent.com/TahaKlai/MiniDB/main/desktop.png)](https://github.com/TahaKlai/MiniDB/blob/main/desktop.png) | [![Cache eviction lab](https://raw.githubusercontent.com/TahaKlai/PulseDB/main/docs/desktop.png)](https://github.com/TahaKlai/PulseDB/blob/main/docs/desktop.png) |
| In the 10,000-order demo, the B+ tree found the same eight rows as a full scan with **2 logical page visits instead of 189**. | Watch a write evict a key. PulseDB logs the eviction and replacement together so a restart can replay both changes. |
| [Storage guide](https://github.com/TahaKlai/MiniDB/blob/main/GUIDE.md) · [Benchmarks](https://github.com/TahaKlai/MiniDB/blob/main/BENCHMARKS.md) · [Download](https://github.com/TahaKlai/MiniDB/releases/tag/v0.1.0) | [Walkthrough](https://github.com/TahaKlai/PulseDB/blob/main/LEARNING.md) · [Benchmarks](https://github.com/TahaKlai/PulseDB/blob/main/BENCHMARKS.md) · [LRU vs LFU](https://github.com/TahaKlai/PulseDB/blob/main/EXPERIMENTS.md) |

## Developer tools and languages

| **[CodeAtlas](https://github.com/TahaKlai/CodeAtlas)** · Rust · Tree-sitter · React | **[AtlasLang](https://github.com/TahaKlai/AtlasLang)** · OCaml · Bytecode VM |
| --- | --- |
| [![Dependency explorer](https://raw.githubusercontent.com/TahaKlai/CodeAtlas/main/docs/screens/explorer.png)](https://github.com/TahaKlai/CodeAtlas/blob/main/docs/screens/explorer.png) | [![Call stack](https://raw.githubusercontent.com/TahaKlai/AtlasLang/main/docs/desktop.png)](https://github.com/TahaKlai/AtlasLang/blob/main/docs/desktop.png) |
| Remove a dependency in a simulation and see whether a cycle disappears. On a synthetic 5,000-file Java project, parallel scanning delivered a **3.03× median speedup**. | Step through a recursive function and watch each return value move up the stack. I compare the bytecode VM with a tree evaluator to catch execution errors. |
| [Impact view](https://github.com/TahaKlai/CodeAtlas/blob/main/docs/screens/impact.png) · [Benchmarks](https://github.com/TahaKlai/CodeAtlas/blob/main/BENCHMARKS.md) · [Download](https://github.com/TahaKlai/CodeAtlas/releases/tag/v0.1.0) | [Language](https://github.com/TahaKlai/AtlasLang/blob/main/LANGUAGE.md) · [Walkthrough](https://github.com/TahaKlai/AtlasLang/blob/main/LEARNING.md) · [Benchmarks](https://github.com/TahaKlai/AtlasLang/blob/main/BENCHMARKS.md) |

### [NovaShell](https://github.com/TahaKlai/NovaShell) · C17, Linux, POSIX

I built a Unix shell to explore how processes share pipes and how the terminal routes Ctrl+C to a foreground job. The learning guide traces a command from quoted arguments to file descriptors, and the tests exercise job control in a pseudo-terminal.

[Download v0.1.0](https://github.com/TahaKlai/NovaShell/releases/tag/v0.1.0) · [Read the learning guide](https://github.com/TahaKlai/NovaShell/blob/main/LEARNING_GUIDE.md) · [See the terminal demo](https://github.com/TahaKlai/NovaShell#terminal-demo)

## Machine learning and search

### [NeuroVision](https://github.com/TahaKlai/NeuroVision) · Python · PyTorch · Flask

[![NeuroVision error analysis](https://raw.githubusercontent.com/TahaKlai/NeuroVision/main/mistake.png)](https://github.com/TahaKlai/NeuroVision)

On 360 held-out handwritten digits, my CNN classified **353** correctly and logistic regression classified **344**. Explore the seven CNN mistakes, compare class scores and adjust a Grad-CAM overlay.

[Reproduce the experiment](https://github.com/TahaKlai/NeuroVision#digit-experiment) · [Image classification](https://github.com/TahaKlai/NeuroVision/blob/main/classification.png)

### [RustSeek](https://github.com/TahaKlai/rustseek) · Rust · Axum · Tokio

Search English and French documents with an inverted index. In the bundled example, the first result contains “rust” once and “ownership” twice. The CLI shows how those matches add up to a score of three.

**Try it** · Clone the [repository](https://github.com/TahaKlai/rustseek) and run this from the project root.

```sh
cargo run -- search examples/corpus "rust ownership" --explain
```

## Applications

### Vita Digital CRM · Graduation project · Java 17 · Spring Boot · Angular

During my internship at Vita Digital, I developed a CRM for Vita Formation, a language centre in Ariana. Administrators can review and adjust a proposed timetable before publishing it. Students receive notifications, track attendance and see why a course fits their goals.

I kept the course ranking rules separate from the local Ollama assistant, which answers administrators’ questions using aggregate indicators.

| Project | What you can explore | Technologies |
| --- | --- | --- |
| [Construction Management](https://github.com/TahaKlai/ConstructionManagment) | Track project tasks, worked hours, supplier invoices and budget lines across a web client and API. | Angular · Spring Boot |
| [Vortex](https://github.com/TahaKlai/Vortex) | Follow donation requests, centre reservations and stock management through the [web controllers](https://github.com/TahaKlai/Vortex/tree/main/src/Controller). | PHP · Symfony |
| [Hémotransfert](https://github.com/TahaKlai/pi-hemotrasfert) | Explore desktop forms for managing volunteer and company profiles, from JavaFX screens to database operations. | Java · JavaFX · JDBC |
