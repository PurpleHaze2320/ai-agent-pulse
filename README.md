# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-11-28 15:18 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 122.3k | 🚀 +611 | 1229 | 1 day ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.1** | 157.4k | 🚀 +842 | 224 | 3 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.2** | 61.3k | 🚀 +193 | 177 | 4 days ago | `multi-agent` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **76.0** | 45.5k | 🚀 +306 | 77 | 2 days ago | `orchestration` |
| 5 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.2** | 22.4k | 🚀 +106 | 273 | 3 days ago | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.2** | 29.9k | 🚀 +150 | 2491 | 3 days ago | `typescript` |
| 7 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **72.7** | 30.9k | 🚀 +114 | 89 | 4 days ago | `orchestration` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.6** | 27.1k | 📈 +57 | 279 | 18 days ago | `pipeline` |
| 9 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **69.9** | 5.1k | ↗️ +15 | 111 | 5 days ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **68.8** | 21.4k | 🚀 +110 | 1145 | 1 mo ago | `structured` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.7** | 31.3k | 🚀 +125 | 331 | today | `tooling` |
| 12 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.6** | 43.3k | 📈 +75 | 153 | 10 days ago | `multi-agent` |
| 13 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **60.2** | 39.3k | 🚀 +116 | 59 | 17 days ago | `optimization` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **57.9** | 28.8k | 📈 +21 | 39 | 21 days ago | `enterprise` |
| 15 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **57.2** | 53.0k | 📈 +70 | 22 | 14 days ago | `data-agent` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **34.8** | 30.6k | 🚀 +111 | 23 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.1** | 25.6k | 📈 +62 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **29.1** | 62.0k | ↗️ +11 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.9** | 22.2k | 📈 +31 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (57.2)
- `enterprise`: **Semantic Kernel** (57.9)
- `experimental`: **Swarm** (9.9)
- `lightweight`: **Smolagents** (34.8)
- `memory`: **Letta** (32.1)
- `multi-agent`: **CrewAI** (77.2), **AG2** (69.9), **Agno** (68.6), **AutoGen** (29.1)
- `optimization`: **DSPy** (60.2)
- `orchestration`: **Claude Agent SDK** (85.1), **LangGraph** (76.0), **Google ADK** (75.2), **OpenAI Agents SDK** (72.7)
- `pipeline`: **Haystack** (70.6)
- `structured`: **PydanticAI** (68.8)
- `tooling`: **Composio** (68.7)
- `typescript`: **Mastra** (75.2)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 99.7 | 89.7 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 99.0 | 85.5 | 100 | 11.4 | 63.8 |
| **CrewAI** | 43.3 | 98.7 | 85.1 | 100 | 78.4 | 60.7 |
| **LangGraph** | 64.5 | 99.3 | 79.3 | 77.0 | 57.6 | 69.2 |
| **Google ADK** | 20.3 | 99.0 | 91.3 | 100 | 86.4 | 79.8 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +842 stars this week
- **Most active development**: Mastra with 2491 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.5-beta.594`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.5-beta.594) — today *(pre-release)*
- **BrowserUse** [`1.0.9`](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — 1 day ago
- **LangGraph** [`cli==0.4.44`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.4.44) — 2 days ago
- **Mastra** [`@mastra/core@1.86.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.86.0) — 3 days ago
- **Claude Agent SDK** [`v2.1.332`](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) — 3 days ago
- **Google ADK** [`v2.15.1`](https://github.com/google/adk-python/releases/tag/v2.15.1) — 3 days ago
- **CrewAI** [`1.15.45`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.45) — 4 days ago
- **OpenAI Agents SDK** [`v0.26.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0) — 4 days ago
- **AG2** [`v1.3.4`](https://github.com/ag2ai/ag2/releases/tag/v1.3.4) — 5 days ago
- **Agno** [`v3.2.1`](https://github.com/agno-agi/agno/releases/tag/v3.2.1) — 10 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-11-28 15:18 UTC*