# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-26 12:42 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.5** | 124.4k | 🚀 +507 | 136 | 17 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.7** | 160.5k | 🚀 +827 | 147 | 2 days ago | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **80.6** | 46.8k | 🚀 +319 | 105 | 3 days ago | `orchestration` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.5** | 31.6k | 🚀 +208 | 400 | 2 days ago | `orchestration` |
| 5 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.0** | 62.3k | 🚀 +225 | 197 | 7 days ago | `multi-agent` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.7** | 22.8k | 🚀 +117 | 340 | 8 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **72.7** | 30.4k | 🚀 +101 | 2577 | 8 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.8** | 27.3k | 📈 +60 | 237 | 15 days ago | `pipeline` |
| 9 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.7** | 22.0k | 🚀 +160 | 2069 | 2 mo ago | `structured` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.5** | 43.6k | 📈 +74 | 173 | 2 days ago | `multi-agent` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.6** | 31.8k | 🚀 +103 | 279 | 2 days ago | `tooling` |
| 12 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **66.2** | 39.7k | 📈 +86 | 92 | 7 days ago | `optimization` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **65.4** | 5.2k | ↗️ +14 | 78 | 7 days ago | `multi-agent` |
| 14 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **63.8** | 53.4k | 📈 +88 | 60 | 1 mo ago | `data-agent` |
| 15 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.5** | 28.9k | ↗️ +17 | 50 | 17 days ago | `enterprise` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **45.5** | 31.0k | 📈 +92 | 22 | 2 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.2** | 25.8k | 📈 +62 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.5** | 62.0k | 📈 +28 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.6** | 22.4k | 📈 +42 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (63.8)
- `enterprise`: **Semantic Kernel** (60.5)
- `experimental`: **Swarm** (10.6)
- `lightweight`: **Smolagents** (45.5)
- `memory`: **Letta** (30.2)
- `multi-agent`: **CrewAI** (78.0), **Agno** (68.5), **AG2** (65.4), **AutoGen** (28.5)
- `optimization`: **DSPy** (66.2)
- `orchestration`: **Claude Agent SDK** (85.7), **LangGraph** (80.6), **OpenAI Agents SDK** (79.5), **Google ADK** (75.7)
- `pipeline`: **Haystack** (70.8)
- `structured`: **PydanticAI** (68.7)
- `tooling`: **Composio** (67.6)
- `typescript`: **Mastra** (72.7)
- `web-agent`: **BrowserUse** (89.5)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 94.3 | 93.0 | 100 | 72.0 | 44.9 |
| **Claude Agent SDK** | 100 | 99.3 | 89.7 | 100 | 11.4 | 62.0 |
| **LangGraph** | 65.1 | 99.0 | 78.2 | 100 | 58.0 | 69.7 |
| **OpenAI Agents SDK** | 39.5 | 99.3 | 99.7 | 100 | 81.0 | 67.3 |
| **CrewAI** | 46.0 | 97.7 | 81.9 | 100 | 84.4 | 62.1 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.5
- **Fastest growing**: Claude Agent SDK gained +827 stars this week
- **Most active development**: Mastra with 2577 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 2 days ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 2 days ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 2 days ago
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 2 days ago
- **Composio** [`@composio/cli@0.6.10-beta.658`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.658) — 2 days ago *(pre-release)*
- **LangGraph** [`1.3.6`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) — 3 days ago
- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 7 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 7 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 7 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 8 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-26 12:42 UTC*