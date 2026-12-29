# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-29 14:47 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.2** | 124.6k | 🚀 +528 | 113 | 20 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.4** | 160.9k | 🚀 +780 | 105 | 5 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **79.2** | 62.4k | 🚀 +245 | 166 | 1 day ago | `multi-agent` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **76.9** | 47.0k | 🚀 +327 | 79 | today | `orchestration` |
| 5 | [Google ADK](https://github.com/google/adk-python) | 🟢 **74.5** | 22.9k | 📈 +94 | 315 | 11 days ago | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **71.6** | 30.4k | 📈 +83 | 1887 | 11 days ago | `typescript` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.2** | 27.3k | 📈 +47 | 183 | 18 days ago | `pipeline` |
| 8 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **68.7** | 39.7k | 🚀 +117 | 101 | 10 days ago | `optimization` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.4** | 43.7k | 📈 +75 | 118 | 5 days ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.7** | 22.0k | 🚀 +134 | 1715 | 2 mo ago | `structured` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.4** | 31.8k | 📈 +98 | 141 | 1 day ago | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **63.9** | 5.2k | ↗️ +14 | 71 | 10 days ago | `multi-agent` |
| 13 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟡 **58.7** | 31.7k | 🚀 +186 | 0 | 5 days ago | `orchestration` |
| 14 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **53.7** | 53.4k | 📈 +67 | 14 | 1 mo ago | `data-agent` |
| 15 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **52.9** | 28.9k | 📈 +25 | 12 | 20 days ago | `enterprise` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **44.1** | 31.0k | 📈 +92 | 16 | 5 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.1** | 25.9k | 📈 +64 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **27.6** | 62.0k | ↗️ +1 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **11.0** | 22.4k | 📈 +53 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (53.7)
- `enterprise`: **Semantic Kernel** (52.9)
- `experimental`: **Swarm** (11.0)
- `lightweight`: **Smolagents** (44.1)
- `memory`: **Letta** (30.1)
- `multi-agent`: **CrewAI** (79.2), **Agno** (68.4), **AG2** (63.9), **AutoGen** (27.6)
- `optimization`: **DSPy** (68.7)
- `orchestration`: **Claude Agent SDK** (85.4), **LangGraph** (76.9), **Google ADK** (74.5), **OpenAI Agents SDK** (58.7)
- `pipeline`: **Haystack** (70.2)
- `structured`: **PydanticAI** (67.7)
- `tooling`: **Composio** (67.4)
- `typescript`: **Mastra** (71.6)
- `web-agent`: **BrowserUse** (89.2)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 93.3 | 92.5 | 100 | 72.0 | 45.0 |
| **Claude Agent SDK** | 100 | 98.3 | 89.6 | 100 | 11.4 | 61.9 |
| **CrewAI** | 49.7 | 99.7 | 81.3 | 100 | 84.4 | 62.2 |
| **LangGraph** | 66.7 | 100.0 | 77.8 | 79.0 | 58.0 | 69.9 |
| **Google ADK** | 19.8 | 96.3 | 89.4 | 100 | 87.4 | 81.5 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.2
- **Fastest growing**: Claude Agent SDK gained +780 stars this week
- **Most active development**: Mastra with 1887 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **LangGraph** [`checkpointpostgres==3.3.1`](https://github.com/langchain-ai/langgraph/releases/tag/checkpointpostgres==3.3.1) — today
- **Composio** [`@composio/cli@0.6.10-beta.659`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.659) — 1 day ago *(pre-release)*
- **CrewAI** [`1.15.56`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56) — 1 day ago
- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 5 days ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 5 days ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 5 days ago
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 5 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 10 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 10 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 11 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-29 14:47 UTC*