# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-07 18:53 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.9** | 123.0k | 🚀 +568 | 183 | 5 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.5** | 158.4k | 🚀 +801 | 221 | 2 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.3** | 61.6k | 🚀 +223 | 133 | 2 days ago | `multi-agent` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.9** | 31.1k | 🚀 +130 | 169 | 3 days ago | `orchestration` |
| 5 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.7** | 30.1k | 🚀 +140 | 2120 | 4 days ago | `typescript` |
| 6 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **73.6** | 46.0k | 🚀 +332 | 62 | today | `orchestration` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.5** | 27.2k | 📈 +43 | 190 | 27 days ago | `pipeline` |
| 8 | [Agno](https://github.com/agno-agi/agno) | 🟡 **69.0** | 43.4k | 📈 +76 | 178 | today | `multi-agent` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.3** | 31.5k | 🚀 +107 | 326 | today | `tooling` |
| 10 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.1** | 53.2k | 📈 +93 | 60 | 23 days ago | `data-agent` |
| 11 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.7** | 28.9k | 📈 +33 | 43 | 2 days ago | `enterprise` |
| 12 | [Google ADK](https://github.com/google/adk-python) | 🟡 **56.4** | 22.6k | 🚀 +134 | 0 | 3 days ago | `orchestration` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **50.4** | 5.1k | ↗️ +20 | 0 | today | `multi-agent` |
| 14 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **49.1** | 39.4k | 📈 +94 | 11 | 27 days ago | `optimization` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **48.3** | 21.6k | 🚀 +109 | 0 | 2 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **35.6** | 30.7k | 🚀 +110 | 30 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.0** | 25.7k | 📈 +77 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.4** | 62.0k | ↗️ +8 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.8** | 22.2k | 📈 +30 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.1)
- `enterprise`: **Semantic Kernel** (60.7)
- `experimental`: **Swarm** (9.8)
- `lightweight`: **Smolagents** (35.6)
- `memory`: **Letta** (32.0)
- `multi-agent`: **CrewAI** (78.3), **Agno** (69.0), **AG2** (50.4), **AutoGen** (28.4)
- `optimization`: **DSPy** (49.1)
- `orchestration`: **Claude Agent SDK** (85.5), **OpenAI Agents SDK** (75.9), **LangGraph** (73.6), **Google ADK** (56.4)
- `pipeline`: **Haystack** (69.5)
- `structured`: **PydanticAI** (48.3)
- `tooling`: **Composio** (68.3)
- `typescript`: **Mastra** (74.7)
- `web-agent`: **BrowserUse** (89.9)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 98.3 | 90.0 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 99.3 | 87.5 | 100 | 11.4 | 63.7 |
| **CrewAI** | 46.3 | 99.3 | 86.1 | 100 | 78.4 | 61.2 |
| **OpenAI Agents SDK** | 26.2 | 99.0 | 99.1 | 100 | 80.4 | 66.7 |
| **Mastra** | 29.6 | 98.7 | 93.7 | 100 | 92.6 | 42.5 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.9
- **Fastest growing**: Claude Agent SDK gained +801 stars this week
- **Most active development**: Mastra with 2120 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.6-beta.616`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.6-beta.616) — today *(pre-release)*
- **LangGraph** [`cli==0.5.0`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.5.0) — today
- **Agno** [`v3.3.1`](https://github.com/agno-agi/agno/releases/tag/v3.3.1) — today
- **AG2** [`v1.4.1`](https://github.com/ag2ai/ag2/releases/tag/v1.4.1) — today
- **CrewAI** [`1.15.50`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50) — 2 days ago
- **Semantic Kernel** [`dotnet-1.83.0`](https://github.com/microsoft/semantic-kernel/releases/tag/dotnet-1.83.0) — 2 days ago
- **Claude Agent SDK** [`v2.1.337`](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) — 2 days ago
- **OpenAI Agents SDK** [`v1.0.0-alpha.4`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — 3 days ago *(pre-release)*
- **Google ADK** [`v2.16.0`](https://github.com/google/adk-python/releases/tag/v2.16.0) — 3 days ago
- **Mastra** [`@mastra/core@1.87.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.87.0) — 4 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-07 18:53 UTC*