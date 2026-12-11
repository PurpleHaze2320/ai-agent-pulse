# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-11 23:06 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 123.3k | 🚀 +521 | 207 | 3 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.9** | 159.0k | 🚀 +922 | 253 | today | `orchestration` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **83.2** | 46.2k | 🚀 +384 | 102 | today | `orchestration` |
| 4 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **80.0** | 61.8k | 🚀 +250 | 173 | today | `multi-agent` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.9** | 31.2k | 🚀 +124 | 248 | 2 days ago | `orchestration` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.1** | 22.6k | 📈 +91 | 257 | 2 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **74.9** | 30.1k | 🚀 +141 | 2512 | 1 day ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.0** | 27.2k | 📈 +38 | 255 | 1 day ago | `pipeline` |
| 9 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.9** | 31.6k | 🚀 +124 | 367 | today | `tooling` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.8** | 43.5k | 📈 +70 | 206 | today | `multi-agent` |
| 11 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **67.0** | 5.1k | ↗️ +14 | 85 | 5 days ago | `multi-agent` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **64.8** | 53.2k | 📈 +90 | 60 | 28 days ago | `data-agent` |
| 13 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **52.5** | 39.5k | 🚀 +121 | 24 | 1 mo ago | `optimization` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **52.2** | 28.9k | 📈 +37 | 0 | 3 days ago | `enterprise` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **52.1** | 21.7k | 🚀 +110 | 0 | today | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **35.8** | 30.8k | 🚀 +114 | 32 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **31.4** | 25.7k | 📈 +67 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.6** | 62.0k | ↗️ +19 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **12.3** | 22.3k | 📈 +93 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (64.8)
- `enterprise`: **Semantic Kernel** (52.2)
- `experimental`: **Swarm** (12.3)
- `lightweight`: **Smolagents** (35.8)
- `memory`: **Letta** (31.4)
- `multi-agent`: **CrewAI** (80.0), **Agno** (68.8), **AG2** (67.0), **AutoGen** (28.6)
- `optimization`: **DSPy** (52.5)
- `orchestration`: **Claude Agent SDK** (85.9), **LangGraph** (83.2), **OpenAI Agents SDK** (75.9), **Google ADK** (75.1)
- `pipeline`: **Haystack** (71.0)
- `structured`: **PydanticAI** (52.1)
- `tooling`: **Composio** (68.9)
- `typescript`: **Mastra** (74.9)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 99.0 | 90.8 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 89.2 | 100 | 11.4 | 63.6 |
| **LangGraph** | 74.9 | 100.0 | 78.1 | 100 | 58.0 | 69.5 |
| **CrewAI** | 49.8 | 100.0 | 88.5 | 100 | 80.8 | 61.4 |
| **OpenAI Agents SDK** | 25.5 | 99.3 | 99.6 | 100 | 80.6 | 66.9 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +922 stars this week
- **Most active development**: Mastra with 2512 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Claude Agent SDK** [`v2.1.346`](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) — today
- **CrewAI** [`1.15.52`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — today
- **PydanticAI** [`v2.81.0`](https://github.com/pydantic/pydantic-ai/releases/tag/v2.81.0) — today
- **Composio** [`@composio/cli@0.6.7-beta.631`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.7-beta.631) — today *(pre-release)*
- **Agno** [`v3.3.3`](https://github.com/agno-agi/agno/releases/tag/v3.3.3) — today
- **LangGraph** [`cli==0.5.1`](https://github.com/langchain-ai/langgraph/releases/tag/cli==0.5.1) — today
- **Haystack** [`v3.6.0`](https://github.com/deepset-ai/haystack/releases/tag/v3.6.0) — 1 day ago
- **Mastra** [`@mastra/core@1.89.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.89.0) — 1 day ago
- **Google ADK** [`v2.16.1`](https://github.com/google/adk-python/releases/tag/v2.16.1) — 2 days ago
- **OpenAI Agents SDK** [`v1.0.0-alpha.6`](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — 2 days ago *(pre-release)*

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-11 23:06 UTC*