
<div align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="./assets/header-dark.svg"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="./assets/header-light.svg"
    />
    <img
      width="100%"
      alt="Project Collection · Yozora Shizuku"
      src="./assets/header-light.svg"
    />
  </picture>

[![Website](https://img.shields.io/badge/Website-557FA5?style=flat-square&logo=googlechrome&logoColor=white)](https://page.dkos.xyz/)
[![Blog](https://img.shields.io/badge/Blog-9482C9?style=flat-square&logo=rss&logoColor=white)](https://next.dkos.xyz/)
[![Blog (Classic)](https://img.shields.io/badge/Blog%20%28Classic%29-AC7293?style=flat-square&logo=wordpress&logoColor=white)](https://blog.dkos.xyz/)
[![Gravatar](https://img.shields.io/badge/Gravatar-7298B8?style=flat-square&logo=gravatar&logoColor=white)](https://gravatar.com/yelandaokong)
[![GitHub Profile](https://img.shields.io/badge/Profile-8B77B6?style=flat-square&logo=github&logoColor=white)](https://github.com/YELANDAOKONG)
[![Organization](https://img.shields.io/badge/Organization-79738F?style=flat-square&logo=github&logoColor=white)](https://github.com/YELANDAOKONG-ORGANIZATION/)

</div>

## 🗂️ Contents

- [💎 Crystal Ecosystem](#-crystal-ecosystem)
  - [Foundation & Core](#️-foundation--core)
  - [Client Interfaces](#️-client-interfaces)
  - [Configuration & Distribution](#-configuration--distribution)
  - [Integrations & Plugins](#-integrations--plugins)
- [🐾 NekoSubscription Suite](#-nekosubscription-suite)
- [⚒️ Anvil Ecosystem](#️-anvil-ecosystem)
- [🧩 Libraries & Frameworks](#-libraries--frameworks)
- [🛠️ Utilities & Applications](#️-utilities--applications)
- [🤖 Agent Skills](#-agent-skills)
- [📊 Projects Overview](#-projects-overview)

## 💎 Crystal Ecosystem

> A provider-neutral AI foundation, an extensible coding agent, and an ecosystem of client interfaces, model catalogs, integrations, and plugins — designed to work together without coupling the foundation to specific model providers or applications.

### 🏛️ Foundation & Core

<div align="center">

<a href="https://github.com/YELANDAOKONG/Crystal">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystal&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystal&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/CrystalCode">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal Code" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

#### [Crystal](https://github.com/YELANDAOKONG/Crystal)

A provider-neutral C# library for building AI-powered applications and composing agent systems.

- Text and multimodal model access, with independent Chat, Completion, Tool, Agent, and Harness APIs.
- Multimodal embeddings and independent image, audio, and video generation interfaces.
- Immediate, streaming, remote operation, and batch generation contracts.
- Explicit Agent Harness composition, tool execution, approval policies, and optional execution limits.
- Generic asynchronous operation pipelines, middleware, and typed workflow graphs.
- Immutable public contracts, explicit media ownership, and caller-owned conversation state.

Crystal deliberately avoids built-in model providers, authentication mechanisms, transports, concrete tools, and model catalogs, leaving application-level decisions to its consumers.

**Primary technologies:** C# · .NET 10

#### [Crystal Code](https://github.com/YELANDAOKONG/CrystalCode)

An extensible AI coding agent for local repositories, built on .NET and Crystal.

- Streaming terminal UI for interactive coding, planning, and tool execution.
- Plan, Work, and custom modes with risk-aware approval policies and workspace boundaries.
- Persistent sessions, session resumption and branching, model switching, and automatic context compaction.
- Configurable model providers and multiple model API protocols.
- Extensible Agent Skills, plugins, operator tool sets, and MCP server tools.
- Account-based authentication for supported integrations.
- Optional child Agents for bounded task delegation.

**Primary technologies:** C# · .NET 11 · Crystal · Terminal UI

**Official website:** [crystalcode.ink](https://crystalcode.ink)

### 🖥️ Client Interfaces

<div align="center">

<a href="https://github.com/YELANDAOKONG/CrystalCode.Web">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Web&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal Code Web" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Web&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

#### [CrystalCode.Web](https://github.com/YELANDAOKONG/CrystalCode.Web)

A browser-based frontend designed for `crystal server`, the HTTP interface of Crystal Code.

- Designed to connect to user-configured Crystal Code servers on local or public networks.
- Intended to provide browser-based access to coding sessions.
- Static frontend architecture without a dedicated application backend.
- User-configured server addresses and authentication tokens.

**Primary technologies:** TypeScript · Web · Node.js · pnpm

> Currently in early development. Connection and session management features are planned.

### 📦 Configuration & Distribution

<div align="center">

<a href="https://github.com/YELANDAOKONG/CrystalCode.Defaults">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Defaults&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal Code Defaults" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Defaults&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/CrystalCode.Scripts">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Scripts&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal Code Scripts" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Scripts&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

#### [CrystalCode.Defaults](https://github.com/YELANDAOKONG/CrystalCode.Defaults)

The reference provider and model catalog for Crystal Code.

- Named model providers, API endpoints, and supported protocols.
- Model identifiers, context windows, and output limits.
- Reasoning capabilities and supported thinking efforts.
- Model-specific image input metadata.
- Modular provider definitions and automated catalog generation.

**Primary technologies:** JSON · Python

#### [CrystalCode.Scripts](https://github.com/YELANDAOKONG/CrystalCode.Scripts)

A collection of installation and setup scripts for the Crystal Code ecosystem.

Includes standard and extended installation scripts for Unix-like systems and Windows PowerShell.

**Primary technologies:** Shell · PowerShell

### 🔌 Integrations & Plugins

<div align="center">

<a href="https://github.com/YELANDAOKONG/CrystalCode.Integrations.GitHub">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Integrations.GitHub&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal Code GitHub Integration" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Integrations.GitHub&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/CrystalCode.Plugins.Web">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Plugins.Web&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Crystal Code Web Plugin" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCrystalCode.Plugins.Web&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

#### [CrystalCode.Integrations.GitHub](https://github.com/YELANDAOKONG/CrystalCode.Integrations.GitHub)

A complete GitHub integration for running Crystal Code in automated repository workflows.

- AI-assisted pull request checks and issue analysis.
- Issue label classification and configurable repository tasks.
- GitHub REST API library and model-callable GitHub tools.
- Composite GitHub Action, configuration generation, and CI bootstrap tooling.
- Reusable workflow templates and task-specific prompt attachments.
- Isolated workspaces and permission-aware repository access.

**Primary technologies:** C# · .NET · GitHub REST API · GitHub Actions

#### [CrystalCode.Plugins.Web](https://github.com/YELANDAOKONG/CrystalCode.Plugins.Web)

A native Crystal Code plugin providing live web search and webpage retrieval capabilities.

- `websearch` and `webfetch` tools available in Plan and Work modes.
- Multiple search providers, including Parallel, Exa, Tavily, Bocha, Perplexity, Jina, and Firecrawl.
- Webpage retrieval as Markdown, plain text, or raw HTML.
- Model-controlled search parameters and response sizes.
- Runtime provider inspection and switching through the `/web` command.
- Integration with Crystal Code's network approval policy.

**Primary technologies:** C# · .NET · Web APIs

## 🐾 NekoSubscription Suite

> A personal subscription management and financial analysis suite, combining cross-platform desktop management with privacy-conscious browser-based forecasting.

<div align="center">

<a href="https://github.com/YELANDAOKONG/NekoSubscription">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FNekoSubscription&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="NekoSubscription" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FNekoSubscription&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/NekoSubscriptionWeb">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FNekoSubscriptionWeb&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="NekoSubscription Web" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FNekoSubscriptionWeb&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

### [NekoSubscription](https://github.com/YELANDAOKONG/NekoSubscription)

A cross-platform desktop application for managing recurring subscriptions, payment schedules, and future expenses.

- Active and inactive subscription management.
- Interactive financial dashboards and upcoming payment summaries.
- Calendar visualization of recurring billing schedules.
- Cash flow projections and expense forecasting.
- Localization and light and dark themes.
- Local data persistence with Entity Framework Core and SQLite.

Built around clean architecture and MVVM, using Avalonia's declarative markup without XAML.

**Primary technologies:** C# · .NET 10 · Avalonia UI · CommunityToolkit.Mvvm · EF Core · SQLite · Serilog

### [NekoSubscriptionWeb](https://github.com/YELANDAOKONG/NekoSubscriptionWeb)

A browser-only analysis companion for NekoSubscription, designed to import subscription CSV files and forecast future payments.

- Upcoming payment projections grouped by original currency.
- Monthly recurring cost calculations.
- Overdue subscription analysis.
- Searchable and sortable subscription records.
- Calendar visualization and validated CSV import.
- Multilingual interface and configurable appearance.

Imported subscription data is processed locally in the browser without uploading, synchronizing, or persistently storing subscription records.

**Primary technologies:** Vue · TypeScript · Web

## ⚒️ Anvil Ecosystem

> A collection of .NET libraries and developer tools for JVM bytecode engineering, class file analysis, bytecode transformation, and Java interoperability.

<div align="center">

<a href="https://github.com/YELANDAOKONG/AnvilASM">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilASM&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="AnvilASM" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilASM&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/AnvilMixin">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilMixin&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="AnvilMixin" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilMixin&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/AnvilAPI">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilAPI&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="AnvilAPI" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilAPI&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/AnvilExample">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilExample&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="AnvilExample" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FAnvilExample&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

### [AnvilASM](https://github.com/YELANDAOKONG/AnvilASM)

A high-level library for reading, modifying, and generating JVM bytecode within the .NET ecosystem.

- Developer-friendly object model for JVM classes, methods, fields, instructions, and attributes.
- Low-level representation of the JVM ClassFile binary format.
- Constant pool resolution and reconstruction.
- Conversion between high-level objects and low-level bytecode structures.
- Bytecode parsing, manipulation, generation, and serialization.
- Integration tests using the Java toolchain.

Designed as a modern successor to SharpASM, with an emphasis on intuitive bytecode manipulation through structured objects rather than stream-based visitor interfaces.

**Primary technologies:** C# · .NET · JVM Bytecode

> Currently under active development and reconstruction. Not recommended for production use at this stage.

### [AnvilMixin](https://github.com/YELANDAOKONG/AnvilMixin)

A JVM bytecode modification framework built on AnvilASM.

**Primary technologies:** C# · .NET · AnvilASM · JVM Bytecode

### [AnvilAPI](https://github.com/YELANDAOKONG/AnvilAPI)

A dependency-free .NET library for loading a JVM and invoking Java code through the Java Native Interface (JNI).

- Native JVM library loading across supported operating systems.
- Java virtual machine creation and lifecycle management.
- Native thread attachment and detachment.
- Thread-bound JNI environment access.
- Java class, method, field, object, string, and array operations.
- Native method registration and direct access to JNI function pointers.
- Explicit native resource ownership and platform ABI preservation.

**Primary technologies:** C# · .NET 10 · JNI · JVM

### [AnvilExample](https://github.com/YELANDAOKONG/AnvilExample)

A command-line example and JVM class file inspector demonstrating the capabilities of AnvilASM.

- JVM class file header and constant pool inspection.
- Method, field, and attribute visualization.
- Decoded bytecode instructions and raw instruction inspection.
- Control-flow graph construction and analysis.
- Bytecode round-trip inspection.
- Rich terminal visualization and classic plain-text output modes.

**Primary technologies:** C# · .NET · AnvilASM · Spectre.Console

## 🧩 Libraries & Frameworks

> Independent libraries, data formats, and software frameworks for specialized development needs.

<div align="center">

<a href="https://github.com/YELANDAOKONG/HyperTAG">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FHyperTAG&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="HyperTAG" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FHyperTAG&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/OpenKnowledge2">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FOpenKnowledge2&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="OpenKnowledge2" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FOpenKnowledge2&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

### [HyperTAG](https://github.com/YELANDAOKONG/HyperTAG)

A hierarchical binary data tagging and serialization library for C#.

- Support for fundamental C# data types and arrays.
- Nested tag structures for hierarchical data representation.
- Attribute-driven automatic object serialization.
- Custom type converters.
- Structured binary data storage.

Originally developed as the data storage component of a personal game engine and later released as an independent open-source library.

**Primary technologies:** C# · .NET · Binary Serialization

**NuGet:** [HyperTAG](https://www.nuget.org/packages/HyperTAG/)

### [OpenKnowledge2](https://github.com/YELANDAOKONG/OpenKnowledge2)

A C# implementation of the open-source OpenKnowledge learning framework and protocol.

- Structured examination and learning data models.
- Examination metadata, sections, and question definitions.
- Multiple question types and answer representations.
- Reference materials and scoring information.
- JSON-based structured data representation.

**Primary technologies:** C# · .NET · JSON

> Some features remain under development.

## 🛠️ Utilities & Applications

> Practical utilities, desktop tools, and game extensions created to solve specific everyday problems.

<div align="center">

<a href="https://github.com/YELANDAOKONG/FcitxShiftToggle">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FFcitxShiftToggle&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="FcitxShiftToggle" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FFcitxShiftToggle&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/ChatTranslator">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FChatTranslator&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="ChatTranslator" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FChatTranslator&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

### [FcitxShiftToggle](https://github.com/YELANDAOKONG/FcitxShiftToggle)

A lightweight Linux utility designed to temporarily mitigate abnormal Fcitx5 input method behavior.

- Toggle Fcitx5 by independently pressing and releasing the right Shift key.
- Direct Linux input device monitoring.
- Automatic recovery after keyboard disconnection and reconnection.
- Support for persistent operation through systemd.
- Independent of desktop-specific global shortcut mechanisms.
- Starts Fcitx5 under the configured ordinary user account rather than root.

**Primary technologies:** C# · .NET · Linux · systemd

### [ChatTranslator](https://github.com/YELANDAOKONG/ChatTranslator)

A Mindustry mod providing real-time translation of in-game chat messages.

- Automatic translation of incoming chat messages.
- Multiple translation engines, including Google Translate, Bing Translator, and OpenAI.
- Configurable translation providers and model settings.
- Optional translation of server announcements and system messages.
- Customizable message display and player name color preservation.
- Multilingual configuration interface.

**Primary technologies:** Java · Gradle · Mindustry Modding API

## 🤖 Agent Skills

> Reusable, tool-agnostic Agent Skills for AI-assisted software development, covering engineering standards, repository documentation, project organization, and development workflows.

### 📚 Skill Collection

<div align="center">

<a href="https://github.com/YELANDAOKONG/Skills">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FSkills&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Agent Skills Collection" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FSkills&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

#### [Skills](https://github.com/YELANDAOKONG/Skills)

A consolidated collection of reusable Agent Skills for AI coding agents and software engineering workflows.

| Skill | Purpose |
| :--- | :--- |
| `agent-document-system` | Repository documentation, architecture descriptions, product requirements, and engineering standards |
| `csharp-clean-code` | Modern C# syntax, readability, conventions, and clean code practices |
| `csharp-code-organization` | .NET solution layout, project boundaries, namespaces, and file placement |
| `git-commit` | Change grouping, commit hygiene, and Conventional Commits messages |
| `universal-coding-standards` | Language-agnostic quality, security, dependency, and engineering standards |

Install the collection through the skills CLI:

```bash
npx skills add YELANDAOKONG/Skills
```

**Primary technologies:** Markdown · Agent Skills

### 🧩 Individual Skills

<div align="center">

<a href="https://github.com/YELANDAOKONG/UniversalCodingStandardsSkill">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FUniversalCodingStandardsSkill&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="Universal Coding Standards Skill" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FUniversalCodingStandardsSkill&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/CSharpCleanCodeSkill">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCSharpCleanCodeSkill&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="C# Clean Code Skill" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCSharpCleanCodeSkill&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>
<a href="https://github.com/YELANDAOKONG/CSharpCodeOrganizationSkill">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCSharpCodeOrganizationSkill&theme=tokyonight&hide_border=true&title_color=C4B5FD&icon_color=F2B8D0" />
    <img width="49%" alt="C# Code Organization Skill" src="https://github-stats-extended.vercel.app/api/pin?username=YELANDAOKONG&repo=YELANDAOKONG%2FCSharpCodeOrganizationSkill&theme=default&hide_border=true&title_color=7864AC&icon_color=A75479&text_color=514762&bg_color=F5F1FC" />
  </picture>
</a>

</div>

#### [UniversalCodingStandardsSkill](https://github.com/YELANDAOKONG/UniversalCodingStandardsSkill)

Language-agnostic coding standards for AI-assisted software development.

- Dependency management and verification.
- Code quality and project conventions.
- Runtime communication and text clarity.
- Security constraints and safe coding practices.
- Development process and planning guidelines.

#### [CSharpCleanCodeSkill](https://github.com/YELANDAOKONG/CSharpCleanCodeSkill)

A comprehensive C# clean code and syntax-level conventions skill for AI coding agents.

- File-scoped namespaces and naming conventions.
- Nullable reference types and modern C# syntax.
- Pattern matching and collection expressions.
- Asynchronous programming conventions.
- Readability, maintainability, and code review guidelines.

#### [CSharpCodeOrganizationSkill](https://github.com/YELANDAOKONG/CSharpCodeOrganizationSkill)

A .NET project organization skill defining where code belongs and how it should be structured.

- Solution and project layout.
- Assembly and project boundaries.
- Namespace taxonomy and naming conventions.
- Folder hierarchy and file placement.
- Test project organization and mirrored source structures.

## 📊 Projects Overview

### 💎 Crystal Ecosystem

| Project | Category | Primary Tech |
| :--- | :--- | :--- |
| [Crystal](https://github.com/YELANDAOKONG/Crystal) | AI Foundation | C# / .NET 10 |
| [CrystalCode](https://github.com/YELANDAOKONG/CrystalCode) | Coding Agent | C# / .NET 11 |
| [CrystalCode.Web](https://github.com/YELANDAOKONG/CrystalCode.Web) | Web Client | TypeScript / Web |
| [CrystalCode.Defaults](https://github.com/YELANDAOKONG/CrystalCode.Defaults) | Model Catalog | JSON / Python |
| [CrystalCode.Scripts](https://github.com/YELANDAOKONG/CrystalCode.Scripts) | Distribution | Shell / PowerShell |
| [CrystalCode.Integrations.GitHub](https://github.com/YELANDAOKONG/CrystalCode.Integrations.GitHub) | GitHub Integration | C# / GitHub Actions |
| [CrystalCode.Plugins.Web](https://github.com/YELANDAOKONG/CrystalCode.Plugins.Web) | Agent Plugin | C# / .NET |

### 🐾 NekoSubscription Suite

| Project | Category | Primary Tech |
| :--- | :--- | :--- |
| [NekoSubscription](https://github.com/YELANDAOKONG/NekoSubscription) | Desktop Application | C# / Avalonia |
| [NekoSubscriptionWeb](https://github.com/YELANDAOKONG/NekoSubscriptionWeb) | Web Application | Vue / TypeScript |

### ⚒️ Anvil Ecosystem

| Project | Category | Primary Tech |
| :--- | :--- | :--- |
| [AnvilASM](https://github.com/YELANDAOKONG/AnvilASM) | Bytecode Library | C# / JVM |
| [AnvilMixin](https://github.com/YELANDAOKONG/AnvilMixin) | Bytecode Framework | C# / AnvilASM |
| [AnvilAPI](https://github.com/YELANDAOKONG/AnvilAPI) | Interop Library | C# / JNI |
| [AnvilExample](https://github.com/YELANDAOKONG/AnvilExample) | CLI / Example | C# / Spectre.Console |

### 🧩 Libraries & Frameworks

| Project | Category | Primary Tech |
| :--- | :--- | :--- |
| [HyperTAG](https://github.com/YELANDAOKONG/HyperTAG) | Serialization Library | C# |
| [OpenKnowledge2](https://github.com/YELANDAOKONG/OpenKnowledge2) | Learning Framework | C# / JSON |

### 🛠️ Utilities & Applications

| Project | Category | Primary Tech |
| :--- | :--- | :--- |
| [FcitxShiftToggle](https://github.com/YELANDAOKONG/FcitxShiftToggle) | Linux Utility | C# / Linux |
| [ChatTranslator](https://github.com/YELANDAOKONG/ChatTranslator) | Game Mod | Java / Mindustry |

### 🤖 Agent Skills

| Project | Category | Primary Tech |
| :--- | :--- | :--- |
| [Skills](https://github.com/YELANDAOKONG/Skills) | Skill Collection | Markdown |
| [UniversalCodingStandardsSkill](https://github.com/YELANDAOKONG/UniversalCodingStandardsSkill) | Agent Skill | Markdown |
| [CSharpCleanCodeSkill](https://github.com/YELANDAOKONG/CSharpCleanCodeSkill) | Agent Skill | Markdown / C# |
| [CSharpCodeOrganizationSkill](https://github.com/YELANDAOKONG/CSharpCodeOrganizationSkill) | Agent Skill | Markdown / .NET |

<div align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="./assets/footer-dark.svg"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="./assets/footer-light.svg"
    />
    <img
      width="100%"
      alt="Every little idea deserves a chance to grow. Made with love and a little cat magic."
      src="./assets/footer-light.svg"
    />
  </picture>

  <sub>Developed by <a href="https://github.com/YELANDAOKONG">夜空シズク · Yozora Shizuku</a> 🍥</sub>
</div>
