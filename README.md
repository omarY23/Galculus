# Galculus

Galculus is an experimental C++17 framework for distributed agents. It can dispatch events in one process, exchange messages over TCP, and call an LLM on another node. The examples run on a desktop and use a mock model, so they need no weights or API key.

## Build and run

Use CMake 3.20+ and a C++17 compiler.

```sh
cmake -S . -B build
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
```

With Visual Studio, find the executables in `build/examples/<folder>/Debug/`. With Ninja or Make, look in `build/examples/<folder>/`. Windows executables end in `.exe`.

| Example folder | What to run |
| --- | --- |
| [`hello_agent`](examples/hello_agent) | `galculus_hello_agent` dispatches a text event to a local logger. |
| [`tcp_nodes`](examples/tcp_nodes) | Run `galculus_tcp_server`, then `galculus_tcp_client` in another terminal. They exchange a message and reply on port 39100. |
| [`llm_nodes`](examples/llm_nodes) | Run `galculus_llm_server`, then `galculus_llm_client` or [`galculus_remote_llm_client`](examples/remote_llm_client). The server returns a canned response on port 39200. |
| [`tool_agent_demo`](examples/tool_agent_demo) | Start `galculus_llm_server`, then run `galculus_tool_agent_client` to see a model response become a local tool call. |

Example binaries are under `build/examples/<example>/`. Visual Studio Debug builds add a `Debug/` subdirectory. Windows binaries have an `.exe` suffix.

Each server handles one exchange. Restart it before running another client.

## Message flow

[Core](core) wraps an event in a message addressed to an agent. The local runtime reads from an in-memory queue and calls the target's `on_message()` handler. Across TCP, the binary message is wrapped in a frame with a length and checksum, then decoded by the receiver.

```mermaid
flowchart LR
    Event["Addressed message"] --> Queue["In-memory queue"]
    Queue --> Runtime["Runtime dispatches to target agent"]
    Event --> Encode["Encode and frame"]
    Encode --> TCP["TCP"]
    TCP --> Decode["Decode message at peer"]
```

## From prompt to tool

In the tool demo, the [memory wrapper](llm_memory) reserves estimated memory for the request. The [scheduler](llm_scheduled) checks the token budget and can reduce the completion limit or return a fallback. [RemoteLLM](llm_remote) uses the [LLM codec](llm_bridge) to exchange `LLM_REQUEST` and `LLM_RESPONSE` messages over framed TCP.

The [tool registry](tools) executes a proposal only if the handler is registered and the policy allows it. The demo's handlers print to the console.

```mermaid
flowchart LR
    Prompt["Prompt"] --> Memory["Memory check"]
    Memory --> Budget["Token budget"]
    Budget --> Remote["RemoteLLM calls MockLLM over TCP"]
    Remote --> Parse["Parse proposed tool"]
    Budget -->|Fallback| Parse
    Parse --> Policy{"Registered and allowed?"}
    Policy -->|Yes| Handler["Run local handler"]
    Policy -->|No| Error["Return tool error"]
```

[Apache License 2.0](LICENSE)
