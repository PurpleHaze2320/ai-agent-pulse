# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-25 13:24 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.7** | 160.4k | 🚀 +837 | 145 | 1 day ago | `orchestration` |
| 2 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **85.0** | 124.3k | 🚀 +504 | 79 | 16 days ago | `web-agent` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **80.1** | 46.8k | 🚀 +304 | 104 | 2 days ago | `orchestration` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.7** | 31.6k | 🚀 +211 | 398 | 1 day ago | `orchestration` |
| 5 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.6** | 62.2k | 🚀 +236 | 197 | 6 days ago | `multi-agent` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.4** | 22.8k | 🚀 +108 | 340 | 7 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **73.1** | 30.4k | 🚀 +107 | 2572 | 7 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.9** | 27.3k | 📈 +60 | 237 | 14 days ago | `pipeline` |
| 9 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **69.2** | 21.9k | 🚀 +172 | 2059 | 2 mo ago | `structured` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.7** | 43.6k | 📈 +75 | 173 | 1 day ago | `multi-agent` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.7** | 31.7k | 🚀 +104 | 277 | 1 day ago | `tooling` |
| 12 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **66.2** | 39.7k | 📈 +85 | 92 | 6 days ago | `optimization` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **65.5** | 5.2k | ↗️ +15 | 78 | 6 days ago | `multi-agent` |
| 14 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **64.0** | 53.4k | 📈 +90 | 60 | 1 mo ago | `data-agent` |
| 15 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.5** | 28.9k | ↗️ +17 | 50 | 16 days ago | `enterprise` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **45.8** | 31.0k | 📈 +97 | 22 | 1 day ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.1** | 25.8k | 📈 +57 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.5** | 62.0k | 📈 +29 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.5** | 22.4k | 📈 +39 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (64.0)
- `enterprise`: **Semantic Kernel** (60.5)
- `experimental`: **Swarm** (10.5)
- `lightweight`: **Smolagents** (45.8)
- `memory`: **Letta** (30.1)
- `multi-agent`: **CrewAI** (78.6), **Agno** (68.7), **AG2** (65.5), **AutoGen** (28.5)
- `optimization`: **DSPy** (66.2)
- `orchestration`: **Claude Agent SDK** (85.7), **LangGraph** (80.1), **OpenAI Agents SDK** (79.7), **Google ADK** (75.4)
- `pipeline`: **Haystack** (70.9)
- `structured`: **PydanticAI** (69.2)
- `tooling`: **Composio** (67.7)
- `typescript`: **Mastra** (73.1)
- `web-agent`: **BrowserUse** (85.0)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **Claude Agent SDK** | 100 | 99.7 | 89.7 | 100 | 11.4 | 62.0 |
| **BrowserUse** | 100 | 94.7 | 90.3 | 79.0 | 72.0 | 44.9 |
| **LangGraph** | 63.1 | 99.3 | 78.0 | 100 | 58.0 | 69.8 |
| **OpenAI Agents SDK** | 39.9 | 99.7 | 99.7 | 100 | 81.0 | 67.3 |
| **CrewAI** | 47.9 | 98.0 | 82.6 | 100 | 84.4 | 62.0 |

## 💡 Key Insights

- **Hottest framework**: Claude Agent SDK with a Pulse Score of 85.7
- **Fastest growing**: Claude Agent SDK gained +837 stars this week
- **Most active development**: Mastra with 2572 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 1 day ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 1 day ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 1 day ago
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 1 day ago
- **Composio** [`@composio/cli@0.6.10-beta.658`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.658) — 1 day ago *(pre-release)*
- **LangGraph** [`1.3.6`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) — 2 days ago
- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 6 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 6 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 6 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 7 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-25 13:24 UTC*