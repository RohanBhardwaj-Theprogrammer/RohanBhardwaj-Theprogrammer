<p align="center">
  <img src="docs/assets/profile-banner.svg" width="100%" alt="Rohan Bhardwaj — Software Engineer working on backend systems, language runtimes, and developer tooling">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rohan-bhardwaj-a-t"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://rohanbhardwaj-theprogrammer.github.io/RohanBhardwaj-Theprogrammer/assets/contact.html"><img src="https://img.shields.io/badge/Contact-1F6FEB?style=for-the-badge&logo=gmail&logoColor=white" alt="Contact"></a>
  <a href="https://github.com/RohanBhardwaj-Theprogrammer?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

---

I'm a Computer Science and Engineering graduate interested in the mechanisms behind software: how source code becomes executable behavior, how developer tools manage native builds, how network protocols become application interfaces, and how threads communicate safely.

I explore these questions through working implementations in C++, Rust, Go and TypeScript, with an emphasis on clear interfaces, practical testing and understanding engineering trade-offs.

> **Currently developing:** [Voxa-CC](https://github.com/gyx-language-collection/voxa-ast-v-cc) — an experimental programming language and interpreter.<br>
> **Also building:** [ion](https://github.com/RohanBhardwaj-Theprogrammer/ion) — a native build tool for C/C++.

**Open to software engineering opportunities** in backend, systems, language tooling and developer infrastructure. Based in Greater Noida, India.

## 🚀 Selected engineering work

### 01 · [Voxa-CC — Programming language & AST interpreter](https://github.com/gyx-language-collection/voxa-ast-v-cc)

![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Language runtime](https://img.shields.io/badge/Language-runtime-6f42c1?style=flat-square)
![WebAssembly](https://img.shields.io/badge/WebAssembly-EF7B4D?style=flat-square&logo=webassembly&logoColor=white)
![Pre-alpha](https://img.shields.io/badge/Status-pre--alpha-f0ad4e?style=flat-square)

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

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CLI](https://img.shields.io/badge/CLI-334155?style=flat-square)
![Build tooling](https://img.shields.io/badge/Build-tooling-1F6FEB?style=flat-square)

A Cargo-inspired build tool aimed at simplifying native development workflows across Windows and Linux.

- **Build lifecycle:** project initialization, compilation, execution, syntax checks and artifact cleanup through a unified CLI.
- **Configuration:** project-local settings, compiler integration and build profiles.
- **Design direction:** incremental builds, file watching and dependency management are part of the evolving project design, rather than guarantees of the current release.

The motivation is to reduce repetitive build setup while retaining control over native compiler workflows.

### 03 · [HTTP/1.1 server — From raw TCP](https://github.com/RohanBhardwaj-Theprogrammer/ubiquitous-octo-train)

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-475569?style=flat-square)
![HTTP](https://img.shields.io/badge/HTTP-1F6FEB?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-334155?style=flat-square)

A minimal HTTP server implemented with the Rust standard library, without a web framework or external runtime dependencies.

- Parses incoming request lines, headers and bodies into request structures.
- Provides closure-based GET/POST routing and static file responses with MIME detection.
- Includes integration tests for routing, request payloads, response headers, static assets and missing routes.

This is a deliberately small, single-threaded learning implementation, not a production HTTP server.

### 04 · [Cpp-Channels — Inter-thread communication](https://github.com/RohanBhardwaj-Theprogrammer/Cpp-Channels)

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Concurrency](https://img.shields.io/badge/Concurrency-6f42c1?style=flat-square)
![Synchronization](https://img.shields.io/badge/Synchronization-334155?style=flat-square)

A reusable typed message-passing abstraction inspired by channels in Go and Rust. The library separates transmitting and receiving interfaces and encapsulates mutex and condition-variable synchronization behind message APIs.

The project explores producer–consumer communication, message ownership and channel shutdown behavior. The accompanying test harness covers delivery across producer threads and channel lifecycle cases.

### 05 · [DeepResearch — Local-model research pipeline](https://github.com/RohanBhardwaj-Theprogrammer/Deep-Research-Agent)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![LM Studio](https://img.shields.io/badge/LM-Studio-7c3aed?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

A backend application that decomposes questions, retrieves web sources, summarizes documents using a locally hosted language model and synthesizes research reports with citation markers.

The application exposes an HTTP API for research runs and stores their documents and reports in MongoDB. Model inference can run locally; web retrieval still requires network access.

<details>
<summary><strong>More projects — full-stack applications & experimentation</strong></summary>

- [Unified College Application](https://github.com/RohanBhardwaj-Theprogrammer/Unified-College-app) — academic management workflows, including attendance, timetables and resources, using Node.js, Express and MongoDB.
- [BBNS — Blockchain Product Authentication](https://github.com/RohanBhardwaj-Theprogrammer/BBNS) — product provenance exploration with Ethereum smart contracts and a React interface.

[Browse all repositories](https://github.com/RohanBhardwaj-Theprogrammer?tab=repositories)

</details>

## 🛠️ Technical focus

<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Playwright-45BA4B?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
</p>

**Programming languages:** `C++` · `Rust` · `Go` · `C` · `TypeScript` · `JavaScript` · `SQL`

**Backend & systems:** `Node.js` · `Express` · `REST APIs` · `TCP/IP` · `HTTP` · `Concurrency` · `Linux`

**Data & tooling:** `MongoDB` · `MySQL` · `SQLite` · `Git` · `Docker` · `GitHub Actions` · `Playwright`

<details>
<summary><strong>Additional technologies and CS foundations</strong></summary>

Java, Python, HTML, CSS, AWS fundamentals, operating systems, computer networks, data structures and algorithms, object-oriented programming, databases and system design.

</details>

## 📈 GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=RohanBhardwaj-Theprogrammer&show_icons=true&theme=tokyonight&hide_border=true" width="48%" alt="GitHub statistics">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=RohanBhardwaj-Theprogrammer&theme=tokyonight&hide_border=true" width="48%" alt="GitHub contribution streak">
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RohanBhardwaj-Theprogrammer&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Most used programming languages">
</p>
<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=RohanBhardwaj-Theprogrammer&theme=tokyonight&no-frame=true&row=1&column=7" alt="GitHub trophies">
</p>
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=RohanBhardwaj-Theprogrammer&theme=tokyo-night&hide_border=true" alt="GitHub activity graph">
</p>

## 🎓 Education & credentials

**B.Tech — Computer Science & Engineering**<br>
GL Bajaj Institute of Technology and Management, Greater Noida · 2022–2026

- AWS Academy Graduate — Cloud Foundations and Machine Learning Foundations.
- IBM SkillsBuild — Agile Explorer.

<details>
<summary><strong>🏆 Achievements & community involvement</strong></summary>

- Amazon ML Challenge — Top 50 among 10,000+ participants.
- Gamtradathon — Winner, Unique Game Idea.
- FundQuest — Hackathon finalist.
- Organized developer meetups and technical workshops, including Rust for systems programming.

</details>

## 🤝 Let's connect

I'm interested in teams working on backend systems, programming languages, developer platforms and infrastructure. If you're building in these areas, I'd be glad to discuss the work, implementation details or engineering opportunities.

<p align="center">
  <a href="https://www.linkedin.com/in/rohan-bhardwaj-a-t">LinkedIn</a> ·
  <a href="https://rohanbhardwaj-theprogrammer.github.io/RohanBhardwaj-Theprogrammer/assets/contact.html">Contact page</a> ·
  <a href="https://github.com/RohanBhardwaj-Theprogrammer?tab=repositories">All repositories</a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F6FEB,50:161B22,100:0D1117&height=100&section=footer" width="100%" alt="">
</p>
