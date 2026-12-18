# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-18 12:18 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.6** | 123.8k | 🚀 +565 | 120 | 9 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.8** | 159.6k | 🚀 +560 | 202 | today | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **79.8** | 62.0k | 🚀 +259 | 163 | 6 days ago | `multi-agent` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **79.4** | 46.5k | 🚀 +281 | 105 | 1 day ago | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.4** | 31.4k | 🚀 +191 | 291 | 3 days ago | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.0** | 30.3k | 🚀 +117 | 2470 | today | `typescript` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.3** | 27.3k | 📈 +57 | 265 | 7 days ago | `pipeline` |
| 8 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.9** | 43.5k | 📈 +84 | 204 | 3 days ago | `multi-agent` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.3** | 31.6k | 📈 +85 | 328 | today | `tooling` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.2** | 21.8k | 🚀 +113 | 1717 | 2 mo ago | `structured` |
| 11 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **66.0** | 53.3k | 📈 +64 | 73 | 1 mo ago | `data-agent` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **65.7** | 5.1k | ↗️ +15 | 77 | today | `multi-agent` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.4** | 28.9k | 📈 +27 | 50 | 9 days ago | `enterprise` |
| 14 | [Google ADK](https://github.com/google/adk-python) | 🟡 **55.1** | 22.7k | 📈 +87 | 0 | today | `orchestration` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **53.3** | 39.6k | 📈 +81 | 38 | 1 mo ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **46.2** | 30.9k | 🚀 +104 | 22 | 1 day ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.2** | 25.8k | 📈 +47 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.3** | 62.0k | 📈 +23 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.4** | 22.3k | 📈 +39 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (66.0)
- `enterprise`: **Semantic Kernel** (61.4)
- `experimental`: **Swarm** (10.4)
- `lightweight`: **Smolagents** (46.2)
- `memory`: **Letta** (30.2)
- `multi-agent`: **CrewAI** (79.8), **Agno** (68.9), **AG2** (65.7), **AutoGen** (28.3)
- `optimization`: **DSPy** (53.3)
- `orchestration`: **Claude Agent SDK** (85.8), **LangGraph** (79.4), **OpenAI Agents SDK** (78.4), **Google ADK** (55.1)
- `pipeline`: **Haystack** (71.3)
- `structured`: **PydanticAI** (67.2)
- `tooling`: **Composio** (67.3)
- `typescript`: **Mastra** (74.0)
- `web-agent`: **BrowserUse** (89.6)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 97.0 | 90.3 | 100 | 72.0 | 44.9 |
| **Claude Agent SDK** | 100 | 100.0 | 89.7 | 100 | 11.4 | 62.1 |
| **CrewAI** | 50.4 | 98.0 | 86.7 | 100 | 83.8 | 61.7 |
| **LangGraph** | 59.8 | 99.7 | 78.3 | 100 | 58.0 | 69.7 |
| **OpenAI Agents SDK** | 35.7 | 99.0 | 99.4 | 100 | 80.6 | 67.2 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.6
- **Fastest growing**: BrowserUse gained +565 stars this week
- **Most active development**: Mastra with 2470 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — today
- **Google ADK** [`v1.40.0`](https://github.com/google/adk-python/releases/tag/v1.40.0) — today
- **AG2** [`v1.4.3`](https://github.com/ag2ai/ag2/releases/tag/v1.4.3) — today
- **Claude Agent SDK** [`v2.1.352`](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) — today
- **Composio** [`py@0.37.0`](https://github.com/ComposioHQ/composio/releases/tag/py@0.37.0) — today
- **Smolagents** [`v1.26.1`](https://github.com/huggingface/smolagents/releases/tag/v1.26.1) — 1 day ago
- **LangGraph** [`1.3.4`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.4) — 1 day ago
- **OpenAI Agents SDK** [`v1.0.0-alpha.7`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — 3 days ago *(pre-release)*
- **Agno** [`v3.3.4`](https://github.com/agno-agi/agno/releases/tag/v3.3.4) — 3 days ago
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 6 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-18 12:18 UTC*