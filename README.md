English | [简体中文](README.zh-CN.md)

<div align="center">
  <img src="logo/logo.png" alt="Blocky Studio logo" width="112" />
  <h1>Blocky Studio · A Block-Based AI Agent Creation Platform</h1>
  <p><strong>Understand, build, adapt, and debug your AI agents, one block at a time.</strong></p>
  <p>Scratch-style visual programming · Natural-language builder · Local knowledge and RAG · Desktop automation · CLI</p>
  <p>
    <img src="https://img.shields.io/badge/source_version-0.8.0-4c83ff" alt="Source version 0.8.0" />
    <img src="https://img.shields.io/badge/desktop_platform-Windows_x64-0078d4" alt="Current desktop platform: Windows x64" />
    <img src="https://img.shields.io/badge/stack-Tauri_2_%2B_React_19-35b8a6" alt="Tauri 2 and React 19" />
    <img src="https://img.shields.io/badge/status-Beta-e2ad38" alt="Project status: Beta" />
  </p>
  <p>
    <a href="https://blocky.donk55666.chatgpt.site">Website</a> ·
    <a href="https://q2955161835-debug.github.io/Blocky-AI/">GitHub-hosted website mirror</a> ·
    <a href="https://blocky.donk55666.chatgpt.site/#/studio">Online demo</a> ·
    <a href="https://github.com/I-dont-know-codex-is-right/Blocky-Studio-Releases/releases">Windows download</a> ·
    <a href="tools/blocky-cli/README.md">CLI documentation</a> ·
    <a href="https://github.com/q2955161835-debug/Blocky-AI/issues">Report an issue</a>
  </p>
</div>

