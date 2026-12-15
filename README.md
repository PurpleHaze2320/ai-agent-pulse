# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-15 01:05 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.9** | 123.5k | 🚀 +508 | 114 | 6 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.9** | 159.3k | 🚀 +871 | 178 | today | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **82.4** | 46.3k | 🚀 +369 | 99 | today | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **80.5** | 61.9k | 🚀 +266 | 129 | 3 days ago | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **77.6** | 31.2k | 🚀 +165 | 255 | today | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.1** | 30.2k | 🚀 +125 | 2110 | 4 days ago | `typescript` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.2** | 27.2k | 📈 +48 | 213 | 4 days ago | `pipeline` |
| 8 | [Agno](https://github.com/agno-agi/agno) | 🟡 **69.1** | 43.5k | 📈 +81 | 193 | today | `multi-agent` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.5** | 31.6k | 🚀 +113 | 299 | today | `tooling` |
| 10 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **66.2** | 53.3k | 📈 +84 | 69 | 1 mo ago | `data-agent` |
| 11 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **63.6** | 5.1k | ↗️ +14 | 67 | 1 day ago | `multi-agent` |
| 12 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **61.5** | 28.9k | 📈 +30 | 49 | 6 days ago | `enterprise` |
| 13 | [Google ADK](https://github.com/google/adk-python) | 🟡 **54.3** | 22.7k | 📈 +74 | 0 | 5 days ago | `orchestration` |
| 14 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **47.6** | 21.7k | 🚀 +118 | 0 | 2 mo ago | `structured` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **46.9** | 39.5k | 🚀 +105 | 0 | 1 mo ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **32.3** | 30.8k | 🚀 +111 | 16 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **31.1** | 25.7k | 📈 +63 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **29.0** | 62.0k | 📈 +31 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **12.5** | 22.3k | 📈 +98 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (66.2)
- `enterprise`: **Semantic Kernel** (61.5)
- `experimental`: **Swarm** (12.5)
- `lightweight`: **Smolagents** (32.3)
- `memory`: **Letta** (31.1)
- `multi-agent`: **CrewAI** (80.5), **Agno** (69.1), **AG2** (63.6), **AutoGen** (29.0)
- `optimization`: **DSPy** (46.9)
- `orchestration`: **Claude Agent SDK** (85.9), **LangGraph** (82.4), **OpenAI Agents SDK** (77.6), **Google ADK** (54.3)
- `pipeline`: **Haystack** (71.2)
- `structured`: **PydanticAI** (47.6)
- `tooling`: **Composio** (68.5)
- `typescript`: **Mastra** (74.1)
- `web-agent`: **BrowserUse** (89.9)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 98.0 | 90.9 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 89.9 | 100 | 11.4 | 63.2 |
| **LangGraph** | 72.3 | 100.0 | 78.8 | 99.0 | 58.0 | 69.5 |
| **CrewAI** | 52.2 | 99.0 | 89.2 | 100 | 81.6 | 61.6 |
| **OpenAI Agents SDK** | 31.6 | 100.0 | 99.4 | 100 | 80.6 | 67.1 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.9
- **Fastest growing**: Claude Agent SDK gained +871 stars this week
- **Most active development**: Mastra with 2110 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **LangGraph** [`checkpointconformance==0.0.3`](https://github.com/langchain-ai/langgraph/releases/tag/checkpointconformance==0.0.3) — today
- **Composio** [`py@0.36.1`](https://github.com/ComposioHQ/composio/releases/tag/py@0.36.1) — today
- **Claude Agent SDK** [`v2.1.347`](https://github.com/anthropics/claude-code/releases/tag/v2.1.347) — today
- **OpenAI Agents SDK** [`v1.0.0-alpha.7`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — today *(pre-release)*
- **Agno** [`v3.3.4`](https://github.com/agno-agi/agno/releases/tag/v3.3.4) — today
- **AG2** [`v1.4.2`](https://github.com/ag2ai/ag2/releases/tag/v1.4.2) — 1 day ago
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 3 days ago
- **Haystack** [`v3.6.0`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0) — 4 days ago
- **Mastra** [`@mastra/core@1.89.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.89.0) — 4 days ago
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — 5 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-15 01:05 UTC*