# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-16 16:55 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.8** | 123.7k | 🚀 +546 | 114 | 7 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.9** | 159.5k | 🚀 +805 | 185 | today | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **81.8** | 46.4k | 🚀 +348 | 101 | today | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **81.4** | 61.9k | 🚀 +293 | 159 | 4 days ago | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.1** | 31.3k | 🚀 +181 | 275 | 1 day ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **74.3** | 22.7k | 📈 +78 | 251 | 6 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **73.7** | 30.2k | 🚀 +118 | 2277 | 6 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.5** | 27.3k | 📈 +58 | 238 | 6 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **69.1** | 43.5k | 📈 +84 | 200 | 2 days ago | `multi-agent` |
| 10 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.8** | 31.6k | 📈 +95 | 315 | today | `tooling` |
| 11 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.3** | 21.7k | 🚀 +113 | 1607 | 2 mo ago | `structured` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.7** | 53.3k | 📈 +73 | 69 | 1 mo ago | `data-agent` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **64.6** | 5.1k | ↗️ +15 | 72 | 2 days ago | `multi-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.2** | 28.9k | 📈 +22 | 50 | 8 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **51.7** | 39.5k | 📈 +93 | 27 | 1 mo ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **32.2** | 30.8k | 🚀 +108 | 17 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.6** | 25.7k | 📈 +54 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.5** | 62.0k | 📈 +21 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.8** | 22.3k | 📈 +49 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.7)
- `enterprise`: **Semantic Kernel** (61.2)
- `experimental`: **Swarm** (10.8)
- `lightweight`: **Smolagents** (32.2)
- `memory`: **Letta** (30.6)
- `multi-agent`: **CrewAI** (81.4), **Agno** (69.1), **AG2** (64.6), **AutoGen** (28.5)
- `optimization`: **DSPy** (51.7)
- `orchestration`: **Claude Agent SDK** (85.9), **LangGraph** (81.8), **OpenAI Agents SDK** (78.1), **Google ADK** (74.3)
- `pipeline`: **Haystack** (71.5)
- `structured`: **PydanticAI** (67.3)
- `tooling`: **Composio** (67.8)
- `typescript`: **Mastra** (73.7)
- `web-agent`: **BrowserUse** (89.8)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 97.7 | 90.6 | 100 | 72.2 | 44.9 |
| **Claude Agent SDK** | 100 | 100.0 | 89.7 | 100 | 11.4 | 63.1 |
| **LangGraph** | 69.2 | 100.0 | 78.4 | 100 | 58.0 | 69.6 |
| **CrewAI** | 55.4 | 98.7 | 88.4 | 100 | 83.8 | 61.6 |
| **OpenAI Agents SDK** | 34.2 | 99.7 | 99.1 | 100 | 80.6 | 67.1 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.8
- **Fastest growing**: Claude Agent SDK gained +805 stars this week
- **Most active development**: Mastra with 2277 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.8-beta.638`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.8-beta.638) — today *(pre-release)*
- **Claude Agent SDK** [`v2.1.348`](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) — today
- **LangGraph** [`cli==0.5.2`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.5.2) — today
- **OpenAI Agents SDK** [`v1.0.0-alpha.7`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — 1 day ago *(pre-release)*
- **Agno** [`v3.3.4`](https://github.com/agno-agi/agno/releases/tag/v3.3.4) — 2 days ago
- **AG2** [`v1.4.2`](https://github.com/ag2ai/ag2/releases/tag/v1.4.2) — 2 days ago
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 4 days ago
- **Haystack** [`v3.6.0`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0) — 6 days ago
- **Mastra** [`@mastra/core@1.89.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.89.0) — 6 days ago
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — 6 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-16 16:55 UTC*