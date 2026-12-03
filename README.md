# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-03 06:43 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.2** | 122.6k | 🚀 +505 | 730 | today | `web-agent` |
| 2 | [Google ADK](https://github.com/google/adk-python) | 🟢 **76.1** | 22.5k | 🚀 +138 | 188 | 8 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **75.9** | 61.5k | 🚀 +157 | 150 | today | `multi-agent` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.5** | 31.0k | 🚀 +115 | 157 | today | `orchestration` |
| 5 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.2** | 30.0k | 🚀 +147 | 2553 | today | `typescript` |
| 6 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **71.6** | 45.7k | 🚀 +285 | 60 | 1 day ago | `orchestration` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.7** | 27.2k | 📈 +39 | 236 | 22 days ago | `pipeline` |
| 8 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **69.7** | 5.1k | ↗️ +10 | 99 | 3 days ago | `multi-agent` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.1** | 43.4k | 📈 +49 | 172 | today | `multi-agent` |
| 10 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.6** | 31.4k | 📈 +98 | 336 | today | `tooling` |
| 11 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **66.9** | 53.1k | 📈 +98 | 67 | 19 days ago | `data-agent` |
| 12 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟡 **65.4** | 157.9k | 🚀 +763 | 0 | today | `orchestration` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **58.8** | 28.8k | 📈 +21 | 44 | 26 days ago | `enterprise` |
| 14 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **55.7** | 39.4k | 🚀 +105 | 40 | 22 days ago | `optimization` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **48.4** | 21.5k | 🚀 +104 | 0 | 1 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **34.1** | 30.6k | 📈 +91 | 25 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.1** | 25.6k | 📈 +71 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.2** | 62.0k | 📉 +-7 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.5** | 22.2k | 📈 +23 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (66.9)
- `enterprise`: **Semantic Kernel** (58.8)
- `experimental`: **Swarm** (9.5)
- `lightweight`: **Smolagents** (34.1)
- `memory`: **Letta** (32.1)
- `multi-agent`: **CrewAI** (75.9), **AG2** (69.7), **Agno** (68.1), **AutoGen** (28.2)
- `optimization`: **DSPy** (55.7)
- `orchestration`: **Google ADK** (76.1), **OpenAI Agents SDK** (75.5), **LangGraph** (71.6), **Claude Agent SDK** (65.4)
- `pipeline`: **Haystack** (69.7)
- `structured`: **PydanticAI** (48.4)
- `tooling`: **Composio** (67.6)
- `typescript`: **Mastra** (75.2)
- `web-agent`: **BrowserUse** (90.2)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 100.0 | 90.2 | 100 | 72.2 | 44.8 |
| **Google ADK** | 25.5 | 97.3 | 90.9 | 100 | 86.6 | 79.9 |
| **CrewAI** | 37.0 | 100.0 | 84.9 | 100 | 78.4 | 61.0 |
| **OpenAI Agents SDK** | 24.1 | 100.0 | 98.4 | 100 | 80.4 | 66.6 |
| **Mastra** | 30.7 | 100.0 | 93.4 | 100 | 92.8 | 42.3 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.2
- **Fastest growing**: Claude Agent SDK gained +763 stars this week
- **Most active development**: Mastra with 2553 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Mastra** [`@mastra/core@1.87.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.87.0) — today
- **Claude Agent SDK** [`v2.1.335`](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) — today
- **Composio** [`@composio/cli@0.6.6-beta.601`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.6-beta.601) — today *(pre-release)*
- **CrewAI** [`1.15.48`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48) — today
- **BrowserUse** [`1.0.11`](https://github.com/browser-use/browser-use/releases/tag/1.0.11) — today
- **Agno** [`v3.3.0`](https://github.com/agno-agi/agno/releases/tag/v3.3.0) — today
- **OpenAI Agents SDK** [`v1.0.0-alpha.3`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — today *(pre-release)*
- **LangGraph** [`1.2.25`](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — 1 day ago
- **AG2** [`v1.4.0`](https://github.com/ag2ai/ag2/releases/tag/v1.4.0) — 3 days ago
- **Google ADK** [`v2.15.1`](https://github.com/google/adk-python/releases/tag/v2.15.1) — 8 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-03 06:43 UTC*