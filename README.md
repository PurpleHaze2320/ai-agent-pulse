# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-24 13:33 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.8** | 160.3k | 🚀 +795 | 140 | today | `orchestration` |
| 2 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **84.6** | 124.3k | 🚀 +522 | 77 | 15 days ago | `web-agent` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **79.9** | 46.7k | 🚀 +297 | 104 | 1 day ago | `orchestration` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.5** | 31.5k | 🚀 +206 | 390 | today | `orchestration` |
| 5 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.3** | 62.2k | 🚀 +224 | 193 | 5 days ago | `multi-agent` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.6** | 22.8k | 🚀 +110 | 340 | 6 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **73.6** | 30.4k | 🚀 +118 | 2534 | 6 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.2** | 27.3k | 📈 +66 | 237 | 13 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.9** | 43.6k | 📈 +79 | 173 | today | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.6** | 21.9k | 🚀 +157 | 1967 | 2 mo ago | `structured` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.1** | 31.7k | 🚀 +114 | 277 | today | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **65.6** | 5.2k | ↗️ +16 | 78 | 5 days ago | `multi-agent` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **64.5** | 53.4k | 🚀 +102 | 60 | 1 mo ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.7** | 28.9k | ↗️ +20 | 50 | 15 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **57.4** | 39.6k | 📈 +82 | 48 | 5 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **45.7** | 31.0k | 📈 +94 | 22 | today | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.3** | 25.8k | 📈 +60 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.7** | 62.0k | 📈 +34 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.4** | 22.4k | 📈 +36 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (64.5)
- `enterprise`: **Semantic Kernel** (60.7)
- `experimental`: **Swarm** (10.4)
- `lightweight`: **Smolagents** (45.7)
- `memory`: **Letta** (30.3)
- `multi-agent`: **CrewAI** (78.3), **Agno** (68.9), **AG2** (65.6), **AutoGen** (28.7)
- `optimization`: **DSPy** (57.4)
- `orchestration`: **Claude Agent SDK** (85.8), **LangGraph** (79.9), **OpenAI Agents SDK** (79.5), **Google ADK** (75.6)
- `pipeline`: **Haystack** (71.2)
- `structured`: **PydanticAI** (68.6)
- `tooling`: **Composio** (68.1)
- `typescript`: **Mastra** (73.6)
- `web-agent`: **BrowserUse** (84.6)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **Claude Agent SDK** | 100 | 100.0 | 89.5 | 100 | 11.4 | 62.0 |
| **BrowserUse** | 100 | 95.0 | 90.2 | 77.0 | 72.0 | 44.9 |
| **LangGraph** | 62.1 | 99.7 | 78.0 | 100 | 58.0 | 69.8 |
| **OpenAI Agents SDK** | 39.0 | 100.0 | 99.7 | 100 | 80.8 | 67.2 |
| **CrewAI** | 46.1 | 98.3 | 83.1 | 100 | 84.2 | 62.0 |

## 💡 Key Insights

- **Hottest framework**: Claude Agent SDK with a Pulse Score of 85.8
- **Fastest growing**: Claude Agent SDK gained +795 stars this week
- **Most active development**: Mastra with 2534 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — today
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — today
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — today
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — today
- **Composio** [`@composio/cli@0.6.10-beta.658`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.658) — today *(pre-release)*
- **LangGraph** [`1.3.6`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) — 1 day ago
- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 5 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 5 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 5 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 6 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-24 13:33 UTC*