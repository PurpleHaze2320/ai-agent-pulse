# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-19 11:44 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.6** | 123.9k | 🚀 +567 | 120 | 10 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.8** | 159.7k | 🚀 +615 | 211 | today | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **79.7** | 62.0k | 🚀 +250 | 176 | today | `multi-agent` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **79.0** | 46.5k | 🚀 +269 | 107 | today | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.0** | 31.4k | 🚀 +201 | 298 | today | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.3** | 22.7k | 📈 +92 | 325 | 1 day ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.1** | 30.3k | 🚀 +122 | 2529 | 1 day ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.3** | 27.3k | 📈 +58 | 272 | 8 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.8** | 43.6k | 📈 +76 | 209 | today | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.7** | 21.8k | 🚀 +124 | 1794 | 2 mo ago | `structured` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.3** | 31.7k | 📈 +88 | 339 | today | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **66.0** | 5.1k | ↗️ +16 | 78 | today | `multi-agent` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.7** | 53.3k | 📈 +59 | 73 | 1 mo ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.6** | 28.9k | 📈 +23 | 52 | 10 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.8** | 39.6k | 📈 +85 | 42 | today | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **46.4** | 30.9k | 🚀 +104 | 23 | 2 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.1** | 25.8k | 📈 +45 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.1** | 62.0k | ↗️ +17 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.3** | 22.3k | 📈 +37 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.7)
- `enterprise`: **Semantic Kernel** (61.6)
- `experimental`: **Swarm** (10.3)
- `lightweight`: **Smolagents** (46.4)
- `memory`: **Letta** (30.1)
- `multi-agent`: **CrewAI** (79.7), **Agno** (68.8), **AG2** (66.0), **AutoGen** (28.1)
- `optimization`: **DSPy** (56.8)
- `orchestration`: **Claude Agent SDK** (85.8), **LangGraph** (79.0), **OpenAI Agents SDK** (79.0), **Google ADK** (75.3)
- `pipeline`: **Haystack** (71.3)
- `structured`: **PydanticAI** (67.7)
- `tooling`: **Composio** (67.3)
- `typescript`: **Mastra** (74.1)
- `web-agent`: **BrowserUse** (89.6)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 96.7 | 90.4 | 100 | 72.0 | 44.9 |
| **Claude Agent SDK** | 100 | 100.0 | 89.6 | 100 | 11.4 | 62.1 |
| **CrewAI** | 49.0 | 100.0 | 85.9 | 100 | 83.8 | 61.8 |
| **LangGraph** | 57.9 | 100.0 | 78.2 | 100 | 58.0 | 69.7 |
| **OpenAI Agents SDK** | 37.2 | 100.0 | 99.3 | 100 | 80.6 | 67.2 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.6
- **Fastest growing**: Claude Agent SDK gained +615 stars this week
- **Most active development**: Mastra with 2529 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — today
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — today
- **Agno** [`v3.3.5`](https://github.com/agno-agi/agno/releases/tag/v3.3.5) — today
- **Composio** [`@composio/cli@0.6.9-beta.651`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.9-beta.651) — today *(pre-release)*
- **Claude Agent SDK** [`v2.1.353`](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) — today
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — today
- **OpenAI Agents SDK** [`v0.28.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0) — today
- **LangGraph** [`1.3.5`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.5) — today
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 1 day ago
- **Google ADK** [`v1.40.0`](https://github.com/google/adk-python/releases/tag/v1.40.0) — 1 day ago

## 🚀 Running Locally

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/ai-agent-pulse.git
cd ai-agent-pulse

# Install dependencies
pip install -r requirements.txt

# Set your GitHub token (optional but recommended for higher rate limits)
export GITHUB_TOKEN=ghp_your_token_here

# Run the tracker
python tracker.py

# Generate the dashboard
python dashboard.py
```

## 📋 Adding a Framework

Edit `config.yaml` and add a new entry under `frameworks:`

```yaml
- name: MyFramework
  repo: owner/repo-name
  category: multi-agent
  description: A brief description
```

## ⚙️ How the Pulse Score Works

The Pulse Score (0–100) is a weighted composite of six signals:

| Signal | Weight | What It Measures |
|--------|--------|------------------|
| Star Velocity | 25% | 7-day and 30-day star growth rate |
| Release Freshness | 20% | Days since last release |
| Commit Activity | 20% | Commits in the last 4 weeks |
| Issue Health | 15% | Ratio of closed to total issues |
| Community | 10% | Total number of contributors |
| Fork Ratio | 10% | Forks relative to stars (engagement) |

---

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-19 11:44 UTC*