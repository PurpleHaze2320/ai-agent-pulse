# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-12 21:52 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 123.3k | 🚀 +512 | 209 | 4 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.8** | 159.1k | 🚀 +882 | 254 | 1 day ago | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **82.6** | 46.2k | 🚀 +364 | 106 | today | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **80.0** | 61.8k | 🚀 +253 | 174 | 1 day ago | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.5** | 31.2k | 🚀 +113 | 263 | 3 days ago | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.9** | 30.2k | 🚀 +143 | 2525 | 2 days ago | `typescript` |
| 7 | [Google ADK](https://github.com/google/adk-python) | 🟢 **74.3** | 22.6k | 📈 +71 | 261 | 3 days ago | `orchestration` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.2** | 27.2k | 📈 +45 | 255 | 2 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.9** | 43.5k | 📈 +79 | 206 | 1 day ago | `multi-agent` |
| 10 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.8** | 31.6k | 🚀 +125 | 367 | 1 day ago | `tooling` |
| 11 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **67.9** | 5.1k | ↗️ +15 | 90 | 6 days ago | `multi-agent` |
| 12 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.8** | 21.7k | 🚀 +120 | 1589 | 2 mo ago | `structured` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.0** | 53.2k | 📈 +97 | 60 | 28 days ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.9** | 28.9k | 📈 +37 | 49 | 4 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **53.1** | 39.5k | 🚀 +119 | 28 | 1 mo ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **36.0** | 30.8k | 🚀 +120 | 32 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **31.4** | 25.7k | 📈 +70 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.8** | 62.0k | 📈 +23 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **12.1** | 22.3k | 📈 +89 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.0)
- `enterprise`: **Semantic Kernel** (61.9)
- `experimental`: **Swarm** (12.1)
- `lightweight`: **Smolagents** (36.0)
- `memory`: **Letta** (31.4)
- `multi-agent`: **CrewAI** (80.0), **Agno** (68.9), **AG2** (67.9), **AutoGen** (28.8)
- `optimization`: **DSPy** (53.1)
- `orchestration`: **Claude Agent SDK** (85.8), **LangGraph** (82.6), **OpenAI Agents SDK** (75.5), **Google ADK** (74.3)
- `pipeline`: **Haystack** (71.2)
- `structured`: **PydanticAI** (67.8)
- `tooling`: **Composio** (68.8)
- `typescript`: **Mastra** (74.9)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 98.7 | 90.8 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 99.7 | 89.4 | 100 | 11.4 | 63.2 |
| **LangGraph** | 71.7 | 100.0 | 79.6 | 100 | 58.0 | 69.5 |
| **CrewAI** | 50.1 | 99.7 | 88.8 | 100 | 80.8 | 61.5 |
| **OpenAI Agents SDK** | 23.8 | 99.0 | 99.6 | 100 | 80.6 | 67.0 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +882 stars this week
- **Most active development**: Mastra with 2525 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **LangGraph** [`1.3.3`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3) — today
- **Claude Agent SDK** [`v2.1.346`](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) — 1 day ago
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 1 day ago
- **Composio** [`@composio/cli@0.6.7-beta.631`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.7-beta.631) — 1 day ago *(pre-release)*
- **Agno** [`v3.3.3`](https://github.com/agno-agi/agno/releases/tag/v3.3.3) — 1 day ago
- **Haystack** [`v3.6.0`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0) — 2 days ago
- **Mastra** [`@mastra/core@1.89.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.89.0) — 2 days ago
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — 3 days ago
- **OpenAI Agents SDK** [`v1.0.0-alpha.6`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — 3 days ago *(pre-release)*
- **BrowserUse** [`1.0.12`](https://github.com/browser-use/browser-use/releases/tag/1.0.12) — 4 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-12 21:52 UTC*