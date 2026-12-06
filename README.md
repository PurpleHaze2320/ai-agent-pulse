# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-06 15:27 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.9** | 122.9k | 🚀 +544 | 178 | 4 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.5** | 158.3k | 🚀 +832 | 219 | 1 day ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.3** | 61.6k | 🚀 +219 | 131 | 1 day ago | `multi-agent` |
| 4 | [Google ADK](https://github.com/google/adk-python) | 🟢 **76.8** | 22.6k | 🚀 +143 | 136 | 2 days ago | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **76.4** | 31.1k | 🚀 +142 | 158 | 2 days ago | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.9** | 30.0k | 🚀 +145 | 1977 | 3 days ago | `typescript` |
| 7 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **71.9** | 45.9k | 🚀 +347 | 52 | 4 days ago | `orchestration` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.7** | 27.2k | 📈 +45 | 177 | 26 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.7** | 43.4k | 📈 +74 | 160 | 4 days ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.4** | 21.6k | 🚀 +108 | 1120 | 2 mo ago | `structured` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.1** | 31.5k | 🚀 +108 | 316 | 1 day ago | `tooling` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.4** | 53.2k | 📈 +98 | 60 | 22 days ago | `data-agent` |
| 13 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **63.3** | 5.1k | ↗️ +16 | 67 | 6 days ago | `multi-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.7** | 28.8k | 📈 +27 | 43 | 1 day ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **46.9** | 39.4k | 📈 +91 | 0 | 25 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **35.4** | 30.7k | 🚀 +103 | 30 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.4** | 25.7k | 📈 +85 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.2** | 62.0k | ↗️ +2 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.4** | 22.2k | ↗️ +20 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.4)
- `enterprise`: **Semantic Kernel** (60.7)
- `experimental`: **Swarm** (9.4)
- `lightweight`: **Smolagents** (35.4)
- `memory`: **Letta** (32.4)
- `multi-agent`: **CrewAI** (78.3), **Agno** (68.7), **AG2** (63.3), **AutoGen** (28.2)
- `optimization`: **DSPy** (46.9)
- `orchestration`: **Claude Agent SDK** (85.5), **Google ADK** (76.8), **OpenAI Agents SDK** (76.4), **LangGraph** (71.9)
- `pipeline`: **Haystack** (69.7)
- `structured`: **PydanticAI** (68.4)
- `tooling`: **Composio** (68.1)
- `typescript`: **Mastra** (74.9)
- `web-agent`: **BrowserUse** (89.9)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 98.7 | 90.1 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 99.7 | 87.2 | 100 | 11.4 | 63.7 |
| **CrewAI** | 45.8 | 99.7 | 86.1 | 100 | 78.4 | 61.1 |
| **Google ADK** | 26.8 | 99.3 | 90.4 | 100 | 86.6 | 80.1 |
| **OpenAI Agents SDK** | 28.0 | 99.3 | 98.8 | 100 | 80.4 | 66.7 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.9
- **Fastest growing**: Claude Agent SDK gained +832 stars this week
- **Most active development**: Mastra with 1977 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.6-beta.610`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.6-beta.610) — 1 day ago *(pre-release)*
- **CrewAI** [`1.15.50`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50) — 1 day ago
- **Semantic Kernel** [`dotnet-1.83.0`](https://github.com/microsoft/semantic-kernel/releases/tag/dotnet-1.83.0) — 1 day ago
- **Claude Agent SDK** [`v2.1.337`](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) — 1 day ago
- **OpenAI Agents SDK** [`v1.0.0-alpha.4`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — 2 days ago *(pre-release)*
- **Google ADK** [`v2.16.0`](https://github.com/google/adk-python/releases/tag/v2.16.0) — 2 days ago
- **Mastra** [`@mastra/core@1.87.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.87.0) — 3 days ago
- **BrowserUse** [`1.0.11`](https://github.com/browser-use/browser-use/releases/tag/1.0.11) — 4 days ago
- **Agno** [`v3.3.0`](https://github.com/agno-agi/agno/releases/tag/v3.3.0) — 4 days ago
- **LangGraph** [`1.2.25`](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — 4 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-06 15:27 UTC*