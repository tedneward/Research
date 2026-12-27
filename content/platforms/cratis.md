title=Cratis
tags=platform, build, clr, ecmascript, python, jvm
summary=Open-source (MIT) tools for building event-sourced and CQRS applications — free to use, from the event store to the UI.
~~~~~~

[Website](https://www.cratis.io/) | [Source](https://github.com/Cratis)

## [The ecosystem](https://github.com/Cratis#the-ecosystem)

### [Chronicle and its clients](https://github.com/Cratis#chronicle-and-its-clients)

| Project | What it is |
| --- | --- |
| [Chronicle](https://github.com/Cratis/Chronicle) | Event-sourcing database and runtime — Orleans-based .NET kernel, pluggable storage (MongoDB default; PostgreSQL, SQL Server, SQLite, in-memory), and language-agnostic gRPC contracts. [Docs](https://www.cratis.io/chronicle/) |
| [.NET SDK](https://github.com/Cratis/Chronicle) | The first-class client, shipped with Chronicle itself. |
| [TypeScript](https://github.com/Cratis/Chronicle.TypeScript) | Event sourcing for TypeScript and Node.js — the idiomatic client for Chronicle. |
| [Kotlin/Java](https://github.com/Cratis/Chronicle.Kotlin) | Event sourcing for Kotlin and Java (JVM), with a Spring Boot starter and a testing library. |
| [Elixir](https://github.com/Cratis/Chronicle.Elixir) | Event sourcing for Elixir, with transactions, optimistic concurrency, and webhooks. |
| [Python](https://github.com/Cratis/Chronicle.Python) | Async-first Python client — events as dataclasses, reducers, projections, and reactors. Installs from GitHub; not on PyPI yet. |
| [MCP server](https://github.com/Cratis/Chronicle.Mcp) | Connects AI agents to a running Chronicle — works regardless of client language. |

### [Application layer](https://github.com/Cratis#application-layer)

| Project | What it is |
| --- | --- |
| [Arc for .NET](https://github.com/Cratis/Arc) | Opinionated CQRS framework for ASP.NET Core — commands, queries, validation, authorization, and TypeScript proxy generation. Works without event sourcing; Chronicle integration is optional. [Docs](https://www.cratis.io/arc/) |
| [Arc for TypeScript](https://github.com/Cratis/Arc.TypeScript) | Server core with Express, Fastify and Hono adapters, a source-based client generator, and Chronicle integration. Stable 1.0.0, published to npm, with bounded parity with Arc on .NET. |
| [Arc for Kotlin/Java (JVM)](https://github.com/Cratis/Arc.Kotlin) | The JVM implementation for Spring Boot — compile-time model-bound commands and queries, generated TypeScript clients, OpenAPI, and in-process test support. Published to Maven Central, with parity tracked row by row. |
| [Arc for Go](https://github.com/Cratis/Arc.Go) | Arc's application-building approach for Go. Experimental v0 — APIs may change between minor releases. |
| [Arc for Python](https://github.com/Cratis/Arc.Python) | Python implementation of the Arc contract, with generated TypeScript clients. Installs from GitHub; not on PyPI yet. |
| [Arc for Elixir](https://github.com/Cratis/Arc.Elixir) | For Phoenix and Plug on Chronicle — model-bound commands and queries, validation, authorization, observable queries, and opt-in TypeScript proxies. Source preview — the API may still change. |
| [Components](https://github.com/Cratis/Components) | React components for CQRS and event-sourced applications built with Arc — command dialogs, typed forms, and query-backed data tables. [Docs](https://www.cratis.io/components/) |

### [Inspection and diagnosis](https://github.com/Cratis#inspection-and-diagnosis)

| Project | What it is |
| --- | --- |
| [CLI](https://github.com/Cratis/cli) | Terminal workflows for inspecting and diagnosing Chronicle — events, observers, projections, read models, and failed partitions. [Docs](https://www.cratis.io/cli/) |
| Workbench | The web-based inspection surface for Chronicle event stores, shipped with Chronicle. |
| [Narrator](https://github.com/Cratis/Narrator) | Browse Chronicle event stores from VS Code. |
| [Lens](https://github.com/Cratis/Lens) | Browser extension for Arc apps — switch tenant and identity, execute commands and queries. |

### [Model-first layer](https://github.com/Cratis#model-first-layer)

| Project | What it is |
| --- | --- |
| Studio | Collaborative environment for designing, visualizing, and editing Screenplay event models. |
| [Screenplay](https://github.com/Cratis/Screenplay) | A model-first language for event-sourced, CQRS systems — commands, events, projections. |
| [Stage](https://github.com/Cratis/Stage) | Renders Screenplay models into reviewable Arc + Chronicle applications. |
| [Scene](https://github.com/Cratis/Scene) | Describing a user interface without describing a platform — the UI model of the model-first layer. |
| [Prologue](https://github.com/Cratis/Prologue) | Captures existing system behavior (SQL Server CDC, Postgres logical replication, HTTP, OTLP) into event models. |

### [Supporting projects](https://github.com/Cratis#supporting-projects)

| Project | What it is |
| --- | --- |
| [Fundamentals](https://github.com/Cratis/Fundamentals) | The shared building blocks beneath the Cratis stack — concepts, serialization, dependency injection, and type discovery for .NET and TypeScript. |
| [Specifications](https://github.com/Cratis/Specifications) | Specification by Example (BDD) for .NET — Given/When/Then specs with xUnit and NUnit. |
| [Synopsis](https://github.com/Cratis/Synopsis) | Turns your specs into living documentation — browsable HTML from .NET, JS/TS, and Gherkin test suites. |
| [AI](https://github.com/Cratis/AI) | Free, MIT-licensed AI skills, rules, and agent guidance for building with the Cratis ecosystem (preview). |
| Ensemble | Deterministic expert workflows for AI agents building with the Cratis stack — pre-release, coming soon. |
| [Samples](https://github.com/Cratis/Samples) | Runnable event sourcing and CQRS samples for the whole stack. |