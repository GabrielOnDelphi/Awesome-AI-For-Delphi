# Awesome AI for Delphi

A list of tools, libraries, MCP servers, and resources for using Claude Code with Delphi.

**Focus:** 
Open-source and actively maintained projects. Commercial tools are listed separately and clearly marked.

---

## Contents

- [Apps](#apps)
- [MCP Servers](#mcp-servers)
- [MCP Libraries](#mcp-libraries)
- [IDE Integration](#ide-integration)
- [Skills, Agents & Plugins](#skills-agents--plugins)
- [Cloud LLM API Wrappers](#cloud-llm-api-wrappers)
  - [Anthropic / Claude](#anthropic--claude)
  - [OpenAI](#openai)
  - [Google Gemini](#google-gemini)
  - [Mistral](#mistral)
  - [Groq](#groq)
  - [DeepSeek](#deepseek)
  - [Hugging Face](#hugging-face)
  - [Stability AI / Image Generation](#stability-ai--image-generation)
- [AI Frameworks (Delphi-native)](#ai-frameworks-delphi-native)
- [Local / Offline LLMs](#local--offline-llms)
- [Machine Learning & Neural Networks](#machine-learning--neural-networks)
- [ONNX & Model Inference](#onnx--model-inference)
- [Image Generation](#image-generation)
- [Community](#community)
- [Commercial Tools](#commercial-tools)


---

## MCP Servers

*MCP (Model Context Protocol) servers let Claude Code and Claude Desktop interact with Delphi tooling directly.*

* [Delphi-MCP-Server](https://github.com/GDKsoftware/Delphi-MCP-Server).  
Pure Delphi implementation. Listens on localhost:3000/mcp. Integrates with Claude Desktop, VS Code, Cursor, and Claude Code.  
`[Claude Code]` `[Claude Desktop]`

* [Delphi-LSP-MCP-Server](https://github.com/SkybuckFlying/Delphi-LSP-MCP-Server).  
Routes MCP calls to Embarcadero's `DelphiLSP.exe` for live code intelligence: go-to-definition, find references, symbol search. Requires valid Delphi license.  

* [Delphi RAG Lint (drag-lint)](https://github.com/Alexl-git/Delphi-RAG-Lint).  
Indexes a Delphi project (units, symbols, calls, `uses` lines) into a local SQLite database, so the AI asks "who calls X?" or "what breaks if I change X?" instead of grepping. Also a linter (625 rules, 161 auto-fixable) and a planner that breaks circular unit references. Pure Delphi, no cloud AI. Runs as CLI, LSP server, MCP server and RAD Studio 13 plugin. Early alpha (1.69.1-alpha): expect breaking changes. [Website](https://www.delphi-rag-lint.com).  
`[Claude Code]` `[RAD Studio 13]` `[Alpha]`

* [DPT — Delphi Processing Tools](https://github.com/WladiD/WDDelphiTools/tree/master/Projects/DPT).  
CLI "Swiss Army Knife" for Delphi with a standalone MCP server that **lets Claude Code run and debug your Delphi program end-to-end**. The `McpDebugger` exposes:
  - Start / stop / terminate debug sessions
  - Set, list, remove hardware breakpoints
  - Continue, step into, step over, async wait-until-paused
  - Inspect stack trace, registers, stack slots, stack memory, arbitrary memory, globals
  - Read disassembly

  Paired with the `AiSession` workflow engine for AI-driven code analysis (lint findings, style violations) and general build / CI-CD / IDE automation. Works standalone — does not require the RAD Studio IDE open. Actively maintained (v0.9, Apr 2026).  

* [Autopilot for Delphi](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi).  
Hands the controls of your **running** VCL/FMX app to the AI. The AI clicks the buttons, types into the edit boxes, reads the labels, reads and changes any published property, and takes screenshots. No human at the keyboard. It all happens in the background: Autopilot never moves your mouse, so you keep working while the AI tests your app.
  - Every control by its Delphi name (`frmMain.btnSave`), also controls with no window handle, like `TLabel` and `TSpeedButton`
  - A real MCP server, built in. No network port: a named pipe that only your own Windows user can open
  - Repeatable GUI tests with no AI: your DUnitX tests start the app, click, type and check the result with `Assert`
  - Not only testing: the AI can operate your program (bulk data entry, batch work, reproducing a bug report, proofreading the GUI)
  - Your app can give the AI its own commands (`RegisterAutopilotCommand`), and an IDE package lets the AI drive the Delphi 13 IDE itself

  Off in your Release build. Delphi 10.3 Rio to 13 Florence. Win32/Win64 (VCL and FMX), Android (FMX). Works with Claude Code, Kai, Claude Desktop, Cursor, Cline. No third-party dependencies. [Website](https://gabrielmoraru.com/autopilot).  
`[Claude Code]` `[VCL]` `[FMX]` `[Android]` `[Free]`

* [pastree-mcp](https://github.com/oskliar83/pastree-mcp).  
MCP server with a semantic index of a Delphi project group: references, callers, impact, rename, unit dependencies, compile. Pre-1.0.  
`[Claude Code]`

* [delphi-lookup](https://github.com/JavierusTk/delphi-lookup).  
Fast Delphi symbol search for AI agents, with an LSP server and an MCP adapter on top of DelphiLSP.  

* [AI-Delphi-compiler](https://github.com/GabrielOnDelphi/AI-Delphi-compiler).  
MSBuild wrapper that gives Claude Code compact JSON compiler results instead of long build logs. Runs PreBuild/PostBuild events, adds source context to each error.  
`[Claude Code]`

* [mcp-delphi](https://github.com/flydev-fr/mcp-delphi).  
MCP server that builds and cleans Delphi and Lazarus/FPC projects.  
`[Lazarus]`

* [Context4D](https://context4d.gdksoftware.com/).  
* [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.
Free online MCP fact server by GDK Software: checked Delphi idioms and traps, library catalog, compiling examples, RTL/VCL interface index.  
`[Claude Code]`

---

## MCP Libraries

*Build your own MCP server in Delphi. Commercial MCP libraries are listed under [Commercial Tools](#commercial-tools).*

* [mcp-server-delphi](https://github.com/danieleteti/mcp-server-delphi).  
MCP server library on DMVCFramework, by Daniele Teti: expose tools, resources and prompts through attributes and RTTI. stdio and HTTP transports.  

* [MCPConnect](https://github.com/delphi-blocks/MCPConnect).  
Attribute-driven framework for building MCP servers in Delphi, with its own JSON-RPC 2.0 library.  

---

## IDE Integration

*AI assistance built into or plugged into RAD Studio / Delphi IDE.*

* [RAD Studio 13 Smart CodeInsight — Claude Patch](https://blogs.embarcadero.com/rad-studio-13-smart-codeinsight-claude-patch-released/).  
Official Embarcadero GetIt patch adding Claude-powered code completion.  
`[RAD Studio 13]`

* [Delphi AI Developer](https://github.com/Code4Delphi/Delphi-AI-Developer).  
Open-source RAD Studio IDE plugin. Chat, code generation, and refactoring directly inside the IDE. Multi-provider: OpenAI, Gemini, Groq, Ollama.  

* [FusionAI](https://github.com/AliDehbansiahkarbon/FusionAI).  
IDE plugin, successor of ChatGPTWizard: ChatGPT, Gemini, Claude and offline Ollama inside the IDE. RAD Studio XE5 to 12.1.  

* [DelphiRefactoringLight](https://github.com/jaenicke/DelphiRefactoringLight).  
IDE refactorings built on DelphiLSP (rename, find references, extract method), plus an MCP bridge so AI agents can call them.  
`[Claude Code]`

* [StaticCodeAnalyser](https://github.com/nrodear/StaticCodeAnalyser).  
Static analysis plugin for Delphi 12 and 13: 218 rules, and a "Copy AI prompt" command that hands a finding to Claude. Pre-1.0.  

---

## Skills, Agents & Plugins

*Claude Code skills, agents, and standalone tools that enhance the Delphi + AI workflow.*

* [ClaudeCode TokenVampire](https://github.com/GabrielOnDelphi/ClaudeCode_TokenVampire).  
Real-time token consumption monitor for Claude Code's 5-hour rolling window. Offline tray app: per-hour bar charts (color-coded), cache hit rates, cost estimates, cache-tier expiration countdowns. Zero API calls — reads local usage logs only. Freeware.  
`[Claude Code]`

* [Claude-Tools-for-Delphi](https://github.com/GabrielOnDelphi/Claude-Tools-for-Delphi).  
Claude Code skills and agents for Delphi programmers: code review, compile, doc drift update, and more.  
`[Claude Code]`

* [delphi-ai-skills](https://github.com/danieleteti/delphi-ai-skills).  
Skills about the Delphi language, code smells, DMVCFramework, WebAPI and JSON-RPC, for Claude, Gemini, Cursor and Codex.  

* [delphiskills](https://github.com/svanas/delphiskills).  
Book-grounded skills for reviewing, writing, refactoring, testing and compiling Delphi 11+ code, for Claude Code or Codex.  
`[Claude Code]`

* [claude-delphi](https://github.com/gsut/claude-delphi).  
Hooks, sub-agents and Python tools for safely refactoring and debugging legacy Delphi VCL and SQL code with Claude Code.  
`[Claude Code]`

* [delphi-spec-kit](https://github.com/delphicleancode/delphi-spec-kit).  
Rules, skills and steering files for Delphi, ready for Claude, Cursor, Gemini and Kiro.  

* [claude-skills (vldg)](https://github.com/vldg/claude-skills).  
One skill: publishes a Delphi component on TMS Smart Setup, DPM and GetIt.  
`[Claude Code]`

---

## Apps

*Standalone AI applications built in Delphi.*

* [ChatGPT (HemulGM)](https://github.com/HemulGM/ChatGPT).  
Native ChatGPT client built in Delphi. Cross-platform: Windows, Mac, Android, iOS, Linux.  
`[FMX]`

---

## Cloud LLM API Wrappers

*Libraries for calling cloud AI APIs directly from Delphi. MaxiDonkey maintains a comprehensive family of wrappers covering most major providers.*

### Anthropic / Claude

* [DelphiAnthropic](https://github.com/MaxiDonkey/DelphiAnthropic).  
Full Anthropic SDK. All Claude models, vision, prompt caching, batch processing, tool use, MCP connector, streaming. 

### OpenAI

* [DelphiOpenAI](https://github.com/HemulGM/DelphiOpenAI).  
Most feature-complete OpenAI wrapper. ChatGPT, DALL-E, Whisper, embeddings, functions. Also supports DeepSeek, Azure OpenAI, YandexGPT, Ollama, GigaChat, Qwen via compatible endpoints.  

* [DelphiGenAI](https://github.com/MaxiDonkey/DelphiGenAI).  
MaxiDonkey's OpenAI wrapper. Covers GPT-5 series, vision, audio, SORA video generation, embeddings, and agentic workflows.  

* [openai-delphi](https://github.com/landgraf-dev/openai-delphi).  
OpenAI client for Delphi and Lazarus. Clean API surface, good Lazarus compat.  
`[Lazarus]`

### Google Gemini

* [DelphiGemini](https://github.com/MaxiDonkey/DelphiGemini).  
Google Gemini SDK. Chat, embeddings, code generation, vision, video/audio prompting, fine-tuning, caching.

* [Gemini4Delphi](https://github.com/delmardelima/Gemini4Delphi).  
Lightweight Gemini bridge.  

### Mistral

* [DelphiMistralAI](https://github.com/MaxiDonkey/DelphiMistralAI).  
Mistral text, vision, and audio models. Agentic conversations, embeddings, Codestral code generation, fine-tuning, batching, moderation.  

### Groq

* [DelphiGroqCloud](https://github.com/MaxiDonkey/DelphiGroqCloud).  
Groq LPU cloud API wrapper. Runs Meta, OpenAI, Mistral, and Google models at inference speeds. Chat, image analysis, audio transcription, tool use.  

### DeepSeek

* [DelphiDeepseek](https://github.com/MaxiDonkey/DelphiDeepseek).  
DeepSeek reasoning model wrapper. Also supports local LM Studio server.  

### Hugging Face

* [DelphiHuggingFace](https://github.com/MaxiDonkey/DelphiHuggingFace).  
Hugging Face Inference API. Object detection, text classification, sentiment analysis, image segmentation, speech-to-text, music generation.  

### Stability AI / Image Generation

* [DelphiStabilityAI](https://github.com/MaxiDonkey/DelphiStabilityAI).  
Stability.ai wrapper. Image generation, video generation, 3D generation, editing, and upscaling.  

---

## AI Frameworks (Delphi-native)

*Full AI application frameworks written in or targeting Delphi.*

* [MakerAI](https://github.com/gustavoeenriquez/MakerAi).  
Embedded framework for building AI-powered Delphi apps — drop components into your project, compile into the EXE. Provides:
  - **Vector RAG** — semantic + hybrid search over embeddings (HNSW + BM25), SQL-like `VQL` query language
  - **Graph RAG** — knowledge graph with `GQL` (Cypher-like) queries, shortest-path, hub detection
  - **Autonomous agents** — directed graphs of AI nodes run on a thread pool, with checkpoints and human-in-the-loop approval
  - **Universal LLM connector** — swap OpenAI / Claude / Gemini / Grok / Mistral / DeepSeek / Ollama at runtime without code changes
  - **Visual workflow builder** (demo 051) — drag-and-drop multi-agent orchestration with conditional routing and parallel fan-out
  - **MCP protocol** support

  Typical use case: ingest PDFs → vector search → route chunks to Claude → manual approval → final summary, all inside a single Delphi EXE. Delphi 10.4+ (limited), full support on newer versions. 
`[FPC]`

* [LlamaKit](https://github.com/gustavoeenriquez/LlamaKit).  
Local LLM inference via llama.cpp GGUF models. Compiled Windows DLLs + Delphi wrappers. Zero network, no API keys. By the MakerAI author.  

* [SmartCore AI Components Pack](https://blogs.embarcadero.com/introducing-the-smartcore-ai-components-pack/).  
Official Embarcadero AI components pack. Engine-agnostic AI connection component (OpenAI, Claude, Gemini, Ollama), request components for text / images / structured JSON, and direct UI control binding. Use cases: chatbots, image generation, translation, data analysis. **Not easily accessible** — distributed only through GetIt and requires RAD Studio 13.  
`[RAD Studio 13]` `[GetIt]`

---

## Local / Offline LLMs

*Run LLMs locally from Delphi — no cloud, no API keys.*

* [llama-cpp-delphi](https://github.com/Embarcadero/llama-cpp-delphi).  
Official Embarcadero llama.cpp binding. Run GGUF models locally.  

* [Dllama](https://github.com/tinyBigGAMES/Dllama).  
LLM inference via llama.cpp. Supports Ollama-compatible GGUF models: Llama, Mistral, Gemma, etc.  

---

## Machine Learning & Neural Networks

*Classical ML, neural networks, and training frameworks — not LLM-based.*

* [TensorFlow.Delphi](https://github.com/Pigrecos/TensorFlow.Delphi).  
Complete TensorFlow API binding. Build, train, and deploy ML models without leaving Pascal.  

* [TONNXRuntime](https://github.com/hshatti/TONNXRuntime).  
Microsoft ONNX Runtime bindings for FreePascal and Delphi. Run pre-trained ONNX models (classification, detection, NLP, etc.).  
`[Lazarus]`

---

## ONNX & Model Inference

*Run trained models locally via ONNX or other runtimes.*

* [Delphi-YOLO-ONNX-RuntimeWrapper](https://github.com/SoftacomCompany/Delphi-YOLO-ONNX-RuntimeWrapper).  
YOLO object detection via ONNX Runtime. Real-time bounding boxes on images and video.   

---

## Image Generation

*Stable Diffusion and generative image tools.*

* [DelphiStabilityAI](https://github.com/MaxiDonkey/DelphiStabilityAI).  
Stability.ai wrapper. Image generation, video generation, 3D generation, editing, and upscaling. (See [Stability AI / Image Generation](#stability-ai--image-generation) above for details.)  

* [DALL-E (HemulGM)](https://github.com/HemulGM/DALL-E).  
DALL-E image generation client for Delphi.  

* [Stable-Diffusion-Desktop-Client](https://github.com/FMXExpress/Stable-Diffusion-Desktop-Client).  
Cross-platform FMX desktop client for Stable Diffusion (Windows, macOS, Linux). Calls SD via REST API.  
`[FMX]`

---

## Community

* [Delphi-PRAXiS — AI & LLM discussions](https://en.delphipraxis.net/forum/43-ai-assisted-coding/).  
Community forum. Search "Claude", "AI", or "LLM" for ongoing threads on integrating AI into Delphi development.  

* [awesome-chatgpt (HemulGM)](https://github.com/HemulGM/awesome-chatgpt).  
General (non-Delphi) curated list of ChatGPT resources, tools, and projects. Useful background reading.  


---

## Commercial Tools

*Paid or source-available products. Clearly marked.*



* [Claude Code Training for Delphi Developers](https://training.gdksoftware.com/).  
Dedicated training by GDK Software. CLAUDE.md setup, MCP integration, Delphi-specific Claude Code workflows.  
`[Commercial]` `[Claude Code]`

* [nsoftware MCP SDK](https://www.nsoftware.com/mcpsdk).  
Components for building MCP servers and clients, event-driven, over stdio or HTTP. Also for C++Builder.  
`[Commercial]`

---

## Contributing

PRs welcome. Criteria:
- Must be AI-related AND Delphi/Pascal relevant
- Open-source highly preferred; commercial tools listed if uniquely valuable. Needs to clearly state so!!
- Dead projects (2+ years no updates) excluded unless irreplaceable
