# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-21 14:42 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.6** | 160.0k | 🚀 +697 | 131 | 2 days ago | `orchestration` |
| 2 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **84.8** | 124.0k | 🚀 +555 | 77 | 12 days ago | `web-agent` |
| 3 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.2** | 31.5k | 🚀 +207 | 314 | 2 days ago | `orchestration` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **79.1** | 46.6k | 🚀 +275 | 102 | 2 days ago | `orchestration` |
| 5 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.5** | 62.1k | 🚀 +221 | 157 | 2 days ago | `multi-agent` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.7** | 22.8k | 🚀 +107 | 300 | 3 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.3** | 30.3k | 🚀 +134 | 2012 | 3 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.5** | 27.3k | 📈 +66 | 215 | 10 days ago | `pipeline` |
| 9 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.5** | 21.9k | 🚀 +151 | 1512 | 2 mo ago | `structured` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.5** | 43.6k | 📈 +72 | 142 | 2 days ago | `multi-agent` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.6** | 31.7k | 📈 +95 | 264 | today | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **63.5** | 5.1k | ↗️ +10 | 67 | 2 days ago | `multi-agent` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **62.8** | 53.3k | 📈 +59 | 59 | 1 mo ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.9** | 28.9k | 📈 +21 | 50 | 12 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.3** | 39.6k | 📈 +81 | 41 | 2 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **45.8** | 30.9k | 🚀 +110 | 20 | 4 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.2** | 25.8k | 📈 +52 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **27.8** | 62.0k | ↗️ +11 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.1** | 22.3k | 📈 +29 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (62.8)
- `enterprise`: **Semantic Kernel** (60.9)
- `experimental`: **Swarm** (10.1)
- `lightweight`: **Smolagents** (45.8)
- `memory`: **Letta** (30.2)
- `multi-agent`: **CrewAI** (78.5), **Agno** (68.5), **AG2** (63.5), **AutoGen** (27.8)
- `optimization`: **DSPy** (56.3)
- `orchestration`: **Claude Agent SDK** (85.6), **OpenAI Agents SDK** (79.2), **LangGraph** (79.1), **Google ADK** (75.7)
- `pipeline`: **Haystack** (71.5)
- `structured`: **PydanticAI** (68.5)
- `tooling`: **Composio** (67.6)
- `typescript`: **Mastra** (74.3)
- `web-agent`: **BrowserUse** (84.8)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **Claude Agent SDK** | 100 | 99.3 | 89.5 | 100 | 11.4 | 62.1 |
| **BrowserUse** | 100 | 96.0 | 90.3 | 77.0 | 72.0 | 44.9 |
| **OpenAI Agents SDK** | 38.8 | 99.3 | 99.2 | 100 | 80.6 | 67.3 |
| **LangGraph** | 59.1 | 99.3 | 78.1 | 100 | 58.0 | 69.8 |
| **CrewAI** | 45.3 | 99.3 | 84.9 | 100 | 84.0 | 61.8 |

## 💡 Key Insights

- **Hottest framework**: Claude Agent SDK with a Pulse Score of 85.6
- **Fastest growing**: Claude Agent SDK gained +697 stars this week
- **Most active development**: Mastra with 2012 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.10-beta.655`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.655) — today *(pre-release)*
- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 2 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 2 days ago
- **Agno** [`v3.3.5`](https://github.com/agno-agi/agno/releases/tag/v3.3.5) — 2 days ago
- **Claude Agent SDK** [`v2.1.353`](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) — 2 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 2 days ago
- **OpenAI Agents SDK** [`v0.28.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0) — 2 days ago
- **LangGraph** [`1.3.5`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.5) — 2 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 3 days ago
- **Google ADK** [`v1.40.0`](https://github.com/google/adk-python/releases/tag/v1.40.0) — 3 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-21 14:42 UTC*