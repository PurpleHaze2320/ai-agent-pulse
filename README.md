# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-04 14:34 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 122.7k | 🚀 +518 | 730 | 1 day ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.4** | 158.1k | 🚀 +785 | 260 | today | `orchestration` |
| 3 | [Google ADK](https://github.com/google/adk-python) | 🟢 **77.6** | 22.5k | 🚀 +164 | 194 | today | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **76.8** | 61.5k | 🚀 +175 | 162 | today | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **76.2** | 31.0k | 🚀 +134 | 163 | today | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.4** | 30.0k | 🚀 +151 | 2666 | 1 day ago | `typescript` |
| 7 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **74.1** | 45.8k | 🚀 +309 | 69 | 2 days ago | `orchestration` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.1** | 27.2k | 📈 +52 | 257 | 24 days ago | `pipeline` |
| 9 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **69.9** | 5.1k | ↗️ +14 | 101 | 4 days ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.8** | 21.5k | 🚀 +116 | 1310 | 1 mo ago | `structured` |
| 11 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.7** | 43.4k | 📈 +68 | 192 | 2 days ago | `multi-agent` |
| 12 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.0** | 31.4k | 🚀 +105 | 403 | today | `tooling` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **67.4** | 53.1k | 🚀 +112 | 67 | 20 days ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **58.8** | 28.8k | 📈 +22 | 44 | 27 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.0** | 39.4k | 🚀 +110 | 41 | 23 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **34.4** | 30.7k | 📈 +96 | 26 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.5** | 25.7k | 📈 +84 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.1** | 62.0k | 📉 +-8 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.4** | 22.2k | ↗️ +20 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (67.4)
- `enterprise`: **Semantic Kernel** (58.8)
- `experimental`: **Swarm** (9.4)
- `lightweight`: **Smolagents** (34.4)
- `memory`: **Letta** (32.5)
- `multi-agent`: **CrewAI** (76.8), **AG2** (69.9), **Agno** (68.7), **AutoGen** (28.1)
- `optimization`: **DSPy** (56.0)
- `orchestration`: **Claude Agent SDK** (85.4), **Google ADK** (77.6), **OpenAI Agents SDK** (76.2), **LangGraph** (74.1)
- `pipeline`: **Haystack** (70.1)
- `structured`: **PydanticAI** (68.8)
- `tooling`: **Composio** (68.0)
- `typescript`: **Mastra** (75.4)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 99.7 | 90.1 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 86.1 | 100 | 11.4 | 63.7 |
| **Google ADK** | 29.5 | 100.0 | 90.7 | 100 | 86.6 | 79.8 |
| **CrewAI** | 39.7 | 100.0 | 86.2 | 100 | 78.4 | 61.0 |
| **OpenAI Agents SDK** | 26.9 | 100.0 | 98.4 | 100 | 80.4 | 66.7 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +785 stars this week
- **Most active development**: Mastra with 2666 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **OpenAI Agents SDK** [`v1.0.0-alpha.4`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — today *(pre-release)*
- **CrewAI** [`1.15.49`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49) — today
- **Claude Agent SDK** [`v2.1.336`](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) — today
- **Google ADK** [`v2.16.0`](https://github.com/google/adk-python/releases/tag/v2.16.0) — today
- **Composio** [`@composio/cli@0.6.6-beta.607`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.6-beta.607) — today *(pre-release)*
- **Mastra** [`@mastra/core@1.87.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.87.0) — 1 day ago
- **BrowserUse** [`1.0.11`](https://github.com/browser-use/browser-use/releases/tag/1.0.11) — 1 day ago
- **Agno** [`v3.3.0`](https://github.com/agno-agi/agno/releases/tag/v3.3.0) — 2 days ago
- **LangGraph** [`1.2.25`](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — 2 days ago
- **AG2** [`v1.4.0`](https://github.com/ag2ai/ag2/releases/tag/v1.4.0) — 4 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-04 14:34 UTC*