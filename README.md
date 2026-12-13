# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-13 21:08 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 123.4k | 🚀 +501 | 114 | 4 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.8** | 159.2k | 🚀 +861 | 171 | 2 days ago | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **80.9** | 46.3k | 🚀 +360 | 93 | 1 day ago | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **80.3** | 61.8k | 🚀 +261 | 121 | 2 days ago | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **76.2** | 31.2k | 🚀 +136 | 241 | 4 days ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **74.4** | 22.7k | 📈 +75 | 196 | 4 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.2** | 30.2k | 🚀 +128 | 1955 | 3 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.1** | 27.2k | 📈 +45 | 204 | 3 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **69.0** | 43.5k | 📈 +82 | 180 | 2 days ago | `multi-agent` |
| 10 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.6** | 31.6k | 🚀 +117 | 284 | today | `tooling` |
| 11 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.9** | 21.7k | 🚀 +126 | 1318 | 2 mo ago | `structured` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **64.7** | 53.3k | 📈 +90 | 60 | 29 days ago | `data-agent` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.1** | 28.9k | 📈 +33 | 46 | 5 days ago | `enterprise` |
| 14 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **52.8** | 39.5k | 🚀 +121 | 26 | 1 mo ago | `optimization` |
| 15 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **50.3** | 5.1k | ↗️ +15 | 0 | today | `multi-agent` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **32.4** | 30.8k | 🚀 +117 | 15 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **31.2** | 25.7k | 📈 +65 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **29.0** | 62.0k | 📈 +30 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **12.3** | 22.3k | 📈 +94 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (64.7)
- `enterprise`: **Semantic Kernel** (61.1)
- `experimental`: **Swarm** (12.3)
- `lightweight`: **Smolagents** (32.4)
- `memory`: **Letta** (31.2)
- `multi-agent`: **CrewAI** (80.3), **Agno** (69.0), **AG2** (50.3), **AutoGen** (29.0)
- `optimization`: **DSPy** (52.8)
- `orchestration`: **Claude Agent SDK** (85.8), **LangGraph** (80.9), **OpenAI Agents SDK** (76.2), **Google ADK** (74.4)
- `pipeline`: **Haystack** (71.1)
- `structured`: **PydanticAI** (67.9)
- `tooling`: **Composio** (68.6)
- `typescript`: **Mastra** (74.2)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 98.7 | 90.9 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 99.3 | 89.8 | 100 | 11.4 | 63.2 |
| **LangGraph** | 71.0 | 99.7 | 79.0 | 93.0 | 58.0 | 69.5 |
| **CrewAI** | 51.3 | 99.3 | 88.9 | 100 | 80.8 | 61.5 |
| **OpenAI Agents SDK** | 27.4 | 98.7 | 99.2 | 100 | 80.6 | 67.1 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +861 stars this week
- **Most active development**: Mastra with 1955 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **AG2** [`v1.4.2`](https://github.com/ag2ai/ag2/releases/tag/v1.4.2) — today
- **Composio** [`@composio/cli@0.6.7-beta.632`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.7-beta.632) — today *(pre-release)*
- **LangGraph** [`1.3.3`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3) — 1 day ago
- **Claude Agent SDK** [`v2.1.346`](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) — 2 days ago
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 2 days ago
- **Agno** [`v3.3.3`](https://github.com/agno-agi/agno/releases/tag/v3.3.3) — 2 days ago
- **Haystack** [`v3.6.0`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0) — 3 days ago
- **Mastra** [`@mastra/core@1.89.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.89.0) — 3 days ago
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — 4 days ago
- **OpenAI Agents SDK** [`v1.0.0-alpha.6`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — 4 days ago *(pre-release)*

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-13 21:08 UTC*