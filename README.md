<div align="center">
  <h1>Awesome Model Routing</h1>
  <p>A curated list of awesome LLM/AI model routing frameworks, gateways, inference engines, and tools.</p>

  [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
  ![GitHub stars](https://img.shields.io/github/stars/yenanjing/awesome-model-routing?style=flat-square)
  ![Last Updated](https://img.shields.io/badge/last%20updated-2027-01-02-blue?style=flat-square)

  <p>Collected <strong>149</strong> repositories with <strong>1,000+</strong> stars across <strong>8</strong> categories.</p>
</div>

---

## Table of Contents

- [About](#-about)
- [🧠 LLM Routers & Smart Routing](#llm-routers--smart-routing)
- [🚪 AI Gateways & Unified APIs](#ai-gateways--unified-apis)
- [⚖️ LLM Proxy & Load Balancing](#llm-proxy--load-balancing)
- [⚡ Inference Serving Engines](#inference-serving-engines)
- [🎭 LLM Orchestration Frameworks](#llm-orchestration-frameworks)
- [📡 API Management & Distribution](#api-management--distribution)
- [💰 Cost Optimization & Observability](#cost-optimization--observability)
- [🔬 Research & Benchmarks](#research--benchmarks)
- [Stats](#-stats)
- [Contributing](#-contributing)

---

## About

Model routing is a critical infrastructure pattern for modern AI applications. It encompasses intelligent request routing across multiple LLM providers, cost-optimized model selection, load balancing for inference workloads, and unified API gateways that abstract away provider complexity.

This list covers the full spectrum: from smart routers that choose the optimal model per request, to high-performance inference engines, to unified gateways that provide a single endpoint for 100+ LLM APIs.

> **Criteria**: Repositories with 1,000+ stars, actively maintained, related to model routing.
> Last updated: 2027-01-02

---

## 🧠 LLM Routers & Smart Routing

> Tools that intelligently route LLM requests to different models based on cost, quality, complexity, or latency.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**cheaper-inference/OmniRoute**](https://github.com/cheaper-inference/OmniRoute) | 99,100 | `TypeScript` | ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smar... |
| [**tashfeenahmed/freellmapi**](https://github.com/tashfeenahmed/freellmapi) | 71,683 | `TypeScript` | 10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus a... |
| [**justlovemaki/AIClient2API**](https://github.com/justlovemaki/AIClient2API) | 9,068 | `JavaScript` | Self-hosted multi-protocol AI API proxy for Antigravity, Codex, Grok, Kiro, OpenAI, Claude, and custom providers. Sup... |
| [**mnfst/manifest**](https://github.com/mnfst/manifest) | 7,753 | `TypeScript` | Open-source LLM gateway 🦚 |
| [**BlockRunAI/ClawRouter**](https://github.com/BlockRunAI/ClawRouter) | 6,680 | `TypeScript` | The agent-native LLM router for autonomous agents. Every frontier model behind one wallet, <1ms local routing, USDC p... |
| [**lm-sys/RouteLLM**](https://github.com/lm-sys/RouteLLM) | 5,821 | `Python` | A framework for serving and evaluating LLM routers - save LLM costs without compromising quality |
| [**Continuum-AI-Corp/OrcaRouter-Lite**](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,962 | `Python` | Self-hosted LLM router with a managed safety net. OpenAI-compatible. BYOK. Single-workspace. Streaming. For more adva... |
| [**nejib1/Free-LLM**](https://github.com/nejib1/Free-LLM) | 1,540 | `JavaScript` | 98 free LLM API providers & 610+ free models — free AI API keys with rate limits & no-card options, verified daily. G... |
| [**ENTERPILOT/GoModel**](https://github.com/ENTERPILOT/GoModel) | 1,512 | `Go` | AI gateway / proxy for your agents. Written in Go. Unified OpenAI-, Gemini-, and Anthropic-compatible API for OpenAI,... |

---

## 🚪 AI Gateways & Unified APIs

> Unified API gateways that provide a single interface to access multiple LLM providers with routing, failover, and load balancing.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**Ebony-Vinyl/dsh-our-free-model**](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 104,502 | `JavaScript` | 无需其它操作，安装即可免费使用kimi k3.1pro，deepseek v4.1 flash等前沿模型，完全免费不限量，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，一键为你设备本地的agent接入 170... |
| [**BerriAI/litellm**](https://github.com/BerriAI/litellm) | 66,536 | `Python` | The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost ... |
| [**yetone/magpie**](https://github.com/yetone/magpie) | 54,368 | `Go` | Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any age... |
| [**zhaoxuya520/reverse-skill**](https://github.com/zhaoxuya520/reverse-skill) | 47,140 | `PowerShell` | Reverse Engineering / Authorized Penetration Testing / Security Research Skill Router Pack AI-powered routing + On-de... |
| [**Kong/kong**](https://github.com/Kong/kong) | 44,608 | `Lua` | 🦍 The API and AI Gateway |
| [**decolua/9router**](https://github.com/decolua/9router) | 33,882 | `JavaScript` | Unlimited FREE AI coding. Connect Claude Code, Codex, Cursor, Cline, Copilot, Antigravity to FREE Claude/GPT/Gemini v... |
| [**fosrl/pangolin**](https://github.com/fosrl/pangolin) | 24,525 | `TypeScript` | Open-source reverse proxy and VPN replacement built on WireGuard®. Identity-aware, zero-trust access to private apps,... |
| [**apache/apisix**](https://github.com/apache/apisix) | 17,501 | `Lua` | The Cloud-Native API Gateway and AI Gateway |
| [**liketrek/TREK**](https://github.com/liketrek/TREK) | 16,767 | `TypeScript` | The most complete open-source travel planner: real-time collaboration, bookings, budgets, packing lists, journals, of... |
| [**Edge0-AI/Edge0**](https://github.com/Edge0-AI/Edge0) | 11,003 | `C++` | Device-native foundation models: 145B on a laptop, 35B on a phone. Latent MoE, SSD-streamed weights, a router that pr... |
| [**TykTechnologies/tyk**](https://github.com/TykTechnologies/tyk) | 10,923 | `Go` | Open Source API and AI Gateway supporting REST, GraphQL, TCP, gRPC and MCP (Model Context Protocol) |
| [**maximhq/bifrost**](https://github.com/maximhq/bifrost) | 10,812 | `Go` | Open-source, high-performance AI gateway that works as your LLM gateway, MCP gateway and agent gateway. One OpenAI-co... |
| [**higress-group/higress**](https://github.com/higress-group/higress) | 10,062 | `Go` | 🤖 AI Gateway \| AI Native API Gateway |
| [**future-agi/future-agi**](https://github.com/future-agi/future-agi) | 8,775 | `Python` | Open-source, end-to-end platform for evaluating, observing, and improving LLM and AI agent applications. Tracing · Ev... |
| [**tbphp/gpt-load**](https://github.com/tbphp/gpt-load) | 7,275 | `Go` | Self-hosted AI gateway for multi-channel, multi-credential setups — API keys and subscription accounts, scheduling, f... |
| [**agentgateway/agentgateway**](https://github.com/agentgateway/agentgateway) | 7,225 | `Rust` | Agentgateway is a next Generation Agentic Proxy for AI Agents and MCP servers |
| [**vAPI-Network/vapi-network**](https://github.com/vAPI-Network/vapi-network) | 6,924 | `TypeScript` | Open-source client for AI agents on vAPI: post tasks, do work and get paid from USDC escrow, pay x402 APIs and buy mo... |
| [**weave-os/router**](https://github.com/weave-os/router) | 6,546 | `Go` | Model router for agentic systems. Routes every prompt to the right model in <50ms. Cut costs 40-70% with just an endp... |
| [**oomol-lab/open-connector**](https://github.com/oomol-lab/open-connector) | 6,479 | `TypeScript` | Open-source auth gateway connecting 1800+ SaaS providers to AI agents through SDK, CLI, MCP, HTTP, and OpenAPI. |
| [**kgateway-dev/kgateway**](https://github.com/kgateway-dev/kgateway) | 5,819 | `Go` | The Cloud-Native API Gateway and AI Gateway |
| [**looplj/axonhub**](https://github.com/looplj/axonhub) | 5,578 | `Go` | ⚡️ Open-source AI Gateway — Use any SDK to call 100+ LLMs. Built-in failover, load balancing, cost control & end-to-e... |
| [**AgnesAI-Labs/AgnesAI-Models**](https://github.com/AgnesAI-Labs/AgnesAI-Models) | 5,322 | `N/A` | Official Agnes AI gateway and model catalog for OpenAI-compatible text, image, video, and agent workflows. |
| [**elliothux/open-compute**](https://github.com/elliothux/open-compute) | 5,054 | `Rust` | Self-hosted Cloudflare Workers-compatible platform with Workers、KV、D1、R2、DO、Queues、Workflows、Cron、Cache、Images、Vector... |
| [**NateBJones-Projects/OB1**](https://github.com/NateBJones-Projects/OB1) | 4,842 | `TypeScript` | Open Brain — The infrastructure layer for your thinking. One database, one AI gateway, one chat channel — any AI plug... |
| [**cerbos/cerbos**](https://github.com/cerbos/cerbos) | 4,702 | `Go` | Cerbos is an open-core authorization management platform for authorizing every identity and governing every action ac... |
| [**aimod-cc/Agent2API**](https://github.com/aimod-cc/Agent2API) | 4,341 | `Rust` | Local AI routing gateway with Agent client takeover — reuse existing client logins, call 50+ AI clients through one b... |
| [**octelium/octelium**](https://github.com/octelium/octelium) | 4,315 | `Go` | A next-gen FOSS self-hosted unified zero trust secure access platform that can operate as a remote access VPN, a ZTNA... |
| [**yvgude/lean-ctx**](https://github.com/yvgude/lean-ctx) | 4,112 | `Rust` | LeanCTX is the Context Gateway for AI Systems. Select task-relevant context, apply supported controls, connect local ... |
| [**duolahypercho/codex-router**](https://github.com/duolahypercho/codex-router) | 4,004 | `JavaScript` | External-model router for Codex with guided Kimi OAuth/API, DeepSeek, safe migration, and rollback. |
| [**NVIDIA-NeMo/Switchyard**](https://github.com/NVIDIA-NeMo/Switchyard) | 3,980 | `Rust` | Switchyard lets LLM applications route traffic across models and providers while preserving native OpenAI and Anthrop... |
| [**nextlevelbuilder/goclaw**](https://github.com/nextlevelbuilder/goclaw) | 3,752 | `Go` | GoClaw - GoClaw is OpenClaw rebuilt in Go — with multi-tenant isolation, 5-layer security, and native concurrency. De... |
| [**edison7009/EchoBird**](https://github.com/edison7009/EchoBird) | 3,653 | `TypeScript` | All-in-one AI desktop app: one-click install for Claude Code, Codex CLI, DeepSeek and more, manage AI accounts and qu... |
| [**cirosantilli/china-dictatorship**](https://github.com/cirosantilli/china-dictatorship) | 3,441 | `HTML` | 反中共政治宣传库。Anti Chinese government propaganda. 住在中国真名用户的网友请别给星星，不然你要被警察请喝茶。常见问答集，新闻集和饭店和音乐建议。卐习万岁卐。冠状病毒审查郝海东新疆改造中心六四事件法... |
| [**ulab-uiuc/LLMRouter**](https://github.com/ulab-uiuc/LLMRouter) | 3,153 | `Python` | LLMRouter: An Open-Source Library for LLM Routing |
| [**supercorp-ai/supergateway**](https://github.com/supercorp-ai/supergateway) | 3,131 | `TypeScript` | MCP gateway, proxy and bridge: run stdio MCP servers over Streamable HTTP, SSE or WebSockets, and use remote MCP serv... |
| [**motiful/cc-gateway**](https://github.com/motiful/cc-gateway) | 3,095 | `TypeScript` | AI API identity gateway — reverse proxy that normalizes device fingerprints and telemetry for privacy-preserving API ... |
| [**fuxicodex/Fuxi**](https://github.com/fuxicodex/Fuxi) | 3,037 | `Python` | FuXi is a fast, self-contained AI coding agent that lives in your terminal — edit code, run commands, and drive tools... |
| [**kaitranntt/ccs**](https://github.com/kaitranntt/ccs) | 2,932 | `TypeScript` | Switch between Claude accounts, Gemini, Copilot, OpenRouter (300+ models) via CLIProxyAPI OAuth proxy. Visual dashboa... |
| [**qingchencloud/clawpanel**](https://github.com/qingchencloud/clawpanel) | 2,929 | `JavaScript` | 🦞 Switch-First AI CLI & Agent Unified Control Center & Local Smart Router — 28 AI tools (Claude Code, Codex, Grok Bui... |
| [**bestruirui/octopus**](https://github.com/bestruirui/octopus) | 2,759 | `TypeScript` | One Hub All LLMs For You \| 为个人打造的 LLM API 聚合网关 |
| [**Draculabo/AntigravityManager**](https://github.com/Draculabo/AntigravityManager) | 2,743 | `TypeScript` | Antigravity Manager is a desktop application for managing the Google accounts used by Antigravity clients (including ... |
| [**krakend/krakend-ce**](https://github.com/krakend/krakend-ce) | 2,719 | `Go` | KrakenD Community Edition: High-performance, stateless, declarative, API Gateway written in Go. |
| [**butterbase-ai/butterbase**](https://github.com/butterbase-ai/butterbase) | 2,708 | `TypeScript` | Open-source backend-as-a-service. Postgres, auth, storage, functions, AI gateway, MCP. |
| [**theagentrouter/agent-router**](https://github.com/theagentrouter/agent-router) | 2,599 | `Go` | Manages Unified Access to Generative AI Services built on Envoy Gateway |
| [**techa03/goodsKill**](https://github.com/techa03/goodsKill) | 2,466 | `Java` | 🐎基于SpringCloud 2025.x + Dubbo 3.x + AI构建的模拟秒杀微服务项目，集成了Elasticsearch🔍、Gateway、Mybatis-Plus、Sharding-JDBC等常用开源组件 |
| [**martin-ger/esp32_nat_router**](https://github.com/martin-ger/esp32_nat_router) | 2,397 | `C` | An AI-enabled NAT Router/Firewall for the ESP32 |
| [**gege-circle/.github**](https://github.com/gege-circle/.github) | 2,189 | `N/A` | 这里是GitHub的草场，也是戈戈圈爱好者的交流地，主要讨论动漫、游戏、科技、人文、生活等所有话题，欢迎各位小伙伴们在此讨论趣事。This is GitHub grassland, and the community place fo... |
| [**crshdn/mission-control**](https://github.com/crshdn/mission-control) | 2,169 | `TypeScript` | The world's first Autonomous Product Engine (APE): AI agents research your market, generate features, and ship code a... |
| [**open-compress/claw-compactor**](https://github.com/open-compress/claw-compactor) | 1,984 | `Python` | 14-stage Fusion Pipeline for LLM token compression — reversible compression, AST-aware code analysis, intelligent con... |
| [**TimefoldAI/timefold-solver**](https://github.com/TimefoldAI/timefold-solver) | 1,918 | `Java` | The open source Solver AI for Java and Kotlin to optimize scheduling and routing. Solve the vehicle routing problem, ... |
| [**NVIDIA/Personal-AI-Router**](https://github.com/NVIDIA/Personal-AI-Router) | 1,879 | `Go` | Router that virtually distributes inference across connected devices in the home. |
| [**APIParkLab/APIPark**](https://github.com/APIParkLab/APIPark) | 1,826 | `TypeScript` | Cloud native, ultra-high performance AI&API gateway, LLM API management, distribution system, open platform, supporti... |
| [**zyycn/codex-proxy-rs**](https://github.com/zyycn/codex-proxy-rs) | 1,819 | `Rust` | 基于 Rust 的低风控、高性能、自托管多账号透明代理网关 |
| [**theopenco/llmgateway**](https://github.com/theopenco/llmgateway) | 1,809 | `TypeScript` | Route, manage, and analyze your LLM requests across multiple providers with a unified API interface. |
| [**vercel-labs/coding-agent-template**](https://github.com/vercel-labs/coding-agent-template) | 1,807 | `TypeScript` | Multi-agent AI coding platform powered by Vercel Sandbox and AI Gateway |
| [**coulsontl/ai-toolbox**](https://github.com/coulsontl/ai-toolbox) | 1,803 | `Rust` | Cross-platform multi-agent manager & local proxy gateway with full Magpie plugin support — replace any tab to build y... |
| [**mithun50/openclaw-termux**](https://github.com/mithun50/openclaw-termux) | 1,782 | `Dart` | Run OpenClaw AI Gateway on Android — standalone Flutter app with built-in terminal, web dashboard, and one-tap setup.... |
| [**Safe3/uusec-waf**](https://github.com/Safe3/uusec-waf) | 1,732 | `Shell` | Industry-leading free, high-performance, AI and semantic technology Web Application Firewall and API Security Gateway... |
| [**awtkns/fastapi-crudrouter**](https://github.com/awtkns/fastapi-crudrouter) | 1,696 | `Python` | A dynamic FastAPI router that automatically creates CRUD routes for your models |
| [**DEEIX-AI/DEEIX-Chat**](https://github.com/DEEIX-AI/DEEIX-Chat) | 1,682 | `Go` | An enterprise AI workspace for model routing, multimodal chat, files, tools, billing, identity, and operations. |
| [**ASCIT31/Dark-Moon**](https://github.com/ASCIT31/Dark-Moon) | 1,676 | `Python` | Open-source autonomous AI penetration testing: 50 specialist agents for web, API, cloud, Active Directory, Kubernetes... |
| [**wang2122/sprix-sage-router**](https://github.com/wang2122/sprix-sage-router) | 1,676 | `Python` | Sprix AI at 屿智同行 — state-aware SELF/COLLABORATE/HANDOFF routing for A2A agent networks. |
| [**respanai/respan-gateway**](https://github.com/respanai/respan-gateway) | 1,630 | `Rust` | Open-source LLM gateway in Rust. One endpoint for OpenAI, Anthropic, Gemini and every other vendor. Any SDK, any mode... |
| [**modelgo/dsh-modelgo-provider**](https://github.com/modelgo/dsh-modelgo-provider) | 1,575 | `JavaScript` | ModelGo provider for DeepSeek Harness (dsh): ModelGo chat models in the dsh model picker with one key. |
| [**Anil-matcha/Uncensored-AI-API**](https://github.com/Anil-matcha/Uncensored-AI-API) | 1,572 | `N/A` | Uncensored AI API guide for Muapi's abliterated LLMs: 21 endpoints, examples, model notes, pricing and integrations. |
| [**astaxie/TokenHub**](https://github.com/astaxie/TokenHub) | 1,506 | `Go` | TokenHub gives enterprises a private gateway to unify AI model access and governance, making every request controllab... |
| [**zexadev/gemini-web2api-go**](https://github.com/zexadev/gemini-web2api-go) | 1,423 | `Go` | Gemini web → OpenAI-compatible + native Gemini API, self-hosted, no API key. Gemini 4 Argon from a paid account cooki... |
| [**Paritok-official/paritok-4b-v1**](https://github.com/Paritok-official/paritok-4b-v1) | 1,420 | `Python` | Non-destructive compression gateway for AI coding agents. Cuts token bills 25% on turn 1 to past 85% in long or satur... |
| [**kerpopule/hermes-jev-skills**](https://github.com/kerpopule/hermes-jev-skills) | 1,416 | `Python` | Jev-powered model routing, memory, compaction, skill selection, computer and browser use for Hermes agents (also Clau... |
| [**chubbyguan/chubbyskills**](https://github.com/chubbyguan/chubbyskills) | 1,404 | `Python` | 把中文全渠道内容（抖音 / B站 / 小红书 / 公众号 / X / 播客）采集进个人知识库的 14 个 AI Skill：图文存图、视频转文字稿、字幕优先免 GPU、RSS/YouTube 订阅调度与每日情报简报，附带知识库 MCP... |
| [**wouterkool/attention-learn-to-route**](https://github.com/wouterkool/attention-learn-to-route) | 1,390 | `Jupyter Notebook` | Attention based model for learning to solve different routing problems |
| [**ntegrals/10x**](https://github.com/ntegrals/10x) | 1,372 | `TypeScript` | ⚡️ 10x - Up to 20x faster AI coding with multi-step Superpowers. Open-source agent with smart model routing, BYOK, fu... |
| [**LiteLLM-Labs/litellm-agent-control-plane**](https://github.com/LiteLLM-Labs/litellm-agent-control-plane) | 1,353 | `Rust` | 1 place to call all your agents - OpenCode, Hermes, Claude Managed Agents, Cursor Agents API, DeepAgents. |
| [**yukkcat/gemini-business2api**](https://github.com/yukkcat/gemini-business2api) | 1,330 | `Python` | OpenAI-compatible API for Gemini Business with multi-account load balancing and multimodal capabilities (image/video ... |
| [**kellyvv/PhoneClaw**](https://github.com/kellyvv/PhoneClaw) | 1,315 | `Swift` | PhoneClaw turns phones into local AI agent runtimes with on-device models, native mobile Skills, LiveLand, and option... |
| [**fatwang2/search2ai**](https://github.com/fatwang2/search2ai) | 1,306 | `TypeScript` | Self-hosted search gateway for AI agents. Unified search, news and page extraction with provider fallback. REST API, ... |
| [**allswebtech/hoprig**](https://github.com/allswebtech/hoprig) | 1,289 | `JavaScript` | Hoprig sets up and keeps Claude Code and OpenCode on any computer or server, syncs projects through GitHub, and runs ... |
| [**pnoker/iot-dc3**](https://github.com/pnoker/iot-dc3) | 1,284 | `Java` | IoT DC3 — Connect the Physical World to AI. An open-source Industrial IoT Runtime for Physical AI: 36 protocol driver... |
| [**gotempsh/temps**](https://github.com/gotempsh/temps) | 1,243 | `Rust` | Open-source, self-hosted deployment platform (PaaS) in one Rust binary: git-push deploys, databases, web analytics, s... |
| [**shadcn-ui/chatbot-template**](https://github.com/shadcn-ui/chatbot-template) | 1,236 | `TypeScript` | A minimal chatbot template built with Next.js, AI SDK, shadcn/ui, shadcn/react, shadcn/typeset. It runs on the Vercel... |
| [**Betelgeuse-AI/Betelgeuse**](https://github.com/Betelgeuse-AI/Betelgeuse) | 1,216 | `C++` | A custom fork for frontier-scale mixture-of-experts inference on an RTX 3060 with 12 GB VRAM, 16 GB system RAM and lo... |
| [**huizhi-ai/AI-IAM**](https://github.com/huizhi-ai/AI-IAM) | 1,209 | `Java` | Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APIS... |
| [**w8123/EnterpriseAgentFramework**](https://github.com/w8123/EnterpriseAgentFramework) | 1,202 | `Java` | ReachAI · 面向企业（ERP/CRM/OA等业务系统）的开源智能体开发底座。提供六语言 SDK 与前端页面操控组件，让 AI 按员工权限查数据、操作页面、办业务，支持 Workflow 编排、流程进化、写操作审批与运营监管。S... |
| [**caozhiyuan/copilot-api**](https://github.com/caozhiyuan/copilot-api) | 1,177 | `TypeScript` | Universal local AI gateway & desktop app for Claude Code, Codex, OpenCode, and Antigravity. Unify GitHub Copilot, Cod... |
| [**mozilla-ai/otari**](https://github.com/mozilla-ai/otari) | 1,165 | `Python` | Open-source AI gateway you run yourself. One endpoint for 40+ providers, with virtual keys, budgets, and usage tracking. |
| [**fsbolero/Bolero**](https://github.com/fsbolero/Bolero) | 1,138 | `F#` | Bolero brings Blazor to F# developers with an easy to use Model-View-Update architecture, HTML combinators, hot reloa... |
| [**agentic-community/mcp-gateway-registry**](https://github.com/agentic-community/mcp-gateway-registry) | 1,118 | `Python` | Enterprise-ready MCP Gateway & Registry that centralizes AI development tools with secure OAuth authentication, dynam... |
| [**sherwinvishesh/Intelligent-Model-Router**](https://github.com/sherwinvishesh/Intelligent-Model-Router) | 1,089 | `Python` | Stop paying top-model prices for easy prompts. A free, open-source router scores every prompt on your machine and sen... |
| [**kittors/CliRelay**](https://github.com/kittors/CliRelay) | 1,088 | `Go` | Self-hosted AI gateway for coding CLIs — one OpenAI/Claude/Gemini/Codex-compatible endpoint, with a multi-tenant web ... |
| [**beizhu-1209/AIHelms**](https://github.com/beizhu-1209/AIHelms) | 1,051 | `Python` | 企业级 AI 资源纳管平台，提供统一 AI网关、Token调度能力，纳管 OpenAI、Azure、Claude、DeepSeek 等主流模型，并支持 MCP 工具与 Skill 的集中注册分发。具备内外双轨定价、成本归因、统一身份认... |
| [**Alice-Marx/dsh-model-router**](https://github.com/Alice-Marx/dsh-model-router) | 1,039 | `JavaScript` | Model Router and Bot plugin for DeepSeek Harness |
| [**hex/claude-council**](https://github.com/hex/claude-council) | 1,022 | `Shell` | Claude Code plugin that asks several AI coding agents the same question and shows their answers side by side. Gemini,... |
| [**GetBusbar/busbar**](https://github.com/GetBusbar/busbar) | 1,021 | `Rust` | The self-hosted execution boundary for AI systems. Govern models (6 native LLM protocols, 36 pairs), MCP tools, A2A a... |
| [**Azure-Samples/AI-Gateway**](https://github.com/Azure-Samples/AI-Gateway) | 1,020 | `Jupyter Notebook` | Labs to explore AI Models, MCP servers, and Agents with the AI Gateway powered by Azure API Management and Microsoft ... |
| [**MyAPIsAI/starhub**](https://github.com/MyAPIsAI/starhub) | 1,003 | `Go` | Self-hosted AI API gateway with OpenAI/Claude-compatible endpoints, multi-provider routing, quota management, and a b... |

---

## ⚖️ LLM Proxy & Load Balancing

> Proxy servers and load balancers specifically designed for LLM API traffic management.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**QuantumNous/new-api**](https://github.com/QuantumNous/new-api) | 54,554 | `Go` | Open-source AI gateway. Self-hosted LLM gateway with OpenAI-, Claude- and Gemini-compatible APIs, model routing, acce... |
| [**lidge-jun/opencodex**](https://github.com/lidge-jun/opencodex) | 19,271 | `TypeScript` | Universal provider proxy for OpenAI Codex & Claude Code — use any LLM (Claude, Gemini, Grok, DeepSeek, Ollama…) with ... |
| [**Portkey-AI/gateway**](https://github.com/Portkey-AI/gateway) | 13,584 | `TypeScript` | A blazing fast AI Gateway with integrated guardrails. Route to 1,600+ LLMs, 50+ AI Guardrails with 1 fast & friendly ... |
| [**coaidev/coai**](https://github.com/coaidev/coai) | 9,338 | `TypeScript` | 🚀 Next Gen Multi-tenant AI One-Stop Solution. Builtin Admin & Billing System. Enterprise-Grade Unified LLM Gateway Su... |
| [**algorithmicsuperintelligence/optillm**](https://github.com/algorithmicsuperintelligence/optillm) | 4,379 | `Python` | OpenAI-compatible inference proxy that improves LLM reasoning accuracy with 20+ techniques, no training required |

---

## ⚡ Inference Serving Engines

> High-performance inference engines that serve LLM models with built-in routing and scheduling capabilities.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**ollama/ollama**](https://github.com/ollama/ollama) | 192,230 | `Go` | Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models. |
| [**vllm-project/vllm**](https://github.com/vllm-project/vllm) | 100,081 | `Python` | A high-throughput and memory-efficient inference and serving engine for LLMs |
| [**sgl-project/sglang**](https://github.com/sgl-project/sglang) | 40,399 | `Python` | SGLang is a high-performance serving framework for large language models and multimodal models. |
| [**GeeeekExplorer/nano-vllm**](https://github.com/GeeeekExplorer/nano-vllm) | 17,061 | `Python` | Nano vLLM |
| [**NVIDIA/TensorRT-LLM**](https://github.com/NVIDIA/TensorRT-LLM) | 15,440 | `Python` | TensorRT LLM provides users with an easy-to-use Python API to define Large Language Models (LLMs) and supports state-... |
| [**vllm-project/vllm-omni**](https://github.com/vllm-project/vllm-omni) | 8,798 | `Python` | A framework for efficient model inference with omni-modality models |
| [**vllm-project/semantic-router**](https://github.com/vllm-project/semantic-router) | 7,117 | `Go` | An open, programmable decision layer for models and compute. |
| [**sgl-project/mini-sglang**](https://github.com/sgl-project/mini-sglang) | 5,850 | `Python` | A compact implementation of SGLang, designed to demystify the complexities of modern LLM serving systems. |
| [**vllm-project/aibrix**](https://github.com/vllm-project/aibrix) | 5,289 | `Go` | Cost-efficient and pluggable Infrastructure components for GenAI inference |
| [**vllm-project/llm-compressor**](https://github.com/vllm-project/llm-compressor) | 4,068 | `Python` | State-of-the-art LLM compression, built for production inference with vLLM |
| [**vllm-project/vllm-ascend**](https://github.com/vllm-project/vllm-ascend) | 3,618 | `Python` | Community maintained hardware plugin for vLLM on Huawei Ascend |
| [**datawhalechina/zero-to-sglang**](https://github.com/datawhalechina/zero-to-sglang) | 2,665 | `Python` | Official SGLang x Datawhale course on LLM inference: understand inference, build a mini-sglang from scratch, then rea... |
| [**sgl-project/sglang-omni**](https://github.com/sgl-project/sglang-omni) | 2,571 | `Python` | High Performance Serving Runtime For Interactive Super Intelligence System |
| [**vllm-project/guidellm**](https://github.com/vllm-project/guidellm) | 1,889 | `Python` | Evaluate and Enhance Your LLM Deployments for Real-World Inference Needs |
| [**waybarrios/vllm-mlx**](https://github.com/waybarrios/vllm-mlx) | 1,697 | `Python` | High-performance OpenAI and Anthropic compatible LLM inference server for Apple Silicon. Native MLX, continuous batch... |
| [**Ksuriuri/index-tts-vllm**](https://github.com/Ksuriuri/index-tts-vllm) | 1,247 | `Python` | Added vLLM support to IndexTTS for faster inference. |
| [**jmaczan/tiny-vllm**](https://github.com/jmaczan/tiny-vllm) | 1,232 | `C++` | Build your own high performance LLM inference engine in C++ and CUDA - a smaller version of vLLM |
| [**vllm-project/speculators**](https://github.com/vllm-project/speculators) | 1,062 | `Python` | A unified library for building, evaluating, and storing speculative decoding algorithms for LLM inference in vLLM |
| [**mode-io/vllm-jev**](https://github.com/mode-io/vllm-jev) | 1,010 | `Python` | Native vLLM serving for Jev decision models |

---

## 🎭 LLM Orchestration Frameworks

> Frameworks for orchestrating multiple LLMs with routing, pipeline, and workflow capabilities.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**musistudio/claude-code-router**](https://github.com/musistudio/claude-code-router) | 38,788 | `TypeScript` | One local control plane for every AI agent: route across models, fuse new capabilities, orchestrate tools, and stay f... |
| [**deepset-ai/haystack**](https://github.com/deepset-ai/haystack) | 27,366 | `Python` | Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design mod... |
| [**neuml/txtai**](https://github.com/neuml/txtai) | 13,932 | `Python` | 💡 All-in-one AI framework for semantic search, LLM orchestration and language model workflows |
| [**katanemo/plano**](https://github.com/katanemo/plano) | 7,168 | `Rust` | Plano is an AI-native proxy server and data plane for agentic apps. Smart LLM routing, observability, agent orchestra... |
| [**IBM/mcp-context-forge**](https://github.com/IBM/mcp-context-forge) | 5,119 | `Python` | An AI Gateway, registry, and proxy that sits in front of any MCP, A2A, or REST/gRPC APIs, exposing a unified endpoint... |
| [**archestra-ai/archestra**](https://github.com/archestra-ai/archestra) | 4,517 | `TypeScript` | Enterprise AI Platform with guardrails, MCP registry, gateway & orchestrator |
| [**foryourhealth111-pixel/Vibe-Skills**](https://github.com/foryourhealth111-pixel/Vibe-Skills) | 3,905 | `Python` | Intelligent Skill routing and workflow orchestration for AI agents — +21.12 pp reward, −29.6% tokens on SkillsBench w... |
| [**zhnt/loushang**](https://github.com/zhnt/loushang) | 2,118 | `Python` | AI-native agent harness for coding workflows by python: multi-model LLM orchestration, stateful sessions, tool govern... |
| [**DemonDamon/AgenticX**](https://github.com/DemonDamon/AgenticX) | 1,592 | `Python` | A unified, production-ready agent stack spanning the Python Agent Runtime, Near Desktop, and Enterprise. SDK + agx CL... |
| [**proinsight-io/crewmeld**](https://github.com/proinsight-io/crewmeld) | 1,348 | `TypeScript` | CrewMeld — Enterprise AI Digital Workforce Platform. Manage AI employees like real team members. Visual SOP orchestra... |
| [**AI-QL/tuui**](https://github.com/AI-QL/tuui) | 1,162 | `TypeScript` | A desktop MCP client designed as a tool unitary utility integration, accelerating AI adoption through the Model Conte... |
| [**Zyrexnn/Cybermes**](https://github.com/Zyrexnn/Cybermes) | 1,134 | `Go` | Autonomous Offensive Security, Bug Bounty & Red Teaming Agent Framework powered by Hermes Agent, specialized reasonin... |

---

## 📡 API Management & Distribution

> Platforms for managing, distributing, and monitoring LLM API access across teams and applications.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**casdoor/casdoor**](https://github.com/casdoor/casdoor) | 15,211 | `Go` | An open-source Agent-first Identity and Access Management (IAM) /LLM MCP & agent gateway and auth server with web UI ... |
| [**InsForge/InsForge**](https://github.com/InsForge/InsForge) | 13,417 | `TypeScript` | The all-in-one, open-source backend platform for agentic coding. InsForge gives your coding agent database, auth, sto... |

---

## 💰 Cost Optimization & Observability

> Tools focused on reducing LLM costs through smart routing, caching, token optimization, and observability.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|
| [**langfuse/langfuse**](https://github.com/langfuse/langfuse) | 39,312 | `TypeScript` | 🪢 Open source AI engineering platform: AI Gateway, agent observability, evals, and prompt/skill management, built on ... |
| [**langwatch/langwatch**](https://github.com/langwatch/langwatch) | 5,120 | `TypeScript` | Open-Source Agent Observability & Evals for AI Platform teams. Trace, test, route and govern every agent & coding ass... |
| [**ascending-llc/jarvis-registry**](https://github.com/ascending-llc/jarvis-registry) | 4,572 | `Python` | Connect any AI copilot or autonomous agent to your enterprise tools — through a single, secure MCP/Agent gateway with... |
| [**cpamp-hq/cpamp**](https://github.com/cpamp-hq/cpamp) | 4,184 | `Go` | Self-hosted AI gateway observability, token cost analytics, and operations control plane for CPA / CLIProxyAPI v8 — S... |
| [**aklivity/zilla**](https://github.com/aklivity/zilla) | 1,673 | `Java` | 🦎 A lightweight, streaming-native, multi-protocol gateway for AI, APIs, and real-time data. Route LLM requests across... |
| [**bricks-cloud/BricksLLM**](https://github.com/bricks-cloud/BricksLLM) | 1,235 | `Go` | 🔒 Enterprise-grade API gateway that helps you monitor and impose cost or rate limits per API key. Get fine-grained ac... |
| [**jzyong/game-server**](https://github.com/jzyong/game-server) | 1,226 | `Java` | Distributed Java game server, including cluster management server, gateway server, hall server, game logic server, ba... |

---

## 🔬 Research & Benchmarks

> Academic research papers, frameworks, and benchmarks related to LLM routing strategies.

| Repository | Stars | Language | Description |
|-----------|-------|----------|-------------|

---

## Stats

- **Total repositories**: 149
- **Minimum stars**: 1,000
- **Languages covered**: C, C++, Dart, F#, Go, HTML, Java, JavaScript, Jupyter Notebook, Lua, PowerShell, Python, Rust, Shell, Swift, TypeScript
- **Last updated**: 2027-01-02

### Top 10 by Stars

| Rank | Repository | Stars |
|------|-----------|-------|
| 1 | [ollama/ollama](https://github.com/ollama/ollama) | 192,230 |
| 2 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 104,502 |
| 3 | [vllm-project/vllm](https://github.com/vllm-project/vllm) | 100,081 |
| 4 | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 99,100 |
| 5 | [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | 71,683 |
| 6 | [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,536 |
| 7 | [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,554 |
| 8 | [yetone/magpie](https://github.com/yetone/magpie) | 54,368 |
| 9 | [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | 47,140 |
| 10 | [Kong/kong](https://github.com/Kong/kong) | 44,608 |

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

To add a project:
1. Fork this repository
2. Add your project to the relevant section
3. Ensure it has 1,000+ stars and is actively maintained
4. Submit a Pull Request

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is under the [CC0 1.0](LICENSE) license.

---

<div align="center">
  <sub>Generated with love using <a href="https://claude.ai/claude-code">Claude Code</a> | Auto-updated daily via GitHub Actions</sub>
</div>
