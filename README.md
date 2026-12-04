# Galculus

Galculus is an experimental C++17 framework for agents that exchange messages in one process or over TCP. The demos show local event handling, remote LLM requests, and how a model reply can trigger an approved tool. They run with a mock model and need no API key or model weights.

```mermaid
flowchart TD
    App["Application"] -->|Local event| Agent["Agent runtime"]
    App -->|LLM request over TCP| Server["Mock LLM server"]
    Server -->|Reply over TCP| App
    App -->|Proposed tool| Tools["Tool registry and policy"]
    Tools -->|Allowed| Handler["Local tool handler"]

    classDef local fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef remote fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef tool fill:#dcfce7,stroke:#15803d,color:#052e16
    class App,Agent local
    class Server remote
    class Tools,Handler tool
```

## Build

Use CMake 3.20+ and a C++17 compiler.

```sh
cmake -S . -B build
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
```

## Try the demos

Executables are in `build/examples/<folder>/`. Visual Studio Debug builds add a `Debug/` subdirectory. Windows executables end in `.exe`.

| Folder | Run |
| --- | --- |
| [`hello_agent`](examples/hello_agent) | `galculus_hello_agent` sends an event to a local logger. |
| [`tcp_nodes`](examples/tcp_nodes) | Start `galculus_tcp_server`, then run `galculus_tcp_client` for a message round trip. |
| [`llm_nodes`](examples/llm_nodes) | Start `galculus_llm_server`, then run `galculus_llm_client` for a mock model reply. |
| [`tool_agent_demo`](examples/tool_agent_demo) | Start `galculus_llm_server`, then run `galculus_tool_agent_client` to see the reply trigger a tool. |

Run servers and clients in separate terminals. Each server exits after one exchange.

[Apache License 2.0](LICENSE)
