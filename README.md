<p align="center">
  <img src="docs/assets/profile-banner.svg" width="100%" alt="Rohan Bhardwaj — Software Engineer working on backend systems, language runtimes, and developer tooling">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rohan-bhardwaj-a-t">LinkedIn</a> ·
  <a href="https://rohanbhardwaj-theprogrammer.github.io/RohanBhardwaj-Theprogrammer/assets/contact.html">Contact</a> ·
  <a href="https://github.com/RohanBhardwaj-Theprogrammer?tab=repositories">Repositories</a>
</p>

---

## About

I'm a Computer Science and Engineering graduate interested in the mechanisms behind software: how source code becomes executable behavior, how developer tools manage native builds, how network protocols become application interfaces, and how threads communicate safely.

I explore these questions through working implementations in C++, Rust, Go and TypeScript, with an emphasis on clear interfaces, practical testing and understanding engineering trade-offs.

> **Currently developing:** [Voxa-CC](https://github.com/gyx-language-collection/voxa-ast-v-cc) — an experimental programming language and interpreter.<br>
> **Also building:** [ion](https://github.com/RohanBhardwaj-Theprogrammer/ion) — a native build tool for C/C++.

**Open to software engineering opportunities** in backend, systems, language tooling and developer infrastructure. Based in Greater Noida, India.

## Selected engineering work

### 01 · [Voxa-CC — Programming language & AST interpreter](https://github.com/gyx-language-collection/voxa-ast-v-cc)

`C++23` · `Language design` · `Runtime` · `WebAssembly` · **Active development · Pre-alpha**

Voxa is an experimental, dynamically typed language inspired by Lox and JavaScript. I'm developing its execution model through a hand-written interpreter that evaluates an abstract syntax tree rather than generating native machine code.

```text
Source → Tokens → AST
                  ↓
             Interpreter → Runtime
```

- **Language frontend:** scanning, recursive-descent parsing and typed AST nodes.
- **Runtime:** dynamic values, nested lexical environments, conversions and expression evaluation.
- **Language semantics:** closures, classes, inheritance, destructuring, pattern matching, exceptions, generators and async/await.
- **Execution tooling:** interactive REPL, native functions and an Emscripten build profile with a browser-facing API for isolated interpreter environments.

Current development also explores operator overloading for objects and classes. The language is experimental; its semantics and interfaces may evolve.

### 02 · [ion — Native C/C++ build system](https://github.com/RohanBhardwaj-Theprogrammer/ion)

`Rust` · `C/C++` · `CLI` · `Build tooling`

A Cargo-inspired build tool aimed at simplifying native development workflows across Windows and Linux.

- **Build lifecycle:** project initialization, compilation, execution, syntax checks and artifact cleanup through a unified CLI.
- **Configuration:** project-local settings, compiler integration and build profiles.
- **Design direction:** incremental builds, file watching and dependency management are part of the evolving project design, rather than guarantees of the current release.

The motivation is to reduce repetitive build setup while retaining control over native compiler workflows.

### 03 · [HTTP/1.1 server — From raw TCP](https://github.com/RohanBhardwaj-Theprogrammer/ubiquitous-octo-train)

`Rust` · `TCP/IP` · `HTTP` · `Backend`

A minimal HTTP server implemented with the Rust standard library, without a web framework or external runtime dependencies.

- Parses incoming request lines, headers and bodies into request structures.
- Provides closure-based GET/POST routing and static file responses with MIME detection.
- Includes integration tests for routing, request payloads, response headers, static assets and missing routes.

This is a deliberately small, single-threaded learning implementation, not a production HTTP server.

### 04 · [Cpp-Channels — Inter-thread communication](https://github.com/RohanBhardwaj-Theprogrammer/Cpp-Channels)

`C++20` · `Concurrency` · `Synchronization`

A reusable typed message-passing abstraction inspired by channels in Go and Rust. The library separates transmitting and receiving interfaces and encapsulates mutex and condition-variable synchronization behind message APIs.

The project explores producer–consumer communication, message ownership and channel shutdown behavior. The accompanying test harness covers delivery across producer threads and channel lifecycle cases.

### 05 · [DeepResearch — Local-model research pipeline](https://github.com/RohanBhardwaj-Theprogrammer/Deep-Research-Agent)

`Node.js` · `Express` · `LM Studio` · `MongoDB`

A backend application that decomposes questions, retrieves web sources, summarizes documents using a locally hosted language model and synthesizes research reports with citation markers.

The application exposes an HTTP API for research runs and stores their documents and reports in MongoDB. Model inference can run locally; web retrieval still requires network access.

<details>
<summary><strong>More projects — full-stack applications & experimentation</strong></summary>

- [Unified College Application](https://github.com/RohanBhardwaj-Theprogrammer/Unified-College-app) — academic management workflows, including attendance, timetables and resources, using Node.js, Express and MongoDB.
- [BBNS — Blockchain Product Authentication](https://github.com/RohanBhardwaj-Theprogrammer/BBNS) — product provenance exploration with Ethereum smart contracts and a React interface.

[Browse all repositories](https://github.com/RohanBhardwaj-Theprogrammer?tab=repositories)

</details>

## Technical focus

**Programming languages:** `C++` · `Rust` · `Go` · `C` · `TypeScript` · `JavaScript` · `SQL`

**Backend & systems:** `Node.js` · `Express` · `REST APIs` · `TCP/IP` · `HTTP` · `Concurrency` · `Linux`

**Data & tooling:** `MongoDB` · `MySQL` · `SQLite` · `Git` · `Docker` · `GitHub Actions` · `Playwright`

<details>
<summary><strong>Additional technologies and CS foundations</strong></summary>

Java, Python, HTML, CSS, AWS fundamentals, operating systems, computer networks, data structures and algorithms, object-oriented programming, databases and system design.

</details>

## Education & Technical Training

**Bachelor of Technology — Computer Science & Engineering**<br>
GL Bajaj Institute of Technology and Management<br>
Greater Noida, India | 2022–2026

### Networking & Security

Completed Cisco Networking Academy coursework:

- CCNA: Introduction to Networks
- CCNA: Switching, Routing, and Wireless Essentials
- CCNA: Enterprise Networking, Security, and Automation
- Introduction to Cybersecurity

### Cloud Computing

- AWS Academy Graduate — Cloud Foundations

<details>
<summary>Additional training and credentials</summary>

- AWS Academy Graduate — Machine Learning Foundations
- Cisco — Python Essentials 1
- Cisco — Python Essentials 2
- IBM SkillsBuild — Agile Explorer

</details>

[View digital credentials on Credly](https://www.credly.com/users/rohan-bhardwaj.dbe32a77)

<details>
<summary><strong>Achievements & community involvement</strong></summary>

- Amazon ML Challenge — Top 50 among 10,000+ participants.
- Gamtradathon — Winner, Unique Game Idea.
- FundQuest — Hackathon finalist.
- Organized developer meetups and technical workshops, including Rust for systems programming.

</details>

## Let's connect

I'm interested in teams working on backend systems, programming languages, developer platforms and infrastructure. If you're building in these areas, I'd be glad to discuss the work, implementation details or engineering opportunities. You can reach me on [LinkedIn](https://www.linkedin.com/in/rohan-bhardwaj-a-t) or through my [contact page](https://rohanbhardwaj-theprogrammer.github.io/RohanBhardwaj-Theprogrammer/assets/contact.html).
