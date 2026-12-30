# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-30 13:55 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.2** | 124.7k | 🚀 +509 | 113 | 21 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.4** | 161.0k | 🚀 +775 | 109 | 6 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.9** | 62.4k | 🚀 +241 | 166 | 2 days ago | `multi-agent` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.4** | 31.7k | 🚀 +178 | 373 | 6 days ago | `orchestration` |
| 5 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **77.2** | 47.0k | 🚀 +325 | 81 | 1 day ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **74.2** | 22.9k | 📈 +89 | 325 | 12 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **71.3** | 30.4k | 📈 +80 | 1847 | 12 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.7** | 27.3k | 📈 +36 | 186 | 19 days ago | `pipeline` |
| 9 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **68.8** | 39.8k | 🚀 +123 | 101 | 11 days ago | `optimization` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **67.8** | 43.7k | 📈 +62 | 121 | 6 days ago | `multi-agent` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.4** | 31.8k | 📈 +95 | 153 | today | `tooling` |
| 12 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.3** | 22.0k | 🚀 +127 | 1737 | 2 mo ago | `structured` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **66.0** | 5.2k | ↗️ +12 | 82 | 11 days ago | `multi-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **52.6** | 28.9k | ↗️ +18 | 12 | 21 days ago | `enterprise` |
| 15 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **52.5** | 53.4k | 📈 +41 | 14 | 1 mo ago | `data-agent` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **44.1** | 31.1k | 📈 +96 | 16 | 6 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.1** | 25.9k | 📈 +67 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **27.2** | 62.0k | 📉 +-8 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **11.1** | 22.4k | 📈 +55 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (52.5)
- `enterprise`: **Semantic Kernel** (52.6)
- `experimental`: **Swarm** (11.1)
- `lightweight`: **Smolagents** (44.1)
- `memory`: **Letta** (30.1)
- `multi-agent`: **CrewAI** (78.9), **Agno** (67.8), **AG2** (66.0), **AutoGen** (27.2)
- `optimization`: **DSPy** (68.8)
- `orchestration`: **Claude Agent SDK** (85.4), **OpenAI Agents SDK** (78.4), **LangGraph** (77.2), **Google ADK** (74.2)
- `pipeline`: **Haystack** (69.7)
- `structured`: **PydanticAI** (67.3)
- `tooling`: **Composio** (67.4)
- `typescript`: **Mastra** (71.3)
- `web-agent`: **BrowserUse** (89.2)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 93.0 | 92.7 | 100 | 72.0 | 45.0 |
| **Claude Agent SDK** | 100 | 98.0 | 89.6 | 100 | 11.4 | 61.9 |
| **CrewAI** | 49.0 | 99.3 | 80.9 | 100 | 84.4 | 62.3 |
| **OpenAI Agents SDK** | 35.9 | 98.0 | 100.0 | 100 | 81.0 | 67.4 |
| **LangGraph** | 66.4 | 99.7 | 77.5 | 81.0 | 58.0 | 69.9 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.2
- **Fastest growing**: Claude Agent SDK gained +775 stars this week
- **Most active development**: Mastra with 1847 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.11-beta.666`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.11-beta.666) — today *(pre-release)*
- **LangGraph** [`checkpointpostgres==3.3.1`](https://github.com/langchain-ai/langgraph/releases/tag/checkpointpostgres==3.3.1) — 1 day ago
- **CrewAI** [`1.15.56`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56) — 2 days ago
- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 6 days ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 6 days ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 6 days ago
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 6 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 11 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 11 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 12 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-30 13:55 UTC*