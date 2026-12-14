# TestState

**One hub for every kind of test.** TestState orchestrates heterogeneous web testing — Selenium IDE projects, Puppeteer/DevTools recordings, JUnit suites, LLM-generated scripts, and human testers — from a single web-based control plane, on your workstation or across a cloud fleet.

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="TestState dashboard: agent nodes, batches, sessions">
</p>

Test automation is spread across incompatible runtimes: each framework has its own DSL, its own runner, its own log format, and its own idea of what a "test result" is. Test case management tools record outcomes but cannot execute anything; grids execute but each one only speaks its own driver protocol and cannot represent a human tester at all.

TestState splits orchestration from execution. A **Management Hub** decides *what* runs and *where*; **agents** are small, independently deployable workers that know *how* a particular runtime tests. The two sides speak the **Universal Agent Protocol (UAP)** — a gRPC contract that hides the framework entirely.

## How it fits together

| Layer | What it is |
|---|---|
| [`specification/`](specification) | UAP's `.proto` definitions — the source of truth for all communication. Read [`specification/README.md`](specification/README.md) for the protocol itself. |
| [`implementation/server/teststate-cms`](implementation/server/teststate-cms) | The Hub: agent registry, scheduling, batch queue, telemetry, dashboard, persistence. |
| [`implementation/client/`](implementation/client) | The agent fleet, plus the SDKs and generator agents are built with. |

Work moves in one direction. An agent **registers**, advertising capabilities as `oneof` payloads (`TestCapability` for execution, `TranslationCapability` for conversion), then holds a long-lived `Listen` stream open. When a job is queued the Hub **proposes** a session; the agent **accepts or rejects** based on its own load, and only then opens an `Execute` or `Translate` stream to run it and stream telemetry back. Nothing is ever pushed onto an agent that did not agree to it, and nothing has to be configured in the Hub — a node is whatever agent happens to be connected.

Because capabilities are declared rather than assumed, the Hub can mark nodes **Incompatible** before a run instead of discovering the mismatch mid-flight. If an agent's `Listen` stream drops, its in-flight sessions fail and the slot is freed.

## Screenshots

### Tests and payloads

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/test_management.png" alt="Test management"></td>
    <td width="50%"><img src="docs/screenshots/payload_management.png" alt="Payload management"></td>
  </tr>
  <tr>
    <td><sub><b>Tests</b> — runnable cases tagged by runtime (<code>selenium-side</code>, <code>puppeteer-replay</code>, <code>java-junit</code>, <code>manual-test</code>), each with its own Run control.</sub></td>
    <td><sub><b>Payloads</b> — the scripts: <code>.side</code> projects, DevTools recordings, JUnit sources, configs, and everything produced by translation.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/new_test.png" width="49%" alt="New test">
  <img src="docs/screenshots/new_payload.png" width="49%" alt="New payload">
</p>

### Dispatch: only compatible agents get picked

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/new_test_session.png" alt="New test session with capability matching"></td>
    <td width="50%"><img src="docs/screenshots/new_translation_session.png" alt="New translation session"></td>
  </tr>
  <tr>
    <td><sub>Starting a run: nodes that cannot execute the payload are marked <i>Incompatible</i>, capable ones <i>Ready</i>. Iterations and sequential/parallel strategy are set here.</sub></td>
    <td><sub>The same negotiation routes conversion jobs — a recording goes to whichever agent advertises that source → destination pair.</sub></td>
  </tr>
</table>

### Live monitoring

<p align="center">
  <img src="docs/screenshots/batch_test_status.png" alt="Batch status with progress and per-session cards">
</p>

Batch progress (passed / failed / running / pending, rate, average time) is pushed over WebSockets as sessions settle; each card opens its own session view.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/test_status.png" alt="Test session detail"></td>
    <td width="50%"><img src="docs/screenshots/translation_status.png" alt="Translation result"></td>
  </tr>
  <tr>
    <td><sub><b>Session detail</b> — negotiation duration, execution summary, and the environment the agent actually ran in (browser build, OS, CPU, memory), streamed from the agent.</sub></td>
    <td><sub><b>Translation result</b> — converted artifacts are downloadable and can be saved back into the payload catalogue for a later run.</sub></td>
  </tr>
</table>

