# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-16 02:05 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.8** | 123.6k | 🚀 +555 | 114 | 7 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.9** | 159.4k | 🚀 +890 | 185 | today | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **82.4** | 46.4k | 🚀 +364 | 100 | today | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **81.3** | 61.9k | 🚀 +290 | 144 | 4 days ago | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.0** | 31.3k | 🚀 +178 | 273 | 1 day ago | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **73.9** | 30.2k | 🚀 +123 | 2243 | 5 days ago | `typescript` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.6** | 27.2k | 📈 +59 | 225 | 5 days ago | `pipeline` |
| 8 | [Agno](https://github.com/agno-agi/agno) | 🟡 **69.2** | 43.5k | 📈 +86 | 193 | 1 day ago | `multi-agent` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.0** | 31.6k | 🚀 +101 | 310 | today | `tooling` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.5** | 21.7k | 🚀 +116 | 1602 | 2 mo ago | `structured` |
| 11 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **65.9** | 53.3k | 📈 +79 | 69 | 1 mo ago | `data-agent` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **64.6** | 5.1k | ↗️ +16 | 72 | 2 days ago | `multi-agent` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.5** | 28.9k | 📈 +27 | 50 | 7 days ago | `enterprise` |
| 14 | [Google ADK](https://github.com/google/adk-python) | 🟡 **54.4** | 22.7k | 📈 +78 | 0 | 6 days ago | `orchestration` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **52.4** | 39.5k | 🚀 +110 | 27 | 1 mo ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **32.3** | 30.8k | 🚀 +110 | 17 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.9** | 25.7k | 📈 +61 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.7** | 62.0k | 📈 +25 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **11.7** | 22.3k | 📈 +77 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (65.9)
- `enterprise`: **Semantic Kernel** (61.5)
- `experimental`: **Swarm** (11.7)
- `lightweight`: **Smolagents** (32.3)
- `memory`: **Letta** (30.9)
- `multi-agent`: **CrewAI** (81.3), **Agno** (69.2), **AG2** (64.6), **AutoGen** (28.7)
- `optimization`: **DSPy** (52.4)
- `orchestration`: **Claude Agent SDK** (85.9), **LangGraph** (82.4), **OpenAI Agents SDK** (78.0), **Google ADK** (54.4)
- `pipeline`: **Haystack** (71.6)
- `structured`: **PydanticAI** (67.5)
- `tooling`: **Composio** (68.0)
- `typescript`: **Mastra** (73.9)
- `web-agent`: **BrowserUse** (89.8)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 97.7 | 90.7 | 100 | 72.2 | 44.9 |
| **Claude Agent SDK** | 100 | 100.0 | 89.8 | 100 | 11.4 | 63.1 |
| **LangGraph** | 71.6 | 100.0 | 78.5 | 100 | 58.0 | 69.6 |
| **CrewAI** | 55.3 | 98.7 | 88.8 | 100 | 82.8 | 61.6 |
| **OpenAI Agents SDK** | 33.7 | 99.7 | 99.2 | 100 | 80.6 | 67.1 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.8
- **Fastest growing**: Claude Agent SDK gained +890 stars this week
- **Most active development**: Mastra with 2243 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Claude Agent SDK** [`v2.1.348`](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) — today
- **LangGraph** [`cli==0.5.2`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.5.2) — today
- **Composio** [`@composio/cli@0.6.8-beta.637`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.8-beta.637) — today *(pre-release)*
- **OpenAI Agents SDK** [`v1.0.0-alpha.7`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — 1 day ago *(pre-release)*
- **Agno** [`v3.3.4`](https://github.com/agno-agi/agno/releases/tag/v3.3.4) — 1 day ago
- **AG2** [`v1.4.2`](https://github.com/ag2ai/ag2/releases/tag/v1.4.2) — 2 days ago
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 4 days ago
- **Haystack** [`v3.6.0`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0) — 5 days ago
- **Mastra** [`@mastra/core@1.89.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.89.0) — 5 days ago
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — 6 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-16 02:05 UTC*