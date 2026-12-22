# Taha Klai

Software engineer focused on software architecture, search and backend development.

I build tools that help people understand a decision, from why a document ranks first to why a course fits a student's schedule.

## Selected work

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
