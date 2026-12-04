# Galculus

Galculus is an experimental C++17 framework for moving messages between agents and calling a language model across a network. You can dispatch a message in one process, send the same message type over TCP, or make a remote model call through the `LLMRuntime` interface.

The examples run on a desktop. The LLM server uses a canned response from `MockLLM`, so the demos run without model weights, an API key, or an external inference service. Embedded and RTOS support is a project goal.

## Build and test

You need CMake 3.20 or newer and a C++17 compiler. From the repository root, run:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
```

Examples and tests are enabled by default. To build just the libraries, configure with `-DGALCULUS_BUILD_EXAMPLES=OFF -DGALCULUS_BUILD_TESTS=OFF`.

## Start with a local agent

Run the [hello-agent example](examples/hello_agent/main.cpp) from the repository root. This is the path for a Visual Studio Debug build:

```powershell
.\build\examples\hello_agent\Debug\galculus_hello_agent.exe
```

With a single-config generator such as Ninja, look directly in `build/examples/hello_agent/`. Executables on Unix-like systems have no `.exe` suffix.

The example registers a logger by name, starts the runtime, and publishes a text event addressed to `logger`. The runtime calls `on_start()` and `on_stop()` around message processing. The application drives dispatch by calling `run_once()` or `drain()`. When the transport has a message, the runtime looks up the target and invokes its `on_message()` handler.

```mermaid
flowchart LR
    App["Application publishes an event"] --> Msg["Message addressed to logger"]
    Msg --> Queue["InMemoryTransport"]
    Queue --> Runtime["AgentRuntime receives and looks up target"]
    Runtime --> Handler["LoggerAgent.on_message()"]
```

## Run the two-node examples

Open two terminals at the repository root. Start the server in the first terminal, then the client in the second. Both servers handle one exchange and exit, so restart the server before running another client.

### TCP message round trip

```powershell
# Terminal 1
.\build\examples\tcp_nodes\Debug\galculus_tcp_server.exe

# Terminal 2
.\build\examples\tcp_nodes\Debug\galculus_tcp_client.exe
```

The [TCP examples](examples/tcp_nodes) exchange a message and reply on `127.0.0.1:39100`. `FramedMessageTransport` handles framing over a byte transport. On send, `Protocol` serializes the message and `Frame` wraps the payload with a magic value, length, and checksum. The receiver decodes the frame and reconstructs the message.

```mermaid
flowchart LR
    Msg["Outgoing Message"] --> Encode["Protocol encodes message"]
    Encode --> Frame["Frame adds header and checksum"]
    Frame --> TCP["TCP byte stream"]
    TCP --> DecodeFrame["Receiver decodes frame"]
    DecodeFrame --> DecodeMsg["Protocol decodes message"]
    DecodeMsg --> Received["Incoming Message"]
```

### Remote model call

```powershell
# Terminal 1
.\build\examples\llm_nodes\Debug\galculus_llm_server.exe

# Terminal 2
.\build\examples\remote_llm_client\Debug\galculus_remote_llm_client.exe
```

The [remote client](examples/remote_llm_client) calls `RemoteLLM::generate()` on `127.0.0.1:39200`. `LLMMessageCodec` maps the prompt, generation settings, and result to Galculus messages. The [LLM server](examples/llm_nodes) calls `MockLLM` and sends the result back on the same connection. The `galculus_llm_client` executable in `examples/llm_nodes` shows how to make the same exchange using the codec and transport directly.

```mermaid
sequenceDiagram
    participant App as Client application
    participant Remote as RemoteLLM
    participant Server as LLM server
    participant Mock as MockLLM

    App->>Remote: generate(prompt, config)
    Remote->>Server: LLM_REQUEST over framed TCP
    Server->>Mock: generate(decoded prompt, config)
    Mock-->>Server: LLMResult
    Server-->>Remote: LLM_RESPONSE over framed TCP
    Remote-->>App: LLMResult
```

## Follow a model response through to a tool

Restart `galculus_llm_server`, then run the [tool demo](examples/tool_agent_demo/tool_agent_client.cpp) in the client terminal:

```powershell
.\build\examples\tool_agent_demo\Debug\galculus_tool_agent_client.exe
```

The client wraps `RemoteLLM` in a token scheduler and then a memory budget check. The outer wrapper reserves an estimate based on prompt bytes, the requested completion size, and fixed overhead. The scheduler checks the estimated prompt size and caps the demo's request from 64 completion tokens to 32. The server returns a canned `turn_on_light` proposal. The client parses the `tool=`, `reason=`, and `confidence=` lines, and the registry checks the named handler against the policy before calling it. The demo handlers print their actions to the console.

```mermaid
flowchart TD
    Request["Prompt and generation settings"] --> Memory{"Memory reservation succeeds?"}
    Memory -- No --> Error["Generation error"]
    Memory -- Yes --> Budget{"Token budget decision"}
    Budget -- "Allow or cap completion tokens" --> Remote["RemoteLLM calls the server"]
    Budget -- Fallback --> Fallback["Use canned send_alert response"]
    Budget -- Reject --> Error
    Remote -- "Successful response" --> Parse["Parse proposed tool"]
    Fallback --> Parse
    Parse -- "Parsed proposal" --> Policy{"Registered and allowed?"}
    Policy -- Yes --> Handler["Run local handler"]
    Policy -- No --> Deny["Return tool error"]
```

To see token scheduling without starting a server, run `galculus_scheduled_llm_demo` from the [scheduled example](examples/scheduled_llm_demo). It wraps a local `MockLLM`.

## Repository map

| Directory | What lives there |
| --- | --- |
| [`core/`](core) | Agents, events, messages, runtime dispatch, binary encoding, and in-memory and TCP transports |
| [`llm/`](llm) | The `LLMRuntime` interface, prompts, generation settings, results, and `MockLLM` |
| [`llm_bridge/`](llm_bridge) | Codec for converting LLM requests and responses to Galculus messages |
| [`llm_remote/`](llm_remote) | TCP-backed implementation of `LLMRuntime` |
| [`scheduler/`](scheduler) and [`llm_scheduled/`](llm_scheduled) | Token budget decisions and a wrapper that applies them to model calls |
| [`memory/`](memory) and [`llm_memory/`](llm_memory) | Arenas, fixed-size block pools, scratch storage, per-agent budgets, and the memory-aware LLM wrapper |
| [`tools/`](tools) | Tool-call parsing, handler registration, and allow/block policy |
| [`examples/`](examples) and [`tests/`](tests) | Runnable demos and CTest targets |

## License

[Apache License 2.0](LICENSE).
