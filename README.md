# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-11-30 18:49 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 122.4k | 🚀 +559 | 691 | today | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.1** | 157.6k | 🚀 +818 | 222 | 5 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.3** | 61.4k | 🚀 +186 | 144 | today | `multi-agent` |
| 4 | [Google ADK](https://github.com/google/adk-python) | 🟢 **76.0** | 22.5k | 🚀 +129 | 166 | 5 days ago | `orchestration` |
| 5 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.4** | 29.9k | 🚀 +158 | 2217 | 5 days ago | `typescript` |
| 6 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **74.7** | 30.9k | 🚀 +109 | 103 | 6 days ago | `orchestration` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.5** | 27.1k | 📈 +55 | 208 | 20 days ago | `pipeline` |
| 8 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟡 **69.4** | 45.6k | 🚀 +315 | 44 | 4 days ago | `orchestration` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.4** | 31.4k | 🚀 +118 | 307 | today | `tooling` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.3** | 43.3k | 📈 +75 | 152 | 13 days ago | `multi-agent` |
| 11 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **68.0** | 5.1k | ↗️ +11 | 90 | 1 day ago | `multi-agent` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **58.0** | 53.1k | 📈 +99 | 21 | 16 days ago | `data-agent` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **56.6** | 28.8k | 📈 +23 | 32 | 23 days ago | `enterprise` |
| 14 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.0** | 39.3k | 🚀 +127 | 37 | 20 days ago | `optimization` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **49.0** | 21.5k | 🚀 +121 | 0 | 1 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **34.4** | 30.6k | 📈 +98 | 24 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.5** | 25.6k | 📈 +79 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.5** | 62.0k | 📉 +-2 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.9** | 22.2k | 📈 +29 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (58.0)
- `enterprise`: **Semantic Kernel** (56.6)
- `experimental`: **Swarm** (9.9)
- `lightweight`: **Smolagents** (34.4)
- `memory`: **Letta** (32.5)
- `multi-agent`: **CrewAI** (77.3), **Agno** (68.3), **AG2** (68.0), **AutoGen** (28.5)
- `optimization`: **DSPy** (56.0)
- `orchestration`: **Claude Agent SDK** (85.1), **Google ADK** (76.0), **OpenAI Agents SDK** (74.7), **LangGraph** (69.4)
- `pipeline`: **Haystack** (70.5)
- `structured`: **PydanticAI** (49.0)
- `tooling`: **Composio** (68.4)
- `typescript`: **Mastra** (75.4)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 100.0 | 89.6 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 98.3 | 85.9 | 100 | 11.4 | 63.7 |
| **CrewAI** | 41.9 | 100.0 | 85.8 | 100 | 78.6 | 60.8 |
| **Google ADK** | 24.0 | 98.3 | 91.2 | 100 | 86.4 | 79.8 |
| **Mastra** | 32.5 | 98.3 | 93.4 | 100 | 93.2 | 42.3 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +818 stars this week
- **Most active development**: Mastra with 2217 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.5-beta.596`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.5-beta.596) — today *(pre-release)*
- **CrewAI** [`1.15.47`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47) — today
- **BrowserUse** [`1.0.10`](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — today
- **AG2** [`v1.4.0`](https://github.com/ag2ai/ag2/releases/tag/v1.4.0) — 1 day ago
- **LangGraph** [`cli==0.4.44`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.4.44) — 4 days ago
- **Mastra** [`@mastra/core@1.86.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.86.0) — 5 days ago
- **Claude Agent SDK** [`v2.1.332`](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) — 5 days ago
- **Google ADK** [`v2.15.1`](https://github.com/google/adk-python/releases/tag/v2.15.1) — 5 days ago
- **OpenAI Agents SDK** [`v0.26.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0) — 6 days ago
- **Agno** [`v3.2.1`](https://github.com/agno-agi/agno/releases/tag/v3.2.1) — 13 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-11-30 18:49 UTC*