### Translation jobs and the human agent

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/translation_management.png" alt="Translation sessions"></td>
    <td width="50%"><img src="docs/screenshots/manual_agent_step.png" alt="Manual agent asking for a verdict"></td>
  </tr>
  <tr>
    <td><sub><b>Translations</b> — every conversion is its own tracked session with an agent, a status and logs.</sub></td>
    <td><sub><b>Manual agent</b> — a Swing client turns a test case into a human checklist; the gRPC stream stays blocked until PASSED/FAILED is submitted.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/manual_agent_idle.png" width="32%" alt="Manual agent idle">
  <img src="docs/screenshots/manual_agent_connect.png" width="32%" alt="Manual agent connecting to the hub">
  <img src="docs/screenshots/manual_agent_new_session.png" width="32%" alt="Manual agent picking a session">
</p>

## The Management Hub (CMS)

A Quarkus 3.37 application on JDK 25, serving both the dashboard and the gRPC endpoint:

- **`AgentManager`** — the live agent registry, keyed by client ID, watching each `Listen` stream and routing session-level control commands back to the right agent.
- **`TestSessionManager`** — drives the scheduling lifecycle and the execution streams: proposals, acceptances, running state and terminals, plus pushing configuration payloads to the target.
- **`TranslationManager`** — the same for conversion sessions, restricted to agents advertising the matching source → target capability.
- **`BatchTestManager`** — parallel and sequential batch queues, with the completion statistics (pass rate, average execution time, throughput) the dashboard displays.
- **`TestWebSocket` / `TranslationWebSocket` / `BatchWebSocket`** — server-push of session status, command telemetry, step progress and batch metrics.
- **Dashboard** — Svelte 5 + Vite + Skeleton, built and bundled by [Quinoa](https://quarkus.io/extensions/io.quarkiverse.quinoa/quarkus-quinoa/) so a single artifact serves UI, REST/OpenAPI and gRPC.
- **Persistence** — Hibernate Panache over H2, a file database in the `cms_data` volume under Docker.

Agent availability is the stream: when it closes, the Hub terminates that agent's active sessions, marks them `FAILED`, and releases pending resources. Reconnection uses exponential backoff (1 s → 2× → 60 s) and a fresh client ID.

## Agents

| Agent | Runtime | Capabilities | Configuration |
|---|---|---|---|
| [`side-agent`](implementation/client/side-agent) | Node.js | `selenium-side`, `selenium-side-project-to-test`, `selenium-side-to-project`, `selenium-side-to-java-junit` | `HUB_URL`, `CLIENT_NAME`, `SELENIUM_REMOTE_URL`, or `--url`, `--name`, `--selenium` |
| [`puppeteer-replay-agent`](implementation/client/puppeteer-replay-agent) | Node.js | `puppeteer-replay`, `puppeteer-replay-to-selenium-side` | `HUB_URL`, `CLIENT_NAME`, `MAX_CONCURRENT_BROWSERS` |
| [`junit-agent`](implementation/client/junit-agent) | Java | `java-junit` | `HUB_URL`, `CLIENT_NAME`, `JUNIT_DEPENDENCIES`, `SELENIUM_REMOTE_URL` |
| [`ai-translation-agent`](implementation/client/ai-translation-agent) | Java | plain text → Selenium `.side` / Puppeteer JSON | `HUB_URL`, `DISPLAY_NAME`, `AI_API_KEY` (or `GOOGLE_API_KEY`), `AI_BASE_URL`, `AI_MODEL_NAME` |
| [`manual-java-agent`](implementation/client/manual-java-agent) | Java / Swing | human-in-the-loop execution | Hub URL entered in the desktop UI |

**Selenium IDE** — runs `.side` projects through Selenium (against the Grid in Docker or any `SELENIUM_REMOTE_URL`), splits projects into individual test units, and exports `.side` → JUnit/Java source.

**Puppeteer Replay** — executes Chrome DevTools recordings, several browsers per agent up to `MAX_CONCURRENT_BROWSERS`, and translates recordings back into Selenium IDE format.

**JUnit** — compiles Java sources at runtime with `javax.tools`, resolves Maven coordinates with ShrinkWrap (`JUNIT_DEPENDENCIES`), and runs them through the JUnit Launcher.

**AI translation** — drives a browser through tool calls, records every interaction, and assembles the final script only from what it actually observed. Submission goes through a validation tool with a self-correction loop, so it repairs its own scripts instead of returning unverified JSON.

**Manual** — the only agent whose runtime is a person. Steps are presented one at a time and the stream blocks until a verdict arrives, so manual sessions get the same scheduling, telemetry and reporting as automated ones.

## Quick start

```bash
docker compose up --build -d
```

Then open **http://localhost:8080**. The Hub also listens on **:9000** for agents.

The default stack ships the hub plus three containerised agents and a Selenium Grid:

| Service | Role |
|---|---|
| `cms` | Hub + dashboard. `CMS_TARGET=native` (default, GraalVM binary) or `CMS_TARGET=jvm`; data persists in the `cms_data` volume. |
| `side-agent` | Runs Selenium IDE `.side` projects against the Grid; also exports `.side` → JUnit/Java. |
| `puppeteer-agent` | Runs Chrome DevTools recordings; up to 5 browsers at once. |
| `junit-agent` | Compiles and runs JUnit tests, resolving Maven dependencies on the fly. |
| `selenium-hub` / `selenium-chrome` / `selenium-firefox` | Selenium Grid 4.43 for the Selenium-based agents. |

The AI translation agent and the manual agent are intentionally not in the compose file — one needs an LLM API key, the other is a desktop application.

## Local development

Requires **JDK 25** (hub), **Maven**, **Node 22+**, **just**, and Docker for the all-in-one stack.

```bash
just                     # list targets
just build-all           # hub + both SDKs + every agent
just run-cms             # Quarkus dev mode on :8080 with live reload
just list-clients        # which agent directories were discovered
```

Point any agent at the locally running hub:

```bash
just build-client side-agent
HUB_URL=http://localhost:9000 just run-client side-agent
```

Or run a built agent directly — the Node agents share the same flags:

```bash
node implementation/client/side-agent/dist/index.js \
  --url http://localhost:9000 --name SideAgent-Local --selenium http://localhost:4444/wd/hub
```

## Writing your own agent

Read [`specification/README.md`](specification/README.md) first — an agent only has to register, declare capabilities and answer proposals; scheduling, retries, telemetry and the UI are the Hub's problem.

1. Pick an SDK: [`client-node`](implementation/client/client-node) (TypeScript, Connect RPC) or [`client-java`](implementation/client/client-java). Both handle registration, stream negotiation, reconnection and routing.
2. Scaffold it:

```bash
just gen-client my-agent      # ts or java template, wired into the Justfile
just run-my-agent             # generated recipe
```

Adding a new *framework* usually needs no protocol change at all — a new `type` string in a capability is enough. Only a new kind of work needs new messages.

## Repository layout

This repo is a thin umbrella over submodules:

```
specification/                        UAP .proto definitions + PROTOCOL.md
implementation/
  server/teststate-cms/               Quarkus hub + dashboard
  client/
    client-node/                      TypeScript agent SDK
    client-java/                      Java agent SDK
    cli/                              agent project generator
    side-agent/                       Selenium IDE agent
    puppeteer-replay-agent/           DevTools recorder agent
    junit-agent/                      JUnit agent
    ai-translation-agent/             LLM script translation agent
    manual-java-agent/                Swing human-in-the-loop agent
docs/screenshots/                     UI screenshots
docker-compose.yml                    full local stack
Justfile                              build, run, generate, bundle, deploy
```

After cloning, fetch the submodules: `git submodule update --init --recursive` (or `just update-submodules` to fast-forward them all to their latest remote).

## Deployment

```bash
just bundle                              # versioned ZIP of the whole tree
just deploy native ~/TestState user@host # rsync + rebuild remotely
just deploy-zip jvm ~/TestState          # or upload the bundle
```

Both read the host and password from `.vps` when the host argument is omitted, then rebuild the stack with `docker compose up --build -d`. `CMS_TARGET=jvm` avoids the GraalVM build on small VPS instances.

## Research

TestState is the subject of a master's thesis and a Springer LNCS paper, *TestState: A Universal Distributed Architecture for Heterogeneous Web Testing Case Management*, by Huynh Quang Tien (FSB) and Tran Ngoc Hoang (FPT University). The evaluation covers 50 iterations per configuration across local and cloud deployments for the Selenium IDE and Puppeteer agents, all at 50/50 success; parallel batches of five agents sustained 35.2 sessions/min on a 5-vCPU VPS.

## License

Not yet declared.
