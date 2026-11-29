# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-11-29 15:20 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.0** | 122.3k | 🚀 +595 | 681 | 2 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.1** | 157.5k | 🚀 +826 | 219 | 4 days ago | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.2** | 61.4k | 🚀 +194 | 131 | 5 days ago | `multi-agent` |
| 4 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.7** | 22.4k | 🚀 +122 | 158 | 4 days ago | `orchestration` |
| 5 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.5** | 29.9k | 🚀 +162 | 2069 | 4 days ago | `typescript` |
| 6 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.5** | 27.1k | 📈 +55 | 197 | 19 days ago | `pipeline` |
| 7 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟡 **69.8** | 30.9k | 🚀 +119 | 74 | 5 days ago | `orchestration` |
| 8 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟡 **69.2** | 45.6k | 🚀 +306 | 44 | 3 days ago | `orchestration` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.7** | 31.4k | 🚀 +128 | 265 | today | `tooling` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.5** | 43.3k | 📈 +75 | 140 | 11 days ago | `multi-agent` |
| 11 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **57.5** | 53.1k | 📈 +83 | 21 | 15 days ago | `data-agent` |
| 12 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **55.7** | 39.3k | 🚀 +115 | 37 | 18 days ago | `optimization` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **51.9** | 28.8k | 📈 +24 | 9 | 22 days ago | `enterprise` |
| 14 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **49.8** | 5.1k | ↗️ +13 | 0 | 6 days ago | `multi-agent` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **48.8** | 21.4k | 🚀 +113 | 0 | 1 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **34.3** | 30.6k | 🚀 +101 | 23 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.3** | 25.6k | 📈 +71 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.9** | 62.0k | ↗️ +7 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.0** | 22.2k | 📈 +32 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (57.5)
- `enterprise`: **Semantic Kernel** (51.9)
- `experimental`: **Swarm** (10.0)
- `lightweight`: **Smolagents** (34.3)
- `memory`: **Letta** (32.3)
- `multi-agent`: **CrewAI** (77.2), **Agno** (68.5), **AG2** (49.8), **AutoGen** (28.9)
- `optimization`: **DSPy** (55.7)
- `orchestration`: **Claude Agent SDK** (85.1), **Google ADK** (75.7), **OpenAI Agents SDK** (69.8), **LangGraph** (69.2)
- `pipeline`: **Haystack** (70.5)
- `structured`: **PydanticAI** (48.8)
- `tooling`: **Composio** (68.7)
- `typescript`: **Mastra** (75.5)
- `web-agent`: **BrowserUse** (90.0)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 99.3 | 89.6 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 98.7 | 85.5 | 100 | 11.4 | 63.8 |
| **CrewAI** | 43.1 | 98.3 | 85.3 | 100 | 78.4 | 60.8 |
| **Google ADK** | 22.9 | 98.7 | 91.2 | 100 | 86.4 | 79.8 |
| **Mastra** | 32.9 | 98.7 | 93.4 | 100 | 93.2 | 42.3 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.0
- **Fastest growing**: Claude Agent SDK gained +826 stars this week
- **Most active development**: Mastra with 2069 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Composio** [`@composio/cli@0.6.5-beta.595`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.5-beta.595) — today *(pre-release)*
- **BrowserUse** [`1.0.9`](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — 2 days ago
- **LangGraph** [`cli==0.4.44`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.4.44) — 3 days ago
- **Mastra** [`@mastra/core@1.86.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.86.0) — 4 days ago
- **Claude Agent SDK** [`v2.1.332`](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) — 4 days ago
- **Google ADK** [`v2.15.1`](https://github.com/google/adk-python/releases/tag/v2.15.1) — 4 days ago
- **CrewAI** [`1.15.45`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.45) — 5 days ago
- **OpenAI Agents SDK** [`v0.26.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0) — 5 days ago
- **AG2** [`v1.3.4`](https://github.com/ag2ai/ag2/releases/tag/v1.3.4) — 6 days ago
- **Agno** [`v3.2.1`](https://github.com/agno-agi/agno/releases/tag/v3.2.1) — 11 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-11-29 15:20 UTC*