**[Source available for noncommercial use](#license)** · [Request a commercial license](mailto:q2955161835@gmail.com)

**Blocky Studio** is a desktop application for everyday creators, AI agent developers, and school education. It combines models, prompts, knowledge retrieval, memory, tool calls, control flow, and permissions into capability blocks that you can expand, inspect, and edit, making both an agent's structure and its execution visible.

The creation canvas uses a **Scratch-style language of nested blocks**. Assemble blocks manually, or ask the natural-language builder to modify your project, then inspect its structure, undo changes, and follow execution traces on the canvas. The desktop interface and CLI share the same project format, compiler, runtime, and local storage so that people and coding agents can work together.

> The current source version is **0.8.0**; the public Windows installer is **0.8.0-beta.2**. Later desktop fixes may be present in the source but not yet included in the installer. Check the download page for release details. The online demo uses the actual block canvas and blueprints, but its conversations and results are preset examples. It does not connect to models or local files.

## Navigation

[Preview](#preview) · [Features](#features) · [Four blueprints](#blueprints) · [Getting started](#getting-started) · [Development](#development) · [CLI](#cli) · [Architecture](#architecture) · [Repository](#repository) · [Roadmap](#roadmap) · [Contributing](#contributing) · [FAQ](#faq) · [License](#license)

<a id="preview"></a>
## Preview

![Blocky Studio's online demo: capability library on the left, nested-block canvas in the center, and builder on the right](doc/验收/网站/官网在线演示同步证据/A01-desktop-dark.png)

*This screenshot is from the website's online demo, which reuses the desktop canvas and Work Assistant blueprint with preset conversations. Choose capabilities on the left, review the structure in the center, and switch between Blocky Agent and the builder on the right.*

<a id="features"></a>
## Features

| Capability | What you can do |
| --- | --- |
| 🧩 Visual agent programming | Express roles, context, models, tools, logic, and outputs with nested blocks; search, select multiple blocks, undo changes, expand blueprints, and edit multiple modules |
| ✨ Natural-language builder | Describe your goal and let the builder use the current project context and Blocky CLI to edit blocks, with change records, undoable operations, and concurrent-edit conflict checks |
| 📚 Local knowledge and RAG | Import and parse materials, inspect chunks, build indexes, run keyword, vector, or hybrid searches, and trace answer citations back to their sources |
| 🤖 Models and tool calls | Manage provider connections and multiple model configurations; use DeepSeek, Xirang (息壤), custom OpenAI Chat-compatible services, or Ollama interfaces, with capabilities depending on the selected service |
| 🧠 Memory and conversations | Combine memory capabilities and manage assistant history and conversation context; different memory types have their own lifecycles |
| 🔌 Skills and MCP | Prepare, load, and execute skills through controlled protocols, and discover and call MCP tools and resources; execution depends on the relevant configuration and permissions |
| 🔍 Execution traces and debugging | Inspect block execution states, diagnostics, and logs; investigate problems with breakpoints, stepping, continue, and stop controls, and use trace replay to inspect existing records |
| 🖥️ App interfaces and automation | Create reviewable page candidates and isolated previews on demand, and compose attended browser or Windows UI Automation workflows |
| ⌨️ Shared CLI | Discover commands and schemas; create, validate, and compile projects; edit candidates, inspect diffs, restore checkpoints, and perform controlled runs |

**A project can contain multiple modules.** Beyond agents, modules can express state machines, rules, event-driven systems, behavior trees, data processing, and hybrid AI workflows. Cross-module references use stable identifiers, while the project map helps you navigate and understand the scope of changes.

Beginner and professional views use the same project language. The beginner view groups capabilities into Start, Role, Think, Find, Remember, Act, and Answer. The professional view organizes agent semantics into twelve categories:

<details>
<summary>Show professional block categories</summary>

| Category | Category |
| --- | --- |
| Triggers and interaction | Agents |
| Instructions and context | Models |
| Knowledge bases | Memory |
| Tools | Skills and extensions |
| Collaboration and orchestration | Guardrails and permissions |
| Data and logic | Outputs and channels |

</details>

<a id="blueprints"></a>
## Four Adaptable Starter Blueprints

Blueprints are ordinary, editable project foundations. After creating a project, you can expand its blocks, replace models, adjust tools and instructions, and save it as your own project or personal blueprint.

| Blueprint | CLI identifier | Use cases | Before running |
| --- | --- | --- | --- |
| Knowledge Assistant | `knowledge-assistant` | Answer questions using course materials, manuals, or documents, and verify citations | Configure a model, add materials, and synchronize the knowledge index |
| Work Assistant | `work-assistant` | Read materials in a selected directory, summarize data, generate documents, and read them back for verification | Configure a model and choose a working directory for the task |
| Coding Assistant | `coding-assistant` | Modify repositories, use controlled development tools, and review diffs and check results | Configure a model that supports tool calling and select a working directory |
| Pi Agent | `pi-agent` | Inspect and adapt the model-and-tool loop derived from the actual Pi Agent core | Configure a compatible model and the required tool resources |

All four blueprints have been implemented and have independent acceptance records. See the [blueprint design](doc/产品设计/Blocky-四类起始蓝图.md) and [delivery acceptance report](doc/验收/任务/验收-2026-10-04-四类起始蓝图与默认构建助手.md). Blueprints do not include your model credentials, material indexes, or working directories. A new blank project contains only an empty `main` module.

These foundations let you start by understanding an agent, then practice changing its role and context, replacing retrieval or tools, adding control flow, and explaining results from execution traces. Classroom use and learning outcomes still require validation in actual teaching settings.

<a id="getting-started"></a>
## Getting Started

### Install the Windows Beta

1. Open [Windows Releases](https://github.com/I-dont-know-codex-is-right/Blocky-Studio-Releases/releases), choose the `v0.8.0-beta.2` installer, and read the release notes.
2. Make sure your system has **Microsoft Edge WebView2 Runtime** and **Microsoft Visual C++ x64 Runtime 14.44 or later**. The installer checks these dependencies and provides official installation links if they are missing.
3. Launch **Blocky Studio (Beta)** and create a blank project or choose a starter blueprint.
4. Add a provider connection and a specific model in model settings. Prepare knowledge materials or select a working directory as needed.
5. Edit the blocks or describe your goal to the builder. Review the changes, then run the project through Blocky Agent and inspect the execution trace.

The installer uses a per-user installation directory. Uninstalling preserves projects and user settings. If a beta with the same application name is already installed, follow the installer's instructions to remove the previous version first. See the [installer documentation](scripts/installer/README.md) for installation and packaging details.

### Configure Models and Materials

Provider connections manage protocols and credential references. Model configurations manage the actual model ID, capabilities, timeouts, and generation parameters. Multiple models under the same connection share its connection settings. The builder requires a model service that supports tool calling.

Sensitive information such as API keys is managed through the application's secure Host storage; `.blocky` projects store only resource references. After importing someone else's project, bind its model, knowledge, and tool resources in your own local environment.

To explore the interface first, open the [online demo](https://blocky.donk55666.chatgpt.site/#/studio). Try editing blocks, switching blueprints, and playing the preset demonstrations. Actual model inference, material processing, and local tool execution take place in the desktop application.

The online demo includes a one-minute Work Assistant demonstration and a three-minute fraction-question assistant demonstration, showing the creation process from prompts and incremental assembly to results and follow-up questions.

<a id="development"></a>
## Developing from Source

The full desktop application and native builds currently target **Windows x64**. Run the following commands in PowerShell from the repository root.

### Requirements

| Tool | Requirement or purpose |
| --- | --- |
| Node.js | `>= 22.19.0`; Windows CI uses `22.23.1` |
| pnpm | `10.23.0`, matching the root `packageManager` field |
| Rust / Cargo | A stable release supporting Rust edition 2024 and the `x86_64-pc-windows-msvc` toolchain; the established environment baseline is `1.95.0` |
| C++ toolchain | Visual Studio 2022 Build Tools, Desktop development with C++, and the Windows SDK |
| PowerShell | PowerShell 7 for native validation and release scripts |
| Windows runtimes | WebView2 and Visual C++ x64 Runtime `14.44+` |
| Network and storage | The first install and build fetch locked dependencies, knowledge models, and OCR, audio, and browser runtime assets; allow space for build caches |

Direct dependencies use fixed versions. The complete JavaScript and Rust dependency graphs are locked in [pnpm-lock.yaml](pnpm-lock.yaml) and [Cargo.lock](apps/studio-host/Cargo.lock), respectively. The first native build prepares substantial runtime assets, each with its own size, checksum, and license checks.

### Clone and Run

```powershell
git clone https://github.com/q2955161835-debug/Blocky-AI.git
cd Blocky-AI

# Match the repository's pnpm version
corepack enable
corepack prepare pnpm@10.23.0 --activate
pnpm install --frozen-lockfile

# Build the shared CLI and required runtime assets
pnpm build:cli

# Start the Tauri desktop development environment
pnpm dev
```

Access to the source repository depends on its current permissions. Development validation uses a deterministic provider that requires no key by default. Real model calls require separate local resource configuration.

### Build and Check

| Command | Purpose |
| --- | --- |
| `pnpm check` | TypeScript checks, package unit tests, contract tests, and deployment-asset tests |
| `pnpm test:component` | Desktop and shared-component tests |
| `pnpm test:host` | Rust Host and project-storage tests |
| `pnpm build:cli` / `pnpm test:cli` | Build the CLI and native storage program, and run CLI tests |
| `pnpm build` | Build the regular desktop application and runtime assets |
| `pnpm test:e2e:build` / `pnpm test:e2e` | Build and run the separate native automation test package |
| `pnpm check:core` | Combined core validation, including native scenarios |
| `pnpm check:full` | Full validation gate, including 360 five-second cycles and 30 save/reload cycles; takes about 30 minutes or more |
| `pnpm build:release` | Produce a release candidate using isolated directories and build-path remapping |
| `pnpm check:release` / `pnpm package:release` | Scan the candidate, check third-party licenses, and assemble the release directory |

The regular build executable is at `apps/studio-host/target/release/blocky-studio.exe`; release builds are isolated in `try/release-native-target/`. Release directory names depend on the version and packaging parameters, and existing targets are not overwritten. Regular builds, native test packages, and public installers have separate validation and release processes.

Windows CI is defined in [check.yml](.github/workflows/check.yml). Historical acceptance records apply only to their recorded source and artifacts. For recent desktop changes, see the [builder and input/output acceptance report](doc/验收/任务/验收-2026-10-09-构建助手调用与输入输出返修.md) and the [send and window-button acceptance report](doc/验收/任务/验收-2026-10-09-发送与最小化按钮修复.md).

<a id="cli"></a>
## CLI: Let Coding Agents Work on the Same Project

The `blocky` CLI shares domain implementations and Rust project storage with the desktop application. Use it for scripts, automated checks, and structured project operations by external coding agents.

After running `pnpm build:cli`:

```powershell
# Discover the environment, commands, schemas, and capability blocks
.\blocky.cmd doctor --json
.\blocky.cmd --help
.\blocky.cmd catalog list --limit 10 --json
.\blocky.cmd template list --json

# Create and validate a blank project: the parent directory must exist; existing files are not overwritten
New-Item -ItemType Directory -Force .\try | Out-Null
.\blocky.cmd project create --name "My First Agent" --output .\try\my-agent.blocky --json
.\blocky.cmd project validate .\try\my-agent.blocky --json
.\blocky.cmd project compile .\try\my-agent.blocky --json

# Or create an independent project from the Work Assistant blueprint
.\blocky.cmd project create --template work-assistant --name "My Work Assistant" --output .\try\work-assistant.blocky --json
```

These examples discover the catalog, create files, and validate structure without calling an external language model. Before running a blueprint, you still need to bind a valid model and the required resources.

For project candidates, diffs, checkpoints, knowledge synchronization, actual runs, tool approvals, or diagnostic exports, see the [full CLI documentation](tools/blocky-cli/README.md). Treat the current `--help` and schema output as authoritative. The CLI returns structured results and explicit exit codes; automation scripts should read the original exit code directly.

<a id="architecture"></a>
## Architecture and Project Format

The frontend uses **React 19, TypeScript, Blockly 13, and Vite**. The desktop shell and local capabilities are provided by **Tauri 2 / Rust Host**. Shared TypeScript packages implement the language, compiler, runtime, knowledge, builder, and project operations.

```mermaid
flowchart TD
    UI["Desktop canvas / Builder / CLI"] --> Project["Project Manifest + per-module Workspace JSON"]
    Project --> Compiler["Compiler: Module IR, source maps, diagnostics"]
    Compiler --> Linker["Cross-module linking: Project IR"]
    Linker --> Runtime["Runtime: entry points, models, tools, control flow"]
    Runtime --> Host["Rust Host: local resources, permissions, secrets, storage"]
    Host --> Events["Structured RuntimeEvent"]
    Events --> Views["Agent conversations, execution traces, logs, canvas highlighting"]
    Project --> Surface["Optional AppSurface: page candidates and isolated previews"]
```

A `.blocky` file stores a versioned project manifest, each module's Blockly Workspace, resource references, and optional app-interface source. Compiled IR, diagnostics, and execution traces are derived results that can be regenerated and checked. Window layouts and local session state do not change project semantics.

The Host manages local files, model secrets, and process capabilities according to declared permissions. Users select the builder's working directory, and project edits can be undone. User terminals and agent tool processes are managed separately. Page previews access declared capabilities through a minimal bridge. See the [formal contract index](doc/技术设计/正式契约/README.md) and [open-extension design](doc/技术设计/ADR-004-开放扩展与社区安全边界.md) for detailed boundaries.

<a id="repository"></a>
## Repository Structure and Documentation

```text
Blocky-AI/
├── apps/
│   ├── studio-desktop/       # React desktop interface and canvas
│   └── studio-host/          # Tauri / Rust Host, local capabilities, and project storage
├── packages/                # Shared language, compiler, runtime, knowledge, and editing domains
├── tools/blocky-cli/         # Shared CLI
├── scripts/                 # Builds, asset preparation, release checks, and installer
├── tests/                   # Contract, component, CLI, and native end-to-end tests
├── vendor/                  # Pinned upstream patches, asset registry, and third-party licenses
├── 官网/                    # Website and isolated online demo
├── 作品/                    # Example projects and supporting source materials
├── doc/                     # Product designs, technical contracts, acceptance and progress records
├── logo/                    # Brand assets
└── AGENTS.md                # Project rules and execution map for contributing agents
```

| What you want to understand | Start here |
| --- | --- |
| Product positioning and block language | [Product proposal](doc/产品设计/Blocky-初版产品方案.md), [block catalog](doc/产品设计/Blocky-积木完整清单.md) |
| Current implementation versus planned capabilities | [Status and stage-replacement ledger](doc/产品设计/Blocky-状态与阶段替换账本.md), [full development plan](doc/执行计划/2026-08-23-Blocky-竞品驱动完整开发计划.md) |
| Project, runtime, Host, and CLI interfaces | [Formal contracts](doc/技术设计/正式契约/README.md), [CLI documentation](tools/blocky-cli/README.md) |
| Turning GitHub projects into capability blocks | [Project-to-block design](doc/产品设计/Blocky-GitHub项目积木化与Agent组件设计.md) |
| Knowledge and document parsing | [Stage 3 contract](doc/技术设计/正式契约/12-阶段3知识与积木化.md), [parser documentation](packages/document-parser/README.md) |
| Multiple modules, pages, and RPA | [Design document](doc/产品设计/Blocky-多画布应用界面与RPA设计.md), [Stages 6–7 contract](doc/技术设计/正式契约/15-阶段6-7调试与有人值守自动化.md) |
| Website development and preview | [Website README](官网/README.md) |
| Technology choices and upstream maintenance | [Desktop technology ADR](doc/技术设计/ADR-001-首版跨端技术选型.md), [Wry patch notes](vendor/WRY-PATCH.md) |

Design documents may cover future capabilities. Read them alongside the status ledger and corresponding acceptance records.

<a id="roadmap"></a>
## Current Stage and Future Directions

Implemented milestones include the Windows authoring application, multi-module block language, four starter blueprints, local knowledge and RAG, model and tool execution, builder, runtime debugging, attended automation, and CLI. The project is still in Beta. Real models and third-party services perform according to their capabilities, configuration, and the task.

Future work includes:

- Improving reviewable agent creation, extending blocks and blueprints, and supporting Blocks ↔ Text collaboration.
- Advancing official Agent Skills, client plugins, project and block communities, and extension distribution.
- Adding support for teacher organizations, courses, progress tracking, and institutional configuration, and validating real teaching scenarios.
- Exploring app-interface deployment and one-click generation of standalone Agent Apps.
- Developing a macOS authoring application and Agent clients for Android, HarmonyOS, and iOS.

These directions are not promises of currently available cross-platform or publishing capabilities. See the [full development plan](doc/执行计划/2026-08-23-Blocky-竞品驱动完整开发计划.md) for implementation sequencing.

<a id="contributing"></a>
## Contributing and Feedback

Reproducible bug reports, documentation improvements, use cases, and implementation suggestions are welcome. When reporting an issue, include the version, Windows environment, steps to reproduce, expected and actual behavior, and sanitized diagnostics.

Before contributing code, read [AGENTS.md](AGENTS.md) and the relevant formal contracts, use locked dependencies, and run checks appropriate to your changes. Changes to shared-domain capabilities should account for both the desktop and CLI. UI interactions and native behavior need corresponding validation. Preserve the source and license information for third-party code, models, and assets.

- [Report a bug or suggest an improvement](https://github.com/q2955161835-debug/Blocky-AI/issues)
- [View and submit pull requests](https://github.com/q2955161835-debug/Blocky-AI/pulls)
- [Read the project execution rules](AGENTS.md)

When modifying or sharing original Blocky code, follow the [PolyForm Noncommercial License](LICENSE) and keep the required notices.

<a id="faq"></a>
## FAQ

**Is this an AI education tool or an agent development tool?**

Both use the same language and runtime. The beginner view helps learners understand and adapt agents, while the professional view provides model, tool, control-flow, and debugging capabilities. School use is a product direction. The availability of organization-management features and evidence of teaching outcomes must each be assessed against their implementation and supporting records.

**Can the online demo run real models?**

The online demo's conversations, traces, and results are preset examples. Real models, materials, local tools, and desktop automation are configured and run in the Windows application.

**Do I have to use cloud models?**

You can configure cloud APIs, custom OpenAI Chat-compatible services, or Ollama interfaces. Support for specific models, tool calling, and media capabilities depends on the service and resource configuration. Local knowledge retrieval uses pinned model assets. The deterministic provider used in tests validates workflows.

**Why do I need to configure resources after opening a project?**

Projects store stable references to models, knowledge, and tools. Credentials and local resources remain in your profile directory. When moving or sharing a project, you need to rebind its local resources.

**How do I keep development separate from my everyday data?**

Choose a separate profile directory with `BLOCKY_PROFILE_DIR` or the desktop argument `--profile-dir <absolute-local-directory>`. Different profile directories use different instance identifiers. See the [CLI profile-isolation documentation](tools/blocky-cli/README.md#独立资料目录) for the full rules.

**Are macOS or mobile devices supported yet?**

Full authoring and native builds currently target Windows x64. A macOS authoring application and mobile Agent clients are on the roadmap.

<a id="license"></a>
## License and Third-Party Licenses

This revision makes Blocky's original software available under [PolyForm Noncommercial 1.0.0](LICENSE). You may use, modify, and share it for personal study, noncommercial research, and hobby projects. When distributing copies, include the license text or its URL and preserve the lines beginning with `Required Notice:` in [NOTICE](NOTICE).

**Commercial use.** Before using Blocky for paid client work, internal business operations, or a paid agent service, [request a commercial license](mailto:q2955161835@gmail.com). This applies to freelancers as well as companies. The license expressly permits certain uses, including use by educational institutions, public research organizations, and other listed organizations. See the license for the full scope.

**Earlier versions.** Permissions for [source previously released under MIT](https://github.com/q2955161835-debug/Blocky-AI/blob/4f559c526b007000642f0457b6371d1d58aace54/LICENSE) remain in effect. Check the specific commit or accompanying notices for installers and website snapshots, especially when versions share the same number.

Third-party software, models, and assets retain their respective licenses.

Blockly, Tauri, React, Pi-related dependencies, the Wry patch, and knowledge, document, audio, and browser runtime assets retain their upstream license and provenance records. See [vendor/licenses](vendor/licenses/README.md), [model asset notes](vendor/models/README.md), [audio asset notes](vendor/audio/README.md), and the [website's Blockly license](官网/experience/LICENSE.blockly.txt). Release packaging collects and checks third-party licenses.

---

**Related technologies and search terms:** Visual Programming, Block-Based Programming, AI Agents, AI Literacy Education, Low-Code Agents, Knowledge-Base Question Answering, RAG, Tool Calling, Desktop Automation, AI Agent Builder, Scratch-style Blocks, Local RAG, MCP, Tauri, Blockly, Rust, TypeScript.
