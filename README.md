# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-05 15:25 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.0** | 122.8k | 🚀 +535 | 730 | 3 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.5** | 158.2k | 🚀 +827 | 267 | today | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.6** | 61.5k | 🚀 +200 | 166 | today | `multi-agent` |
| 4 | [Google ADK](https://github.com/google/adk-python) | 🟢 **77.4** | 22.6k | 🚀 +158 | 200 | 1 day ago | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **76.5** | 31.1k | 🚀 +147 | 167 | 1 day ago | `orchestration` |
| 6 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **75.7** | 45.9k | 🚀 +339 | 72 | 3 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.2** | 30.0k | 🚀 +149 | 2747 | 2 days ago | `typescript` |
| 8 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟢 **72.6** | 21.5k | 🚀 +112 | 1369 | today | `structured` |
| 9 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **69.9** | 5.1k | ↗️ +14 | 103 | 5 days ago | `multi-agent` |
| 10 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.7** | 27.2k | 📈 +43 | 261 | 25 days ago | `pipeline` |
| 11 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.6** | 43.4k | 📈 +69 | 198 | 3 days ago | `multi-agent` |
| 12 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.7** | 31.4k | 📈 +97 | 410 | today | `tooling` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **66.9** | 53.1k | 🚀 +101 | 67 | 21 days ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.3** | 28.8k | 📈 +26 | 47 | today | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **55.5** | 39.4k | 📈 +99 | 41 | 24 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **35.0** | 30.7k | 📈 +97 | 29 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.4** | 25.7k | 📈 +84 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.3** | 62.0k | 📉 +-1 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.4** | 22.2k | ↗️ +20 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (66.9)
- `enterprise`: **Semantic Kernel** (61.3)
- `experimental`: **Swarm** (9.4)
- `lightweight`: **Smolagents** (35.0)
- `memory`: **Letta** (32.4)
- `multi-agent`: **CrewAI** (77.6), **AG2** (69.9), **Agno** (68.6), **AutoGen** (28.3)
- `optimization`: **DSPy** (55.5)
- `orchestration`: **Claude Agent SDK** (85.5), **Google ADK** (77.4), **OpenAI Agents SDK** (76.5), **LangGraph** (75.7)
- `pipeline`: **Haystack** (69.7)
- `structured`: **PydanticAI** (72.6)
- `tooling`: **Composio** (67.7)
- `typescript`: **Mastra** (75.2)
- `web-agent`: **BrowserUse** (90.0)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 99.0 | 90.2 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 86.5 | 100 | 11.4 | 63.7 |
| **CrewAI** | 43.0 | 100.0 | 86.0 | 100 | 78.4 | 61.0 |
| **Google ADK** | 28.8 | 99.7 | 90.5 | 100 | 86.6 | 79.9 |
| **OpenAI Agents SDK** | 28.7 | 99.7 | 98.1 | 100 | 80.4 | 66.7 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.0
- **Fastest growing**: Claude Agent SDK gained +827 stars this week
- **Most active development**: Mastra with 2747 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.6-beta.610`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.6-beta.610) — today *(pre-release)*
- **CrewAI** [`1.15.50`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50) — today
- **PydanticAI** [`v2.79.0`](https://github.com/pydantic/pydantic-ai/releases/tag/v2.79.0) — today
- **Semantic Kernel** [`dotnet-1.83.0`](https://github.com/microsoft/semantic-kernel/releases/tag/dotnet-1.83.0) — today
- **Claude Agent SDK** [`v2.1.337`](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) — today
- **OpenAI Agents SDK** [`v1.0.0-alpha.4`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — 1 day ago *(pre-release)*
- **Google ADK** [`v2.16.0`](https://github.com/google/adk-python/releases/tag/v2.16.0) — 1 day ago
- **Mastra** [`@mastra/core@1.87.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.87.0) — 2 days ago
- **BrowserUse** [`1.0.11`](https://github.com/browser-use/browser-use/releases/tag/1.0.11) — 3 days ago
- **Agno** [`v3.3.0`](https://github.com/agno-agi/agno/releases/tag/v3.3.0) — 3 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-05 15:25 UTC*