# Galculus

Galculus is an experimental C++17 framework for building agents that exchange messages locally or over a network. An agent can handle an event in the same process, or an application can send a request to an LLM on another node and use the reply to choose a local action.

Start with the hello-agent demo to see local dispatch, then try the TCP or LLM examples to follow a request across two processes. The LLM demos use a mock model and run without model weights or an API key.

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

Each server handles one exchange. Restart it before running another client.

## Message flow

[Core](core) wraps an event in a message addressed to an agent. The local runtime reads from an in-memory queue and calls the target's `on_message()` handler. Across TCP, the binary message is wrapped in a frame with a length and checksum, then decoded by the receiver.

```mermaid
flowchart TD
    Message["Message with a source, target, and event"]

    subgraph Local["In one process"]
        direction TB
        Queue["In-memory queue"] --> Runtime["Runtime looks up target"]
        Runtime --> Handler["Agent handles message"]
    end

    subgraph Network["Between processes"]
        direction TB
        Encode["Serialize message and add frame"] --> TCP["TCP byte stream"]
        TCP --> Decode["Check frame and decode message"]
        Decode --> Peer["Peer application receives message"]
    end

    Message -->|Local| Queue
    Message -->|TCP| Encode
```

## From prompt to tool

In the tool demo, the [memory wrapper](llm_memory) reserves estimated memory for the request. The [scheduler](llm_scheduled) checks the token budget and can reduce the completion limit or return a fallback. [RemoteLLM](llm_remote) uses the [LLM codec](llm_bridge) to exchange `LLM_REQUEST` and `LLM_RESPONSE` messages over framed TCP.

The [tool registry](tools) executes a proposal only if the handler is registered and the policy allows it. The demo's handlers print to the console.

```mermaid
flowchart TD
    Prompt["Prompt and generation settings"] --> Memory{"Memory available?"}
    Memory -->|Yes| Budget{"Token budget"}
    Memory -->|No| Error["Report generation error"]
    Budget -->|Allow or reduce completion limit| Request["Request to MockLLM server over TCP"]
    Budget -->|Use fallback| Fallback["Local fallback response"]
    Budget -->|Reject| Error
    Request -->|Model reply| Parse["Parse proposed tool"]
    Fallback --> Parse
    Parse --> Policy{"Registered and allowed?"}
    Parse -->|Invalid proposal| Invalid["Report parsing error"]
    Policy -->|Yes| Handler["Run local handler"]
    Policy -->|No| Denied["Report tool error"]
```

[Apache License 2.0](LICENSE)
