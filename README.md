# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-20 11:51 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.7** | 159.8k | 🚀 +663 | 128 | 1 day ago | `orchestration` |
| 2 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **84.9** | 123.9k | 🚀 +563 | 77 | 11 days ago | `web-agent` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **79.1** | 62.1k | 🚀 +237 | 148 | 1 day ago | `multi-agent` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **78.8** | 46.5k | 🚀 +266 | 102 | 1 day ago | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.6** | 31.4k | 🚀 +191 | 279 | 1 day ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.3** | 22.7k | 📈 +92 | 297 | 2 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.3** | 30.3k | 🚀 +133 | 1894 | 2 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.4** | 27.3k | 📈 +64 | 210 | 9 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.3** | 43.6k | 📈 +64 | 141 | 1 day ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.8** | 21.8k | 🚀 +132 | 1458 | 2 mo ago | `structured` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.2** | 31.7k | 📈 +87 | 246 | 1 day ago | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **63.1** | 5.1k | ↗️ +15 | 64 | 1 day ago | `multi-agent` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **62.7** | 53.3k | 📈 +55 | 59 | 1 mo ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.1** | 28.9k | 📈 +22 | 50 | 11 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.2** | 39.6k | 📈 +78 | 41 | 1 day ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **45.1** | 30.9k | 🚀 +101 | 18 | 3 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.1** | 25.8k | 📈 +48 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **27.7** | 62.0k | ↗️ +9 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.2** | 22.3k | 📈 +34 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (62.7)
- `enterprise`: **Semantic Kernel** (61.1)
- `experimental`: **Swarm** (10.2)
- `lightweight`: **Smolagents** (45.1)
- `memory`: **Letta** (30.1)
- `multi-agent`: **CrewAI** (79.1), **Agno** (68.3), **AG2** (63.1), **AutoGen** (27.7)
- `optimization`: **DSPy** (56.2)
- `orchestration`: **Claude Agent SDK** (85.7), **LangGraph** (78.8), **OpenAI Agents SDK** (78.6), **Google ADK** (75.3)
- `pipeline`: **Haystack** (71.4)
- `structured`: **PydanticAI** (67.8)
- `tooling`: **Composio** (67.2)
- `typescript`: **Mastra** (74.3)
- `web-agent`: **BrowserUse** (84.9)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **Claude Agent SDK** | 100 | 99.7 | 89.6 | 100 | 11.4 | 62.1 |
| **BrowserUse** | 100 | 96.3 | 90.3 | 77.0 | 72.0 | 44.9 |
| **CrewAI** | 47.4 | 99.7 | 85.4 | 100 | 83.8 | 61.8 |
| **LangGraph** | 57.4 | 99.7 | 78.3 | 100 | 58.0 | 69.7 |
| **OpenAI Agents SDK** | 36.0 | 99.7 | 99.4 | 100 | 80.6 | 67.3 |

## 💡 Key Insights

- **Hottest framework**: Claude Agent SDK with a Pulse Score of 85.7
- **Fastest growing**: Claude Agent SDK gained +663 stars this week
- **Most active development**: Mastra with 1894 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 1 day ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 1 day ago
- **Agno** [`v3.3.5`](https://github.com/agno-agi/agno/releases/tag/v3.3.5) — 1 day ago
- **Composio** [`@composio/cli@0.6.9-beta.651`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.9-beta.651) — 1 day ago *(pre-release)*
- **Claude Agent SDK** [`v2.1.353`](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) — 1 day ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 1 day ago
- **OpenAI Agents SDK** [`v0.28.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0) — 1 day ago
- **LangGraph** [`1.3.5`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.5) — 1 day ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 2 days ago
- **Google ADK** [`v1.40.0`](https://github.com/google/adk-python/releases/tag/v1.40.0) — 2 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-20 11:51 UTC*