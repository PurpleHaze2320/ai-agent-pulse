# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-28 15:59 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.4** | 124.6k | 🚀 +531 | 113 | 19 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.5** | 160.8k | 🚀 +794 | 102 | 4 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **79.0** | 62.3k | 🚀 +240 | 166 | today | `multi-agent` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.3** | 31.6k | 🚀 +174 | 312 | 4 days ago | `orchestration` |
| 5 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **75.6** | 46.9k | 🚀 +311 | 77 | 5 days ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **74.8** | 22.9k | 📈 +96 | 301 | 10 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **71.8** | 30.4k | 📈 +82 | 1903 | 10 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.1** | 27.3k | 📈 +44 | 180 | 18 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.4** | 43.6k | 📈 +74 | 113 | 4 days ago | `multi-agent` |
| 10 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **68.4** | 39.7k | 🚀 +106 | 101 | 9 days ago | `optimization` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.3** | 31.8k | 📈 +91 | 141 | today | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **63.3** | 5.2k | ↗️ +17 | 67 | 9 days ago | `multi-agent` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **54.7** | 53.4k | 📈 +94 | 14 | 1 mo ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **52.9** | 28.9k | 📈 +23 | 12 | 20 days ago | `enterprise` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **47.9** | 22.0k | 🚀 +138 | 0 | 2 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **44.1** | 31.0k | 📈 +90 | 16 | 4 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.0** | 25.9k | 📈 +60 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.8** | 62.0k | 📈 +36 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **11.0** | 22.4k | 📈 +53 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (54.7)
- `enterprise`: **Semantic Kernel** (52.9)
- `experimental`: **Swarm** (11.0)
- `lightweight`: **Smolagents** (44.1)
- `memory`: **Letta** (30.0)
- `multi-agent`: **CrewAI** (79.0), **Agno** (68.4), **AG2** (63.3), **AutoGen** (28.8)
- `optimization`: **DSPy** (68.4)
- `orchestration`: **Claude Agent SDK** (85.5), **OpenAI Agents SDK** (78.3), **LangGraph** (75.6), **Google ADK** (74.8)
- `pipeline`: **Haystack** (70.1)
- `structured`: **PydanticAI** (47.9)
- `tooling`: **Composio** (67.3)
- `typescript`: **Mastra** (71.8)
- `web-agent`: **BrowserUse** (89.4)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 93.7 | 92.8 | 100 | 72.0 | 45.0 |
| **Claude Agent SDK** | 100 | 98.7 | 89.6 | 100 | 11.4 | 61.9 |
| **CrewAI** | 48.6 | 100.0 | 81.4 | 100 | 84.4 | 62.1 |
| **OpenAI Agents SDK** | 35.1 | 98.7 | 99.6 | 100 | 81.0 | 67.3 |
| **LangGraph** | 64.2 | 98.3 | 77.8 | 77.0 | 58.0 | 69.9 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.4
- **Fastest growing**: Claude Agent SDK gained +794 stars this week
- **Most active development**: Mastra with 1903 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.10-beta.659`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.659) — today *(pre-release)*
- **CrewAI** [`1.15.56`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56) — today
- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 4 days ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 4 days ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 4 days ago
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 4 days ago
- **LangGraph** [`1.3.6`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) — 5 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 9 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 9 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 10 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-28 15:59 UTC*