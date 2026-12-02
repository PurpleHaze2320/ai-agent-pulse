# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-02 01:47 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **90.1** | 122.5k | 🚀 +583 | 691 | 1 day ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.4** | 157.8k | 🚀 +866 | 239 | today | `orchestration` |
| 3 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.2** | 61.4k | 🚀 +190 | 149 | 1 day ago | `multi-agent` |
| 4 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.9** | 22.5k | 🚀 +130 | 178 | 7 days ago | `orchestration` |
| 5 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **75.9** | 31.0k | 🚀 +122 | 141 | today | `orchestration` |
| 6 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **75.5** | 29.9k | 🚀 +162 | 2422 | 6 days ago | `typescript` |
| 7 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **72.3** | 45.7k | 🚀 +309 | 58 | today | `orchestration` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **70.1** | 27.1k | 📈 +46 | 219 | 21 days ago | `pipeline` |
| 9 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **69.4** | 5.1k | ↗️ +12 | 97 | 2 days ago | `multi-agent` |
| 10 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **69.1** | 21.5k | 🚀 +123 | 1102 | 1 mo ago | `structured` |
| 11 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.0** | 43.4k | 📈 +71 | 164 | 14 days ago | `multi-agent` |
| 12 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **68.0** | 31.4k | 🚀 +109 | 320 | today | `tooling` |
| 13 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **62.4** | 53.1k | 🚀 +104 | 43 | 18 days ago | `data-agent` |
| 14 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **58.8** | 28.8k | ↗️ +19 | 44 | 25 days ago | `enterprise` |
| 15 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.1** | 39.3k | 🚀 +125 | 38 | 21 days ago | `optimization` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟠 **34.6** | 30.6k | 🚀 +106 | 24 | 6 mo ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **32.6** | 25.6k | 📈 +84 | 0 | 6 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.4** | 62.0k | 📉 +-4 | 1 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **9.9** | 22.2k | 📈 +32 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (62.4)
- `enterprise`: **Semantic Kernel** (58.8)
- `experimental`: **Swarm** (9.9)
- `lightweight`: **Smolagents** (34.6)
- `memory`: **Letta** (32.6)
- `multi-agent`: **CrewAI** (77.2), **AG2** (69.4), **Agno** (68.0), **AutoGen** (28.4)
- `optimization`: **DSPy** (56.1)
- `orchestration`: **Claude Agent SDK** (85.4), **Google ADK** (75.9), **OpenAI Agents SDK** (75.9), **LangGraph** (72.3)
- `pipeline`: **Haystack** (70.1)
- `structured`: **PydanticAI** (69.1)
- `tooling`: **Composio** (68.0)
- `typescript`: **Mastra** (75.5)
- `web-agent`: **BrowserUse** (90.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 99.7 | 89.8 | 100 | 72.2 | 44.8 |
| **Claude Agent SDK** | 100 | 100.0 | 86.0 | 100 | 11.4 | 63.7 |
| **CrewAI** | 42.3 | 99.7 | 85.2 | 100 | 78.4 | 60.9 |
| **Google ADK** | 24.2 | 97.7 | 91.0 | 100 | 86.6 | 79.9 |
| **OpenAI Agents SDK** | 25.2 | 100.0 | 99.0 | 100 | 80.4 | 66.5 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 90.1
- **Fastest growing**: Claude Agent SDK gained +866 stars this week
- **Most active development**: Mastra with 2422 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Claude Agent SDK** [`v2.1.334`](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) — today
- **OpenAI Agents SDK** [`v0.26.2`](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2) — today
- **LangGraph** [`1.2.25`](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — today
- **Composio** [`@composio/cli@0.6.6-beta.599`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.6-beta.599) — today *(pre-release)*
- **CrewAI** [`1.15.47`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47) — 1 day ago
- **BrowserUse** [`1.0.10`](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — 1 day ago
- **AG2** [`v1.4.0`](https://github.com/ag2ai/ag2/releases/tag/v1.4.0) — 2 days ago
- **Mastra** [`@mastra/core@1.86.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.86.0) — 6 days ago
- **Google ADK** [`v2.15.1`](https://github.com/google/adk-python/releases/tag/v2.15.1) — 7 days ago
- **Agno** [`v3.2.1`](https://github.com/agno-agi/agno/releases/tag/v3.2.1) — 14 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-02 01:47 UTC*