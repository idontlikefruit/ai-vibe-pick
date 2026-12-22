<div align="center">

# 🤖 AI GitHub 知名项目技术选型统计

**统计 GitHub 知名 AI 项目的技术选型：类型 · 前后端 · 数据库 · LLM · 技术栈 tags**

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Projects](https://img.shields.io/badge/projects-142-blue.svg)
![Top100](https://img.shields.io/badge/Top--100_AI-32-orange.svg)
![Stars](https://img.shields.io/github/stars/idontlikefruit/ai-vibe-pick?style=social)
![Last Commit](https://img.shields.io/github/last-commit/idontlikefruit/ai-vibe-pick)
![Data](https://img.shields.io/badge/data%20as%20of-2026--12--22-brightgreen)

</div>

---

## 🧭 AI 技术选型助手（Skill）

> 告诉我你要做什么项目，我基于本仓库 **142 个真实 GitHub 项目（其中 AI 相关 72 个）** 的技术栈数据，给你一套有据可依的选型推荐（不凭空编造，每个推荐都引用真实项目）。

### 怎么用

**方式一（推荐）**：直接描述你的项目，例如：

> 我要做一个企业内部知识库问答平台，需要 RAG + 工作流编排，自托管，团队熟 Python，预计支持多租户。帮我选型。

我会自动调用 `tech-selection` skill，从 `data/projects-metadata.csv` 里筛同类项目（dify / langflow / FastGPT / Quivr …），给出「主语言 / 前端 / 后端 / 数据库 / LLM / 部署」推荐表 + 参考项目 + 替代方案 + 风险提示。

**方式二**：显式触发 `/tech-selection`，再补充项目描述。

### Skill 位置

- 定义文件：[`.claude/skills/tech-selection/SKILL.md`](.claude/skills/tech-selection/SKILL.md)
- 依赖数据：`data/projects-metadata.csv`（若不存在，先 `python3 scripts/upsert_metadata.py` 生成）
- 默认经验基线（数据验证过）：
  - LLM 应用平台 → `Next.js+React` / `Python(FastAPI/Flask)` / `PostgreSQL+Redis+向量库` / 多模型兼容 OpenAI（参考 dify、langflow、FastGPT、Flowise）
  - AI 聊天前端 → `Next.js+React`(LobeHub) 或 `SvelteKit`(Open WebUI)
  - 编程助手 → IDE 插件用 TypeScript(Continue)；自托管推理用 Rust(Tabby)；CLI 用 Python(Aider)
  - 高性能/基础设施 → Rust/Go/C++（ollama / vLLM / llama.cpp / Qdrant）

---

## 📑 目录

- [🧭 AI 技术选型助手（Skill）](#-ai-技术选型助手skill)
- [📊 全站历史总榜 Top-100 分析](#-全站历史总榜-top-100-分析)
- [🔥 Trending 今日热榜产品分析](#-trending-今日热榜产品分析)
- [🏷️ 技术栈 tags（新属性）](#️-技术栈-tags新属性)
- [📋 全部项目元数据（142 个）](#-全部项目元数据142-个)
- [📁 目录结构](#-目录结构)
- [📦 数据文件](#-数据文件)
- [🗺️ 采集字段](#️-采集字段)
- [📈 统计维度](#-统计维度)
- [🔧 采集流程](#-采集流程)

---

## 📊 全站历史总榜 Top-100 分析

> 来源：[EvanLi/Github-Ranking · Top-100-stars](https://github.com/EvanLi/Github-Ranking/blob/master/Top100/Top-100-stars.md) ｜ 采集：2026-12-22 ｜ 数据：[`data/top-100-stars.csv`](data/top-100-stars.csv) · [`data/source-top-100-stars.md`](data/source-top-100-stars.md)

**一句话结论**：GitHub 全站历史 Star 总榜前 100 里，**32 个是 AI / Agent 生态项目**。本次新增 `addyosmani/agent-skills`；移出 `microsoft/generative-ai-for-beginners`。

### 类别分布（人工分类，共 100）

| 类别 | 数量 | 占比 |
| :--- | ---: | ---: |
| 🤖 AI / Agent 生态 | 32 | 32% |
| 📚 学习资源 / Awesome / 书籍 | 23 | 23% |
| 🛠️ 工具 / 应用 / 其他 | 30 | 30% |
| 🧩 前端 / UI 框架 | 10 | 10% |
| ⚙️ 系统 / 运行时 / 语言 / 基础设施 | 5 | 5% |

### 主语言分布（精确）

| 语言 | 数量 | 语言 | 数量 |
| :--- | ---: | :--- | ---: |
| Python | 26 | C | 3 |
| TypeScript | 18 | C++ | 3 |
| 未标注 | 12 | HTML | 2 |
| JavaScript | 12 | Batchfile | 1 |
| Rust | 7 | Jupyter Notebook | 1 |
| Go | 5 | Dart | 1 |
| Shell | 4 | MDX | 1 |
| Markdown | 3 | Svelte | 1 |

<details open>
<summary><b>📎 展开查看全部 100 个项目（含 AI 相关标注 + 框架 tags）</b></summary>

| 榜号 | 项目 | ⭐ Stars | 主语言 | AI 相关 | 框架 tags | 简介 |
| :---: | :--- | ---: | :--- | :---: | :--- | :--- |
| 1 | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | 570,416 | Markdown | 否 | 教程 | Master programming by recreating your fav… |
| 2 | [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | 556,457 | 未标注 | 否 | Awesome 清单 | 😎 Awesome lists about all kinds of intere… |
| 3 | [morluto/rea](https://github.com/morluto/rea) | 506,954 | TypeScript | 否 | TypeScript | Reverse engineer anything, Reimagine ever… |
| 4 | [public-apis/public-apis](https://github.com/public-apis/public-apis) | 505,844 | Python | 否 | API 清单 | A collective list of free APIs |
| 5 | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 460,463 | TypeScript | 否 | React, Node.js | freeCodeCamp.org's open-source codebase a… |
| 6 | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 404,125 | Python | 否 | 书籍 | :books: Freely available programming books |
| 7 | [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,582 | TypeScript | 是 | TypeScript | The AI that really does things. Any OS. A… |
| 8 | [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | 381,028 | Python | 否 | 教程 | Learn how to design large-scale systems. … |
| 9 | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 374,269 | TypeScript | 否 | Next.js, React | Interactive roadmaps, guides and other ed… |
| 10 | [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) | 365,951 | 未标注 | 否 | 教程 | A complete computer science study plan to… |
| 11 | [mattpocock/skills](https://github.com/mattpocock/skills) | 354,784 | Shell | 是 | Shell, Claude Code | Skills for Real Engineers. Straight from … |
| 12 | [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 348,591 | 未标注 | 否 | Awesome 清单 | A list of Free Software network services … |
| 13 | [obra/superpowers](https://github.com/obra/superpowers) | 341,921 | Shell | 是 | Shell, Claude Code | An agentic skills framework & software de… |
| 14 | [vinta/awesome-python](https://github.com/vinta/awesome-python) | 341,612 | Python | 否 | Awesome 清单 | The definitive list that answers "I want … |
| 15 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 326,390 | JavaScript | 是 | JavaScript, Claude Code, Codex | The agent harness performance optimizatio… |
| 16 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 298,449 | TypeScript | 否 | TypeScript | DeepSeek Harness: Everything is a Plugin. |
| 17 | [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 291,978 | Python | 否 | 教程 | Curated list of project-based tutorials |
| 18 | [996icu/996.ICU](https://github.com/996icu/996.ICU) | 277,200 | 未标注 | 否 | 社会议题 | Repo for counting stars and contributing.… |
| 19 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275,256 | Python | 是 | Python | The agent that grows with you |
| 20 | [trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) | 267,839 | 未标注 | 否 | 清单 | A collection of inspiring lists, manuals,… |
| 21 | [torvalds/linux](https://github.com/torvalds/linux) | 257,522 | C | 否 | C, Linux 内核 | Linux kernel source tree |
| 22 | [react/react](https://github.com/react/react) | 251,544 | JavaScript | 否 | React | The library for web and native user inter… |
| 23 | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 242,489 | 未标注 | 是 | 未标注, Claude Code | A single CLAUDE.md file to improve Claude… |
| 24 | [anomalyco/opencode](https://github.com/anomalyco/opencode) | 235,124 | Rust | 是 | TypeScript, Node.js | The open source coding agent. |
| 25 | [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) | 226,912 | Python | 否 | Python, 算法 | All Algorithms implemented in Python |
| 26 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 222,793 | TypeScript | 是 | TypeScript, Next.js, Node.js | Firecrawl is the knowledge infrastructure… |
| 27 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 217,859 | JavaScript | 否 | JavaScript | Makes your AI agent think like the lazies… |
| 28 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 217,357 | Python | 否 | Python | A feature-rich command-line audio/video d… |
| 29 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | 214,907 | TypeScript | 是 | TypeScript, Vue 3, Vue Flow, Pr… | Fair-code workflow automation platform wi… |
| 30 | [ossu/computer-science](https://github.com/ossu/computer-science) | 213,871 | HTML | 否 | 教程 | 🎓 Path to a free self-taught education in… |
| 31 | [DigitalPlatDev/FreeDomain](https://github.com/DigitalPlatDev/FreeDomain) | 211,981 | Markdown | 否 | HTML | Free domain registration and practical DN… |
| 32 | [anthropics/skills](https://github.com/anthropics/skills) | 210,620 | Python | 是 | Python, Claude | Public repository for Agent Skills |
| 33 | [vuejs/vue](https://github.com/vuejs/vue) | 210,586 | TypeScript | 否 | Vue 2 | This is the repo for Vue 2. For Vue 3, go… |
| 34 | [massgravel/Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts) | 204,148 | Batchfile | 否 | Batchfile | Open-source Windows and Office activator … |
| 35 | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 203,414 | Python | 是 | Python | Python tool for converting files and offi… |
| 36 | [stablyai/orca](https://github.com/stablyai/orca) | 202,648 | TypeScript | 否 | TypeScript | Orca lets you run a fleet of bots with yo… |
| 37 | [avelino/awesome-go](https://github.com/avelino/awesome-go) | 201,021 | Go | 否 | Awesome 清单 | A curated list of awesome Go frameworks, … |
| 38 | [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | 200,287 | C++ | 是 | C, Python | An Open Source Machine Learning Framework… |
| 39 | [521xueweihan/HelloGitHub](https://github.com/521xueweihan/HelloGitHub) | 196,965 | Python | 否 | Python | :octocat: 分享 GitHub 上有趣、入门级的开源项目。Share in… |
| 40 | [trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) | 196,768 | JavaScript | 否 | JavaScript, 算法 | 📝 Algorithms and data structures implemen… |
| 41 | [microsoft/vscode](https://github.com/microsoft/vscode) | 194,615 | TypeScript | 否 | TypeScript, Electron | Visual Studio Code |
| 42 | [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) | 194,198 | Rust | 是 | Rust | An agent-managed museum exhibit, built in… |
| 43 | [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 191,468 | Shell | 否 | Shell, Zsh | 🙃 A delightful, community-driven framewor… |
| 44 | [ollama/ollama](https://github.com/ollama/ollama) | 190,992 | Go | 是 | Go, CLI, llama.cpp | Get up and running with Inkling, Kimi, GL… |
| 45 | [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,666 | Python | 是 | Python, Next.js, React, FastAPI… | AutoGPT gives you a team of AI experts fo… |
| 46 | [jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days) | 188,219 | Jupyter Notebook | 否 | Jupyter, Python | Python - 100天从新手到大师 |
| 47 | [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 186,729 | JavaScript | 否 | 面试 | :books: 技术面试必备基础知识、Leetcode、计算机操作系统、计算机网络… |
| 48 | [getify/You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS) | 184,828 | 未标注 | 否 | 书籍 | A book series (2 published editions) on t… |
| 49 | [flutter/flutter](https://github.com/flutter/flutter) | 181,755 | Dart | 否 | Dart, Flutter | Flutter makes it easy and fast to build b… |
| 50 | [f/prompts.chat](https://github.com/f/prompts.chat) | 180,495 | MDX | 是 | HTML, ChatGPT | f.k.a. Awesome ChatGPT Prompts. Share, di… |
| 51 | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 177,214 | Shell | 是 | Shell | A complete AI agency at your fingertips -… |
| 52 | [github/gitignore](https://github.com/github/gitignore) | 176,647 | 未标注 | 否 | 模板 | A collection of useful .gitignore templat… |
| 53 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,229 | JavaScript | 否 | Bootstrap, JavaScript | The most popular HTML, CSS, and JavaScrip… |
| 54 | [huggingface/transformers](https://github.com/huggingface/transformers) | 170,111 | Python | 是 | Python | 🤗 Transformers: the model-definition fram… |
| 55 | [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 166,564 | Rust | 否 | Tauri, TypeScript | A modern GUI client based on Tauri, desig… |
| 56 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 166,528 | Python | 是 | Claude Code, UI/UX, 设计技能 | An AI skill that provides design intellig… |
| 57 | [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 165,450 | Python | 是 | Python, Gradio, FastAPI, 本地文件, … | Stable Diffusion web UI |
| 58 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 163,657 | Python | 否 | Python | Turn any codebase, with its docs, SQL sch… |
| 59 | [langgenius/dify](https://github.com/langgenius/dify) | 163,490 | Python | 是 | TypeScript, Next.js, React, Tai… | Build Agentic workflows, RAG pipelines, w… |
| 60 | [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 163,029 | Rust | 是 | Rust, Web, Tauri, Claude, Codex… | A cross-platform desktop All-in-One assis… |
| 61 | [jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) | 162,957 | 未标注 | 否 | 清单 | Master the command line, in one page |
| 62 | [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,691 | Svelte | 是 | Python, SvelteKit, FastAPI, SQL… | User-friendly AI Interface (Supports Olla… |
| 63 | [anthropics/claude-code](https://github.com/anthropics/claude-code) | 160,050 | TypeScript | 是 | Python, Claude | Claude Code is an agentic coding tool tha… |
| 64 | [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) | 159,936 | JavaScript | 否 | Java, 面试 | 后端+AI 全栈面试指南，覆盖Java、Go、计算机基础、数据库、分布式、高并发、… |
| 65 | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 158,791 | C | 否 | C, Android | Display and control your Android device |
| 66 | [langflow-ai/langflow](https://github.com/langflow-ai/langflow) | 157,417 | Python | 是 | Python, React, FastAPI, SQLite,… | Langflow is a powerful tool for building … |
| 67 | [github/spec-kit](https://github.com/github/spec-kit) | 156,500 | Python | 是 | Python | 💫 Toolkit to help you get started with SD… |
| 68 | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 152,405 | Python | 是 | Python, TypeScript, 自定义节点编辑器, a… | The most powerful and modular diffusion m… |
| 69 | [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,059 | Python | 是 | Python | The agent engineering platform. |
| 70 | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 150,196 | Python | 否 | Python | 利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Genera… |
| 71 | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 148,833 | Python | 是 | Python | 100+ AI Agents, Agent Skills and RAG Apps… |
| 72 | [airbnb/javascript](https://github.com/airbnb/javascript) | 148,008 | JavaScript | 否 | JavaScript, 风格指南 | JavaScript Style Guide |
| 73 | [iptv-org/iptv](https://github.com/iptv-org/iptv) | 147,358 | TypeScript | 否 | TypeScript | Collection of publicly available IPTV cha… |
| 74 | [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) | 146,265 | HTML | 否 | 清单 | A list of SaaS, PaaS and IaaS offerings t… |
| 75 | [garrytan/gstack](https://github.com/garrytan/gstack) | 145,310 | TypeScript | 是 | TypeScript, Claude Code | Ship agent-written code you can trust: re… |
| 76 | [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | 145,258 | 未标注 | 是 | 未标注 | FULL Augment Code, Claude Code, Cluely, C… |
| 77 | [vercel/next.js](https://github.com/vercel/next.js) | 144,106 | JavaScript | 否 | Next.js, React, JavaScript | The React Framework |
| 78 | [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) | 144,067 | TypeScript | 否 | React, TypeScript | Curated coding interview preparation mate… |
| 79 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 143,918 | 未标注 | 否 | 未标注 | A collection of DESIGN.md files analysis … |
| 80 | [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 142,684 | C | 否 | C++, C# | Microsoft PowerToys is a collection of ut… |
| 81 | [ytdl-org/youtube-dl](https://github.com/ytdl-org/youtube-dl) | 141,831 | Python | 否 | Python | Command-line program to download videos f… |
| 82 | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,144 | C++ | 是 | C, C++, ggml | LLM inference in C/C++ |
| 83 | [openai/codex](https://github.com/openai/codex) | 139,546 | Rust | 否 | Rust | Coding agent that runs in your terminal |
| 84 | [golang/go](https://github.com/golang/go) | 138,413 | Go | 否 | Go | The Go programming language |
| 85 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 137,829 | TypeScript | 否 | React, TypeScript, Canvas | Virtual whiteboard for sketching hand-dra… |
| 86 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 136,813 | Rust | 否 | Rust, Flutter | An open-source remote desktop application… |
| 87 | [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) | 136,156 | Markdown | 否 | 算法 | Crack LeetCode, not only how, but also wh… |
| 88 | [krahets/hello-algo](https://github.com/krahets/hello-algo) | 133,479 | Python | 否 | Java, 算法 | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、En… |
| 89 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 133,382 | Python | 否 | Python | VoiceStudio is the open-source, fully-loc… |
| 90 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 132,124 | JavaScript | 否 | JavaScript | Agent skills that give coding agents tast… |
| 91 | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 131,253 | TypeScript | 否 | React, Radix UI, Tailwind | Composable, accessible components with th… |
| 92 | [Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code) | 129,803 | JavaScript | 否 | JavaScript | Coding articles to level up your developm… |
| 93 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 129,352 | Rust | 否 | Rust | The design vocabulary for your coding age… |
| 94 | [Hack-with-Github/Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) | 128,838 | 未标注 | 否 | Awesome 清单 | A collection of various awesome lists for… |
| 95 | [earendil-works/pi](https://github.com/earendil-works/pi) | 128,135 | TypeScript | 否 | TypeScript | AI agent toolkit: unified LLM API, agent … |
| 96 | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,103 | Go | 否 | Go | why use many token when few token do tric… |
| 97 | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 127,856 | Go | 否 | Go | Production-Grade Container Scheduling and… |
| 98 | [react/react-native](https://github.com/react/react-native) | 127,193 | C++ | 否 | React Native, C++ | A framework for building native applicati… |
| 99 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 126,999 | TypeScript | 否 | Python | TradingAgents: Towards Agentic Finance Re… |
| 100 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 126,102 | JavaScript | 否 | JavaScript | Production-grade engineering skills for A… |

</details>

### 本次更新变化

- **新进入 Top-100**：[`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills)
- **移出 Top-100**：[`microsoft/generative-ai-for-beginners`](https://github.com/microsoft/generative-ai-for-beginners)

---

## 🔥 Trending 今日热榜产品分析

> 来源：https://github.com/trending （全语言 daily）｜采集：2026-12-22 ｜ 数据：[`data/trending-daily.csv`](data/trending-daily.csv) · 完整分析：[`reports/trending-analysis.md`](reports/trending-analysis.md)

| 项目 | ⭐ Stars | 今日 ⭐ | 主语言 | AI 相关 | 框架 tags | 简介 |
| :--- | ---: | ---: | :--- | :---: | :--- | :--- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 7,286 | +3,282 | Python | 是 | Python | NVIDIA Open Computer Agent (NOCA): a co… |
| [google/GNM](https://github.com/google/GNM) | 7,713 | +2,300 | Python | 否 | Python, 3dmm, digital-human, gnm,… | An open ecosystem of parametric human m… |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 11,918 | +568 | C++ | 是 | C++, ai-infra, distributed-file-s… | A high-performance distributed file sys… |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 7,011 | +341 | Python | 是 | Python | Reverse engineer any website into a typ… |
| [google/skills](https://github.com/google/skills) | 26,536 | +109 | Python | 是 | Python, google, googlecloud, skil… | Agent Skills for Google products and te… |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 54,005 | +826 | Python | 是 | Python, agent-skills, agentic-ski… | 3,899+ reusable AI agent skills for Cla… |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 42,121 | +829 | Python | 是 | Python, ai-agent, algorithmic-tra… | "Vibe-Trading: Your Personal Trading Ag… |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | 12,263 | +1,024 | Python | 是 | Python, ai, llm-evaluation, llm-s… | the LLM vulnerability scanner |
| [google-research/harness2](https://github.com/google-research/harness2) | 31,996 | +941 | Python | 否 | Python | — |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,824 | +55 | Go | 是 | Go, AI, 代码审查 | Secure, fast, efficient, battle-tested … |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | 4,613 | +1,088 | TypeScript | 是 | TypeScript, agents, ai, cybersecu… | The #1 Open Source Pentest Harness |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 12,886 | +918 | HTML | 是 | HTML | Agent skills for designers and builders… |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 23,617 | +336 | Rust | 是 | Rust, ai, ai-agent, ai-coding-age… | High performance coding agent harness w… |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,255 | +16 | JavaScript | 否 | JavaScript, bootstrap, css, css-f… | The most popular HTML, CSS, and JavaScr… |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 166,736 | +415 | Python | 是 | Python, ai-skills, antigravity, c… | An AI skill that provides design intell… |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 12,929 | +803 | Rust | 是 | Rust, ai-notetaker, byok, gpui, l… | Open-source, local-first AI notepad for… |
| [earendil-works/pi](https://github.com/earendil-works/pi) | 128,305 | +310 | TypeScript | 是 | TypeScript | AI agent toolkit: unified LLM API, agen… |
| [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) | 7,239 | +110 | HTML | 是 | HTML, design, motion, motionskill… | UI motion agent, a library of 43+ craft… |
| [vitejs/vite](https://github.com/vitejs/vite) | 84,657 | +32 | TypeScript | 否 | TypeScript, build-tool, dev-serve… | Next generation frontend tooling. It's … |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 9,854 | +1,932 | TypeScript | 是 | TypeScript, agent-skills, claude-… | Cinematic launch films and motion desig… |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | 100,345 | +412 | Python | 是 | Python, ai, ai-deep-fake, ai-face… | real time face swap and one-click video… |

**产品分析**：今日热榜共 **21** 个项目，其中 AI 相关 **17 个（81%）**。新热点集中在：AI Agent 工程教程、代码知识图谱/MCP、异构 LLM 推理、Voice AI、Coding Agent、Computer Use 与 GenBI。

---

## 🏷️ 技术栈 tags（新属性）

每个项目新增 **`tags`** 字段，由 `primary_lang / frontend / backend / database / llm_runtime` 提炼归一，作为可筛选/可作徽章展示的属性。例：

> **Dify** → `Next.js` `React` `Tailwind` `Python` `Flask` `PostgreSQL`
> **n8n** → `TypeScript` `Vue 3` `Vue Flow` `PrimeVue` `Node.js` `PostgreSQL`

完整 tags 见 [`data/merged-ai-projects.csv`](data/merged-ai-projects.csv) 的 `tags` 列，卡片式展示见 [`reports/all-projects-metadata.md`](reports/all-projects-metadata.md)。

---

## 📋 全部项目元数据（142 个）

> 以 `full_name` 为主键 **upsert（更新或插入）** 合并三个来源：`projects.csv`(curated) + `top-100-stars.csv` + `trending-daily.csv` → 共 **142 个**，其中 AI 相关 72 个、Top-100 项目 100 个、今日 Trending 项目 21 个。
> 生成脚本：`python3 scripts/refresh_sources.py && python3 scripts/upsert_metadata.py && python3 scripts/generate_reports.py`（幂等，保留人工技术栈字段）。
> 每个项目一张完整元数据卡片见 [`reports/all-projects-metadata.md`](reports/all-projects-metadata.md)；Top-100 单独的完整卡片见 [`reports/top-100-metadata.md`](reports/top-100-metadata.md)。

<details>
<summary><b>📎 展开查看 56 个 AI 项目完整元数据宽表（含前后端/数据库/LLM，按 Star 降序）｜全部 142 个见 reports/all-projects-metadata.md</b></summary>

| # | 项目 | ⭐ | 榜号 | 平台 | 主语言 | 前端 | 后端 | 数据库 | LLM | License | 技术栈 tags | 来源 |
| :---: | :--- | ---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | [openclaw/openclaw](https://github.com/openclaw/openclaw) | 384,132 | 6 | AI 助手(跨平台) | TypeScri… | — | — | — | 多模型 | —(待补) | TypeScript | top100 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 261,160 | 14 | Agent Skill… | Shell | — | Shell | — | Claude Co… | —(待补) | Shell, Claude Code | top100 |
| 3 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 233,368 | 18 | Agent Skill… | JavaScri… | — | JavaScript | — | Claude Co… | —(待补) | JavaScript, Claude Code, Codex | top100 |
| 4 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 220,534 | 20 | Agent | Python | — | Python | — | 多模型 | —(待补) | Python | top100 |
| 5 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | 198,132 | 23 | Web(自托管/云) | TypeScri… | Vue 3 + V… | Node.js | SQLite/Post… | OpenAI/An… | NOASSER… | TypeScript, Vue 3, Vue Flow, … | curated+top100 |
| 6 | [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | 196,535 | 24 | Library | C++ | — | C++/Python(… | — | — | —(待补) | C, Python | top100 |
| 7 | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 196,327 | 26 | Agent Skill… | 未标注 | — | — | — | Claude Co… | —(待补) | 未标注, Claude Code | top100 |
| 8 | [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) | 194,912 | 27 | Agent(实验) | Rust | — | Rust | — | — | —(待补) | Rust | top100 |
| 9 | [anomalyco/opencode](https://github.com/anomalyco/opencode) | 189,708 | 28 | CLI/TUI | TypeScri… | — | TypeScript(… | — | 多模型 | —(待补) | TypeScript, Node.js | top100 |
| 10 | [mattpocock/skills](https://github.com/mattpocock/skills) | 188,444 | 31 | Agent Skill… | Shell | — | Shell | — | Claude Co… | —(待补) | Shell, Claude Code | top100 |
| 11 | [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 185,700 | 33 | Web + CLI | Python | Next.js(R… | Python(Fast… | PostgreSQL | 多模型 | NOASSER… | Python, Next.js, React, FastA… | curated+top100 |
| 12 | [ollama/ollama](https://github.com/ollama/ollama) | 176,951 | 41 | CLI/桌面/API | Go | —(CLI/原生桌… | Go | — | llama.cpp | MIT | Go, CLI, llama.cpp | curated+top100 |
| 13 | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 169,026 | 44 | CLI/Library | Python | — | Python(库) | — | — | —(待补) | Python | top100 |
| 14 | [f/prompts.chat](https://github.com/f/prompts.chat) | 166,364 | 46 | 网站(可自托管) | HTML | HTML | — | — | ChatGPT | —(待补) | HTML, ChatGPT | top100 |
| 15 | [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 164,278 | 47 | Web(自托管) | Python | Gradio | Python(Grad… | —(本地文件) | 本地推理 | AGPL-3.0 | Python, Gradio, FastAPI, 本地文件… | curated+top100 |
| 16 | [anthropics/skills](https://github.com/anthropics/skills) | 164,178 | 48 | Agent Skill… | Python | — | Python | — | Claude | —(待补) | Python, Claude | top100 |
| 17 | [huggingface/transformers](https://github.com/huggingface/transformers) | 163,010 | 49 | Library | Python | — | Python(库) | — | — | Apache-… | Python | curated+top100 |
| 18 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 156,506 | 52 | API/云/自托管 | TypeScri… | Next.js | Node.js | — | 多模型 | AGPL-3.0 | TypeScript, Next.js, Node.js | curated+top100 |
| 19 | [langflow-ai/langflow](https://github.com/langflow-ai/langflow) | 152,449 | 53 | Web(自托管/云) | Python | React | Python(Fast… | SQLite/Post… | 多模型 | MIT | Python, React, FastAPI, SQLit… | curated+top100 |
| 20 | [langgenius/dify](https://github.com/langgenius/dify) | 150,339 | 54 | Web(自托管/云) | TypeScri… | Next.js +… | Python(Flas… | PostgreSQL … | 多模型/兼容 Op… | NOASSER… | TypeScript, Next.js, React, T… | curated+top100 |
| 21 | [open-webui/open-webui](https://github.com/open-webui/open-webui) | 146,839 | 56 | Web(自托管/Doc… | Python | Svelte(Sv… | Python(Fast… | SQLite/Chro… | Ollama/Op… | NOASSER… | Python, SvelteKit, FastAPI, S… | curated+top100 |
| 22 | [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 142,636 | 58 | Library | Python | — | Python(库 含 … | — | 多模型/兼容 Op… | MIT | Python | curated+top100 |
| 23 | [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | 142,286 | 59 | 文档/合集 | 未标注 | — | — | — | — | —(待补) | 未标注 | top100 |
| 24 | [anthropics/claude-code](https://github.com/anthropics/claude-code) | 139,098 | 63 | CLI | Python | — | Python | — | Claude | —(待补) | Python, Claude | top100 |
| 25 | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 136,683 | 65 | Agent Skill… | Shell | — | Shell | — | 多模型 | —(待补) | Shell | top100 |
| 26 | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 127,686 | 74 | 示例库 | Python | — | Python | — | 多模型 | —(待补) | Python | top100 |
| 27 | [garrytan/gstack](https://github.com/garrytan/gstack) | 124,363 | 76 | Agent Skill… | TypeScri… | — | TypeScript | — | Claude Co… | —(待补) | TypeScript, Claude Code | top100 |
| 28 | [github/spec-kit](https://github.com/github/spec-kit) | 123,820 | 78 | CLI/Library | Python | — | Python(库) | — | 多模型 | —(待补) | Python | top100 |
| 29 | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 122,396 | 79 | Web(自托管) | Python | TypeScrip… | Python(aioh… | — | 本地推理 | GPL-3.0 | Python, TypeScript, 自定义节点编辑器,… | curated+top100 |
| 30 | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 121,691 | 81 | CLI/Library… | C++ | — | C/C++(内置 HT… | — | 自研 ggml | MIT | C, 内置 HTTP server, 自研 ggml | curated+top100 |
| 31 | [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 121,187 | 82 | 桌面(Tauri) | Rust | Web(Tauri) | Rust | — | Claude/Co… | —(待补) | Rust, Web, Tauri, Claude, Cod… | top100 |
| 32 | [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 113,498 | 91 | 教程 | Jupyter … | — | Jupyter | — | Azure Ope… | —(待补) | Jupyter Notebook, Jupyter, Az… | top100 |
| 33 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 110,134 | 94 | —(待补) | Python | — | — | — | — | —(待补) | Claude Code, UI/UX, 设计技能 | top100 |
| 34 | [openai/whisper](https://github.com/openai/whisper) | 105,689 | — | Library/CLI | Python | — | Python(库) | — | — | MIT | Python | curated |
| 35 | [vllm-project/vllm](https://github.com/vllm-project/vllm) | 87,249 | — | Library/Ser… | Python | — | Python(Fast… | — | 多模型 | Apache-… | Python, FastAPI OpenAI | curated |
| 36 | [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 82,207 | — | Web/CLI | Python | React | Python(运行时) | — | 多模型 | NOASSER… | Python | curated |
| 37 | [lobehub/lobehub](https://github.com/lobehub/lobehub) | 80,834 | — | Web(自托管) | TypeScri… | Next.js +… | Next.js Ser… | IndexedDB/服… | OpenAI/An… | NOASSER… | TypeScript | curated |
| 38 | [hiyouga/LlamaFactory](https://github.com/hiyouga/LlamaFactory) | 73,530 | — | Web/CLI | Python | Gradio | Python | — | 本地 | Apache-… | Python | curated |
| 39 | [binary-husky/gpt_academic](https://github.com/binary-husky/gpt_academic) | 71,140 | — | Web(自托管) | Python | Gradio | Python | — | 多模型 | GPL-3.0 | Python, Gradio | curated |
| 40 | [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter) | 67,318 | — | CLI | Rust | — | Rust | — | 多模型 | Apache-… | Rust | curated |
| 41 | [mem0ai/mem0](https://github.com/mem0ai/mem0) | 61,779 | — | Library/云 | TypeScri… | — | Python + TS… | PostgreSQL/… | 多模型 | Apache-… | TypeScript, Python, TS, Postg… | curated |
| 42 | [microsoft/autogen](https://github.com/microsoft/autogen) | 60,008 | — | Library | Python | —(AutoGen… | Python | — | 多模型 | CC-BY-4… | Python | curated |
| 43 | [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 56,185 | — | Library | Python | — | Python(库) | — | 多模型 | MIT | Python | curated |
| 44 | [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) | 54,949 | — | Web(自托管) | TypeScri… | React + M… | Node.js(Exp… | SQLite/Post… | LangChain… | NOASSER… | TypeScript, React, MUI, Node.… | curated |
| 45 | [run-llama/llama_index](https://github.com/run-llama/llama_index) | 51,130 | — | Library | Python | — | Python(库) | — | 多模型 | MIT | Python | curated |
| 46 | [Aider-AI/aider](https://github.com/Aider-AI/aider) | 47,715 | — | CLI | Python | — | Python(库) | — | 多模型 | Apache-… | Python | curated |
| 47 | [oobabooga/textgen](https://github.com/oobabooga/textgen) | 47,497 | — | Web/桌面 | Python | Gradio | Python | — | 本地 | AGPL-3.0 | Python | curated |
| 48 | [milvus-io/milvus](https://github.com/milvus-io/milvus) | 45,387 | — | Server/云 | Go | — | Go | — | — | Apache-… | Go | curated |
| 49 | [deepspeedai/DeepSpeed](https://github.com/deepspeedai/DeepSpeed) | 42,813 | — | Library | Python | — | Python(库) | — | — | Apache-… | Python | curated |
| 50 | [QuivrHQ/quivr](https://github.com/QuivrHQ/quivr) | 39,361 | — | Web(自托管/云) | Python | Next.js(R… | Python(Fast… | PostgreSQL … | 多模型 | NOASSER… | Python, Next.js, React, Verce… | curated |
| 51 | [continuedev/continue](https://github.com/continuedev/continue) | 35,125 | — | IDE 插件(VSCo… | TypeScri… | React(Web… | TypeScript(… | — | 多模型/本地 | Apache-… | TypeScript, React, WebView, N… | curated |
| 52 | [TabbyML/tabby](https://github.com/TabbyML/tabby) | 33,790 | — | Web/IDE 插件 | Rust | React | Rust | SQLite/Post… | 自托管模型 | NOASSER… | Rust, React, SQLite, PostgreS… | curated |
| 53 | [qdrant/qdrant](https://github.com/qdrant/qdrant) | 33,601 | — | Server/云 | Rust | — | Rust | — | — | Apache-… | Rust | curated |
| 54 | [SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern) | 31,181 | — | Web(自托管) | JavaScri… | 原生 JS/jQu… | Node.js(Exp… | — | OpenAI/本地 | AGPL-3.0 | JavaScript, 原生 JS, jQuery, No… | curated |
| 55 | [stanford-oval/storm](https://github.com/stanford-oval/storm) | 30,336 | — | Library/CLI | Python | — | Python(库) | — | 多模型 | MIT | Python | curated |
| 56 | [labring/FastGPT](https://github.com/labring/FastGPT) | 29,137 | — | Web(自托管/云) | TypeScri… | Next.js(R… | Node.js(Nex… | MongoDB + P… | 多模型 | NOASSER… | TypeScript, Next.js, React, M… | curated |
| 57 | [chroma-core/chroma](https://github.com/chroma-core/chroma) | 28,885 | — | Library/Ser… | Rust | — | Rust + Pyth… | — | — | Apache-… | Rust, Python | curated |

</details>

> ⚠️ top100 独有的 20 个项目（#1–4, #6–9, #12–14, #17, #22, #24–28, #31–32）部分技术栈字段为「—(待补)」，待逐个深度拆解。

---

## 📁 目录结构

```
ai-vibe-pick/
├── README.md                       # 本文件（GitHub 风格：徽章/TOC/折叠/全量元数据/Skill）
├── .claude/skills/tech-selection/  # AI 技术选型 Skill
│   └── SKILL.md
├── scripts/
│   └── upsert_metadata.py          # upsert 脚本(以 full_name 为主键更新或插入)
├── data/
│   ├── source-top-100-stars.md     # Top-100 原始榜单存档
│   ├── top-100-stars.csv           # Top-100 结构化(含 category/ai_related/tags)
│   ├── projects.csv                # 36 个 AI 项目技术选型
│   ├── merged-ai-projects.csv      # 合并去重 56 个(含 tags/source/rank_top100)
│   ├── trending-daily.csv         # Trending 今日热榜(21 个,含 ai_related/tags)
│   └── projects-metadata.csv      # ✅ 规范化元数据存储(142 个,upsert 生成)
└── reports/
    ├── summary.md                 # 36 个 AI 项目技术选型统计
    ├── merged-ai-projects.md      # 合并 56 个总表(含 tags 列)
    ├── trending-analysis.md       # Trending 今日热榜产品分析
    ├── top-100-metadata.md        # Top-100 完整元数据卡片(100 张)
    └── all-projects-metadata.md   # 全部 142 个项目元数据卡片
```

## 📦 数据文件

| 文件 | 说明 |
| :--- | :--- |
| [`data/projects-metadata.csv`](data/projects-metadata.csv) | ✅ **规范化元数据存储 142 个**，24 字段，upsert 生成（含 `tags`/`ai_related`/`rank_top100`/`trending_today`/`sources`） |
| [`scripts/refresh_sources.py`](scripts/refresh_sources.py) | 刷新 Top-100 / Trending / curated GitHub 易变字段，保留人工分类与技术栈 |
| [`scripts/upsert_metadata.py`](scripts/upsert_metadata.py) | upsert 三来源为 `projects-metadata.csv`（按 `full_name` 去重） |
| [`scripts/generate_reports.py`](scripts/generate_reports.py) | 根据数据重建 README 动态章节和元数据/Trending 报告 |
| [`.claude/skills/tech-selection/SKILL.md`](.claude/skills/tech-selection/SKILL.md) | 🧭 **AI 技术选型 Skill**：按项目描述 + 数据推荐栈 |
| [`reports/all-projects-metadata.md`](reports/all-projects-metadata.md) | **142 个项目完整元数据卡片**，每项一张 |
| [`reports/top-100-metadata.md`](reports/top-100-metadata.md) | Top-100 完整元数据卡片（100 张） |
| [`reports/merged-ai-projects.md`](reports/merged-ai-projects.md) | 合并 56 个总表（含技术栈 tags 列） |
| [`data/trending-daily.csv`](data/trending-daily.csv) | Trending 今日热榜 21 个（今日新增/总 star/语言/AI相关/tags） |
| [`reports/trending-analysis.md`](reports/trending-analysis.md) | Trending 产品分析（AI 浓度/Skills 生态/垂直 Agent） |
| [`reports/summary.md`](reports/summary.md) | 36 个 AI 项目选型统计 + 分布图表 + 选型建议 |
| [`data/top-100-stars.csv`](data/top-100-stars.csv) | 全站历史总榜 Top-100（rank/stars/forks/language/category/ai_related/tags） |
| [`data/merged-ai-projects.csv`](data/merged-ai-projects.csv) | 合并去重 56 个，19 字段 |
| [`data/projects.csv`](data/projects.csv) | 36 个 AI 项目 14 字段技术选型表 |

## 🗺️ 采集字段

| 字段 | 说明 |
| :--- | :--- |
| name | 项目名称 |
| repo / url | GitHub 仓库地址 |
| stars | Star 数（采集日期） |
| rank_top100 | 历史总榜榜号（未进总榜为空） |
| category | 类型（LLM 应用 / Agent 框架 / RAG / 编程助手 / 模型推理 等） |
| platform | 平台形态（Web / CLI / IDE 插件 / Library / Server / 桌面 …） |
| primary_lang / dev_langs | 主语言 / 开发语言 |
| frontend | 前端技术栈 |
| backend | 后端技术栈 |
| database | 数据库 / 存储 |
| llm_runtime | LLM / 推理后端 |
| **tags** | **技术栈标签（新增，可作徽章/筛选）** |
| license | 开源协议 |
| owner / company | 维护方 |
| source | 来源（curated / top100 / curated+top100） |
| description | 简介 |
| last_updated | 采集日期 |

## 📈 统计维度

- 项目类型分布 · 前端选型分布（React / Vue / Next.js / Svelte）· 后端语言分布（Python / Node / Go / Rust）
- 后端框架分布（FastAPI / Express / Flask）· 数据库选型 · LLM/推理后端 · **技术栈 tags Top-N**

## 🔧 采集流程

1. 拉取 GitHub API（star/语言/协议/描述）与 Trending 页面 HTML
2. 各来源打 `tags` 与 `ai_related` 标注
3. **upsert**：`python3 scripts/upsert_metadata.py` 以 `full_name` 为主键把三来源（projects/top-100/trending）更新或插入到 `data/projects-metadata.csv`（llama.cpp 别名处理；幂等不清空已有字段）
4. 在 `reports/` 输出统计报告与全量元数据卡片（142 + 100）
5. README GitHub 风格展示（徽章 / TOC / 折叠 / 对齐表格 / Skill 使用入口）
