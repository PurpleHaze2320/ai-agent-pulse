# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-08 17:56 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.9** | 123.1k | 🚀 +541 | 183 | 6 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.7** | 158.5k | 🚀 +713 | 225 | today | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.0** | 61.6k | 🚀 +215 | 140 | 3 days ago | `multi-agent` |
| 4 | [Google ADK](https://github.com/google/adk-python) | 🟢 **76.1** | 22.6k | 🚀 +125 | 161 | 4 days ago | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.9** | 31.1k | 🚀 +122 | 187 | today | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.7** | 30.1k | 🚀 +140 | 2196 | 5 days ago | `typescript` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.3** | 27.2k | 📈 +38 | 213 | 28 days ago | `pipeline` |
| 8 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.5** | 31.5k | 🚀 +114 | 338 | today | `tooling` |
| 9 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **66.7** | 5.1k | ↗️ +17 | 82 | 1 day ago | `multi-agent` |
| 10 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.1** | 53.2k | 📈 +93 | 60 | 24 days ago | `data-agent` |
| 11 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟡 **61.1** | 46.0k | 🚀 +328 | 0 | 1 day ago | `orchestration` |
| 12 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.0** | 28.9k | 📈 +34 | 44 | today | `enterprise` |
| 13 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **49.4** | 39.4k | 📈 +98 | 12 | 28 days ago | `optimization` |
| 14 | [Agno](https://github.com/agno-agi/agno) | 🟡 **48.9** | 43.4k | 📈 +74 | 0 | 1 day ago | `multi-agent` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **48.3** | 21.6k | 🚀 +114 | 0 | 2 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **35.3** | 30.7k | 🚀 +104 | 30 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **31.6** | 25.7k | 📈 +67 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.5** | 62.0k | ↗️ +11 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.6** | 22.2k | 📈 +49 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.1)
- `enterprise`: **Semantic Kernel** (61.0)
- `experimental`: **Swarm** (10.6)
- `lightweight`: **Smolagents** (35.3)
- `memory`: **Letta** (31.6)
- `multi-agent`: **CrewAI** (78.0), **AG2** (66.7), **Agno** (48.9), **AutoGen** (28.5)
- `optimization`: **DSPy** (49.4)
- `orchestration`: **Claude Agent SDK** (85.7), **Google ADK** (76.1), **OpenAI Agents SDK** (75.9), **LangGraph** (61.1)
- `pipeline`: **Haystack** (69.3)
- `structured`: **PydanticAI** (48.3)
- `tooling`: **Composio** (68.5)
- `typescript`: **Mastra** (74.7)
- `web-agent`: **BrowserUse** (89.9)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 98.0 | 90.4 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 87.7 | 100 | 11.4 | 63.6 |
| **CrewAI** | 45.0 | 99.0 | 86.3 | 100 | 79.2 | 61.2 |
| **Google ADK** | 24.3 | 98.7 | 90.4 | 100 | 86.6 | 80.2 |
| **OpenAI Agents SDK** | 25.2 | 100.0 | 99.2 | 100 | 80.6 | 66.8 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.9
- **Fastest growing**: Claude Agent SDK gained +713 stars this week
- **Most active development**: Mastra with 2196 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`py@0.36.0`](https://github.com/ComposioHQ/composio/releases/tag/py@0.36.0) — today
- **Semantic Kernel** [`python-1.48.0`](https://github.com/microsoft/semantic-kernel/releases/tag/python-1.48.0) — today
- **Claude Agent SDK** [`v2.1.339`](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) — today
- **OpenAI Agents SDK** [`v1.0.0-alpha.5`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — today *(pre-release)*
- **LangGraph** [`cli==0.5.0`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.5.0) — 1 day ago
- **Agno** [`v3.3.1`](https://github.com/agno-agi/agno/releases/tag/v3.3.1) — 1 day ago
- **AG2** [`v1.4.1`](https://github.com/ag2ai/ag2/releases/tag/v1.4.1) — 1 day ago
- **CrewAI** [`1.15.50`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50) — 3 days ago
- **Google ADK** [`v2.16.0`](https://github.com/google/adk-python/releases/tag/v2.16.0) — 4 days ago
- **Mastra** [`@mastra/core@1.87.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.87.0) — 5 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-08 17:56 UTC*