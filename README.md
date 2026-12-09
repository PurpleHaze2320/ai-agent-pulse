# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-09 20:19 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.3** | 123.1k | 🚀 +496 | 207 | today | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.7** | 158.7k | 🚀 +715 | 235 | today | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.9** | 61.7k | 🚀 +203 | 150 | today | `multi-agent` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **75.8** | 46.0k | 🚀 +297 | 79 | today | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.8** | 31.1k | 🚀 +118 | 211 | today | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.6** | 30.1k | 🚀 +129 | 2291 | today | `typescript` |
| 7 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.1** | 27.2k | 📈 +37 | 228 | today | `pipeline` |
| 8 | [Agno](https://github.com/agno-agi/agno) | 🟡 **69.1** | 43.4k | 📈 +78 | 188 | today | `multi-agent` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.6** | 31.5k | 🚀 +117 | 355 | today | `tooling` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **67.9** | 21.6k | 🚀 +103 | 1341 | 2 mo ago | `structured` |
| 11 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **67.0** | 5.1k | ↗️ +15 | 84 | 2 days ago | `multi-agent` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **64.8** | 53.2k | 📈 +86 | 60 | 25 days ago | `data-agent` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.9** | 28.9k | 📈 +33 | 44 | 1 day ago | `enterprise` |
| 14 | [Google ADK](https://github.com/google/adk-python) | 🟡 **55.7** | 22.6k | 🚀 +106 | 0 | today | `orchestration` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **50.0** | 39.5k | 🚀 +104 | 14 | 29 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **35.3** | 30.7k | 📈 +100 | 31 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **31.3** | 25.7k | 📈 +62 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.8** | 62.0k | ↗️ +20 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **11.8** | 22.3k | 📈 +81 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (64.8)
- `enterprise`: **Semantic Kernel** (60.9)
- `experimental`: **Swarm** (11.8)
- `lightweight`: **Smolagents** (35.3)
- `memory`: **Letta** (31.3)
- `multi-agent`: **CrewAI** (77.9), **Agno** (69.1), **AG2** (67.0), **AutoGen** (28.8)
- `optimization`: **DSPy** (50.0)
- `orchestration`: **Claude Agent SDK** (85.7), **LangGraph** (75.8), **OpenAI Agents SDK** (75.8), **Google ADK** (55.7)
- `pipeline`: **Haystack** (71.1)
- `structured`: **PydanticAI** (67.9)
- `tooling`: **Composio** (68.6)
- `typescript`: **Mastra** (74.6)
- `web-agent`: **BrowserUse** (90.3)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 100.0 | 90.4 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 88.0 | 100 | 11.4 | 63.7 |
| **CrewAI** | 42.9 | 100.0 | 87.5 | 100 | 79.6 | 61.3 |
| **LangGraph** | 61.8 | 100.0 | 78.8 | 79.0 | 57.8 | 69.4 |
| **OpenAI Agents SDK** | 24.7 | 100.0 | 99.4 | 100 | 80.6 | 66.8 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.3
- **Fastest growing**: Claude Agent SDK gained +715 stars this week
- **Most active development**: Mastra with 2291 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Mastra** [`@mastra/core@1.88.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.88.0) — today
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — today
- **Composio** [`first-task-fixtures-2026-12-09-ai-sdk`](https://github.com/ComposioHQ/composio/releases/tag/first-task-fixtures-2026-12-09-ai-sdk) — today *(pre-release)*
- **Haystack** [`v3.6.0-rc1`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0-rc1) — today *(pre-release)*
- **OpenAI Agents SDK** [`v1.0.0-alpha.6`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — today *(pre-release)*
- **CrewAI** [`1.15.51`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51) — today
- **LangGraph** [`1.3.0`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0) — today
- **Claude Agent SDK** [`v2.1.340`](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) — today
- **BrowserUse** [`1.0.12`](https://github.com/browser-use/browser-use/releases/tag/1.0.12) — today
- **Agno** [`v3.3.2`](https://github.com/agno-agi/agno/releases/tag/v3.3.2) — today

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-09 20:19 UTC*