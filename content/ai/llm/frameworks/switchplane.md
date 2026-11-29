title=Switchplane
tags=ai, llm, framework
summary=Local runtime and control plane for operable LangGraph applications.
~~~~~~

[Website](https://salesforce-misc.github.io/switchplane/) | [Source](https://github.com/salesforce-misc/switchplane)

Deterministic control over agent execution. The graph defines operational boundaries. LLMs operate within them.

LangGraph provides the graph primitives. Switchplane makes them operational: process isolation, bidirectional IPC, lifecycle management, and a real control plane.

For teams building long-running ops automation, internal tooling, and infrastructure agents that need to run locally without cloud dependencies.

Most agent frameworks push you toward cloud infrastructure before you've written your first task. Switchplane runs as a local daemon on your machine. Unix sockets for IPC. SQLite for persistence. No external dependencies, no API gateway, no deployment pipeline to get started.

For teams doing ops automation, working with sensitive infrastructure, or building internal tooling that can't phone home, this isn't a nice-to-have. It's the whole point.

