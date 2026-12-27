# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-27 12:55 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.5** | 124.5k | 🚀 +536 | 113 | 18 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.6** | 160.6k | 🚀 +803 | 100 | 3 days ago | `orchestration` |
| 3 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.3** | 31.6k | 🚀 +201 | 310 | 3 days ago | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.5** | 62.3k | 🚀 +227 | 163 | today | `multi-agent` |
| 5 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **75.7** | 46.9k | 🚀 +315 | 77 | 4 days ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.2** | 22.8k | 🚀 +106 | 301 | 9 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **72.2** | 30.4k | 📈 +91 | 1882 | 9 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.4** | 27.3k | 📈 +50 | 173 | 16 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.6** | 43.6k | 📈 +78 | 111 | 3 days ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.2** | 22.0k | 🚀 +150 | 1604 | 2 mo ago | `structured` |
| 11 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **68.2** | 39.7k | 🚀 +105 | 99 | 8 days ago | `optimization` |
| 12 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.2** | 31.8k | 📈 +95 | 140 | 3 days ago | `tooling` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **62.0** | 5.2k | ↗️ +14 | 61 | 8 days ago | `multi-agent` |
| 14 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **55.0** | 53.4k | 📈 +100 | 14 | 1 mo ago | `data-agent` |
| 15 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **52.9** | 28.9k | ↗️ +20 | 12 | 18 days ago | `enterprise` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **44.3** | 31.0k | 📈 +94 | 16 | 3 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **29.9** | 25.8k | 📈 +56 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.8** | 62.0k | 📈 +38 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.8** | 22.4k | 📈 +48 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (55.0)
- `enterprise`: **Semantic Kernel** (52.9)
- `experimental`: **Swarm** (10.8)
- `lightweight`: **Smolagents** (44.3)
- `memory`: **Letta** (29.9)
- `multi-agent`: **CrewAI** (78.5), **Agno** (68.6), **AG2** (62.0), **AutoGen** (28.8)
- `optimization`: **DSPy** (68.2)
- `orchestration`: **Claude Agent SDK** (85.6), **OpenAI Agents SDK** (79.3), **LangGraph** (75.7), **Google ADK** (75.2)
- `pipeline`: **Haystack** (70.4)
- `structured`: **PydanticAI** (68.2)
- `tooling`: **Composio** (67.2)
- `typescript`: **Mastra** (72.2)
- `web-agent`: **BrowserUse** (89.5)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 94.0 | 93.1 | 100 | 72.0 | 45.0 |
| **Claude Agent SDK** | 100 | 99.0 | 89.7 | 100 | 11.4 | 62.0 |
| **OpenAI Agents SDK** | 38.6 | 99.0 | 99.8 | 100 | 81.0 | 67.3 |
| **CrewAI** | 46.4 | 100.0 | 81.8 | 100 | 84.4 | 62.1 |
| **LangGraph** | 64.3 | 98.7 | 78.1 | 77.0 | 58.0 | 69.8 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.5
- **Fastest growing**: Claude Agent SDK gained +803 stars this week
- **Most active development**: Mastra with 1882 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **CrewAI** [`1.15.55`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.55) — today
- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 3 days ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 3 days ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 3 days ago
- **Agno** [`v3.3.6`](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 3 days ago
- **Composio** [`@composio/cli@0.6.10-beta.658`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.658) — 3 days ago *(pre-release)*
- **LangGraph** [`1.3.6`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) — 4 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 8 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 8 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 9 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-27 12:55 UTC*